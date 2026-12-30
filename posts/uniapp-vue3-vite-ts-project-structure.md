---
title: 'Vue 3 + Vite + TypeScript 搭建 uni-app 项目：目录拆分、主分包边界与条件编译收口实践'
date: 2026-12-30
category: 前端
tags: [uni-app, Vue3, Vite, TypeScript, 微信小程序]
description: '总结 Vue 3 + Vite + TypeScript 搭建 uni-app 项目的目录拆分规范、主分包边界控制、类型补全与 utils/platform.ts 条件编译收口实践。'
---

<div v-pre>

做 uni-app 项目，前期页面少的时候怎么放文件都能跑。一旦业务做到几十个页面、要同时兼顾微信小程序和 H5（甚至 App），目录没规划好很快就会遇到几个典型问题：主包体积不知不觉超了 2MB、业务组件里到处是 `#ifdef MP-WEIXIN`、新接手的同事不知道通用组件该放哪、接口和类型散落在各个页面里。

结合平时用 Vue 3 + Vite + TypeScript 维护 uni-app 项目的经验，把一套比较稳妥的目录拆分和工程约定整理一下，新建项目或重构老项目时可以直接对照。

## 一、脚手架与基础类型配置

现在新建 uni-app Vue 3 + TS 项目，比较干净的方式是直接拉官方的 Vite + TS 模板：

```bash
npx degit dcloudio/uni-preset-vue#vite-ts my-app
cd my-app && npm install
```

本地运行一般区分端来起：

- H5 调试：`npm run dev:h5`
- 微信小程序：`npm run dev:mp-weixin`（把生成的 `dist/dev/mp-weixin` 导入微信开发者工具）
- App 端：通常还是交给 HBuilderX 运行和打包

TypeScript 类型这块，除了 `@dcloudio/types`（提供 `uni.*` API 的类型定义），建议再补上 `@uni-helper/uni-app-types`。没装后者之前，模板里的 `<view>`、`<scroll-view>`、`<button>` 的属性和事件在 IDE 里基本没有完整补全，装完并在 `tsconfig.json` 里加上后，写模板会顺手很多。

## 二、推荐的 `src/` 目录结构

一个中大型 uni-app 项目，`src/` 下保持扁平、职责清晰的几大块就够了：

```text
src/
  api/            # 按业务模块拆分接口：user.ts、order.ts、goods.ts
  components/     # 全局通用组件，按 easycom 规则组织：components/app-card/app-card.vue
  composables/    # 组合式函数：usePagination.ts、useAuth.ts
  pages/          # 主包页面：仅放 tabBar 页、首页、登录页等必须首屏进入的页面
  pkg-order/      # 业务分包示例：订单相关页面与分包私有组件
  pkg-user/       # 业务分包示例：个人中心、设置等二级页面
  static/         # 小体积静态资源（图标、tabBar 图标等，大图走 CDN）
  stores/         # Pinia 状态管理，按领域拆文件
  styles/         # 全局样式变量、mixins
  types/          # 跨模块复用的全局 TypeScript 类型
  utils/          # request.ts、platform.ts、format.ts
  App.vue
  main.ts
  pages.json
  manifest.json
  uni.scss
```

几个容易踩坑的细节值得提前定好规矩：

### 1. 主包与分包从第一天就划清边界

微信小程序主包上限 2MB，很多项目前期把所有页面都往 `src/pages/` 里丢，等上线前才发现超包，再拆路径要改一堆跳转链接和静态资源引用。

比较省心的做法是：`src/pages/` 里只留 `tabBar` 页面、入口首页和登录页；其余按业务域直接建 `src/pkg-xxx/` 分包目录。如果某个组件只在 `pkg-order` 里用，就放进 `src/pkg-order/components/`，不要往全局 `src/components/` 里塞，否则会被打进主包。

### 2. 页面目录命名统一 kebab-case

页面路径统一用短横线命名，比如 `pages/order-detail/order-detail.vue`。一方面避免大小写在不同操作系统（macOS 默认大小写不敏感、Linux CI 大小写敏感）下出构建问题，另一方面 URL 路径读起来也清楚。

通用组件放在 `src/components/` 下，遵循 uni-app 的 `easycom` 约定（`components/组件名/组件名.vue`），页面里直接写标签就能自动按需引入，不用到处写 `import` 和 `components` 注册。

### 3. `static/` 只留小图

`src/static/` 里的文件会直接打包进小程序包体。tabBar 图标、几个 KB 的小 icon 放这里没问题；轮播图、引导页、宣传背景图这类几十上百 KB 的图片，尽量直接传 CDN，用网络 URL 加载，顺带配合 `lazy-load`。

## 三、环境变量怎么配

Vite 环境下，在项目根目录建环境变量文件：

```ini
# .env.development
VITE_API_BASE=https://dev-api.example.com

# .env.production
VITE_API_BASE=https://api.example.com
```

代码里通过 `import.meta.env.VITE_API_BASE` 读取，统一收敛在 `src/utils/request.ts` 里拼接请求根路径。不要在各个业务 `api/*.ts` 里硬编码域名，后面切测试环境、预发环境会非常痛苦。

## 四、把条件编译收口到 `utils/platform.ts`

写多端 uni-app 最容易把代码写烂的地方，就是业务组件里到处散落 `#ifdef H5`、`#ifdef MP-WEIXIN`、`#ifdef APP-PLUS`。时间一长，改一个逻辑要在十几个页面里翻条件编译分支，测试也容易漏端。

更好的做法是把平台差异抽成语义化的工具函数，统一放在 `src/utils/platform.ts` 里。比如获取导航栏/安全区高度、打开外链、复制文本、判断当前运行环境，业务层只管调用封装好的函数：

```ts
// src/utils/platform.ts
export function openExternalUrl(url: string) {
  // #ifdef H5
  window.open(url, '_blank')
  // #endif

  // #ifdef APP-PLUS
  plus.runtime.openURL(url)
  // #endif

  // #ifdef MP-WEIXIN
  uni.setClipboardData({
    data: url,
    success: () => {
      uni.showToast({ title: '链接已复制，请在浏览器打开', icon: 'none' })
    },
  })
  // #endif
}
```

这样业务页面里看到的只是 `openExternalUrl(link)`，阅读和单测都清爽得多，后续如果还要兼容支付宝小程序或鸿蒙端，也只需要改 `platform.ts` 一个文件。

## 五、小结

目录规范本身没有绝对标准，但对 uni-app 来说，核心就抓住三件事：主分包尽早隔离、公共资源控制体积、平台差异往 `utils/platform.ts` 收口。把这三点守住，项目迭代到几十上百个页面时，维护成本会低很多。

相关的 uni-app 开发规范整理成了开源文档仓库，有需要可以参考：https://github.com/MsNan/vue-uniapp-skills

</div>
