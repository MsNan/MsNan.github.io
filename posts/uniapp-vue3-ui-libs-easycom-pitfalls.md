---
title: 'uni-app Vue 3 项目接入 uni-ui 和 uView Plus：easycom 按需配置、样式变量与混用避坑'
date: 2026-12-29
category: 前端
tags: [uni-app, Vue3, uni-ui, uView Plus, easycom]
description: '总结 uni-app Vue 3 项目接入 @dcloudio/uni-ui 与 uview-plus 的 easycom 按需引入配置、uni-forms 校验避坑、样式变量与混用注意事项。'
---

<div v-pre>

做 uni-app Vue 3 项目时，UI 组件库几乎是必选项。用得最多的无非两个：官方的 `@dcloudio/uni-ui` 和社区的 `uview-plus`。装包看起来就两行命令，但真跑在 H5、微信小程序和 App 上，十有八九会在 easycom 规则、样式引入顺序和表单校验上踩一轮坑。

这篇文章把我在实际项目里整理出来的接入清单和常见翻车点摊开讲一遍，照着配基本能一次跑通。

## 一、先选主库：不要两个库一起全量塞进来

接手过不少外包和二开项目，`package.json` 里同时躺着 `@dcloudio/uni-ui` 和 `uview-plus`，甚至还混着旧版 `uview-ui`。最后的结果往往是：

1. **主包体积暴涨**：微信小程序主包上限 2MB，全量注册或无节制混用组件，还没写几行业务代码就超包。
2. **样式互相打架**：两个库都有自己的全局基础样式和 z-index 层级约定，弹窗盖不住导航栏、输入框高度不一致，排查起来非常耗时间。
3. **版本和 Vue 大版本对不上**：`uView 1.x / 2.x` 只支持 Vue 2，Vue 3 项目必须装 `uview-plus`；如果误装了旧版，编译期报错信息还特别绕。

我的建议很直接：**只选一个主组件库**，另一个最多拿来补缺（比如主用 `uni-ui`，只在个别页面补一两个特殊组件），并且**坚持用 easycom 按需引入，不要全局全量注册**。

---

## 二、官方 uni-ui 的正确接入姿势

如果是新项目、或者追求稳定和小程序包体积可控，优先用官方 `@dcloudio/uni-ui`。

### 1. 安装与 easycom 配置

```bash
npm i @dcloudio/uni-ui
```

然后在 `pages.json` 顶层加上 `easycom` 配置：

```json
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^uni-(.*)": "@dcloudio/uni-ui/lib/uni-$1/uni-$1.vue"
    }
  }
}
```

配完之后页面里直接写 `<uni-forms>`、`<uni-popup>`、`<uni-list>`、`<uni-data-select>`、`<uni-load-more>`、`<uni-icons>` 就行，不需要在 `<script setup>` 里手动 `import`。编译器会自动按页面用到的组件打包，没用到的不会进包。

> 提醒一句：改完 `pages.json` 的 `easycom` 规则后，最好**重新启动一次编译服务**，热更新有时不会立刻重新扫描节点模块里的组件路径。

### 2. `uni-forms` 表单校验最容易漏掉的一点

`uni-ui` 里 `uni-forms` 踩坑率最高的问题是：**`validate()` 调了没报错，但也完全不拦截空值**。

九成原因都是 `uni-forms-item` 忘了写 `name` 属性，或者 `name` 和 `rules` 里的 key 对不上：

```vue
<template>
  <uni-forms ref="formRef" :modelValue="form" :rules="rules">
    <!-- 必须带 name，且与 rules 的键名完全一致 -->
    <uni-forms-item label="手机号" name="phone" required>
      <uni-easyinput v-model="form.phone" placeholder="请输入手机号" />
    </uni-forms-item>
  </uni-forms>
  <button type="primary" @click="submit">提交</button>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'

const formRef = ref()
const form = reactive({ phone: '' })

const rules = {
  phone: {
    rules: [
      { required: true, errorMessage: '请填写手机号' },
      { pattern: /^1\d{10}$/, errorMessage: '手机号格式不正确' }
    ]
  }
}

async function submit() {
  try {
    await formRef.value.validate()
    // 校验通过后再发请求
  } catch (err) {
    console.warn('表单校验未通过', err)
  }
}
</script>
```

另外在微信小程序端，如果 `rules` 里写了自定义 `validateFunction`，部分旧版本基础库可能会因为 props 序列化丢失函数引用，稳妥做法是在 `onReady` 里通过 `formRef.value.setRules(rules)` 动态设置。

---

## 三、uView Plus（Vue 3）的四处必配项

如果业务偏 C 端电商、表单控件种类多，团队习惯用 uView 体系，在 Vue 3 下要装 `uview-plus`，同时别漏掉它的两个运行时依赖 `dayjs` 和 `clipboard`：

```bash
npm i uview-plus dayjs clipboard
```

`uview-plus` 需要改 4 个文件，少一个都会出现样式丢失或组件找不到：

### 1. `main.ts` 注册插件

```ts
import { createSSRApp } from 'vue'
import uviewPlus from 'uview-plus'
import App from './App.vue'

export function createApp() {
  const app = createSSRApp(App)
  app.use(uviewPlus)
  return { app }
}
```

### 2. `uni.scss` 引入主题变量

```scss
@import 'uview-plus/theme.scss';
```

### 3. `App.vue` 引入基础样式（注意 `lang="scss"`）

```vue
<style lang="scss">
@import 'uview-plus/index.scss';
</style>
```

很多同学把这行放进普通 `<style>` 没加 `lang="scss"`，或者忘装 `sass`，直接编译报错。确保开发依赖里装了 `sass`，且 `App.vue` 的 `<style>` 标明了 `lang="scss"`。

### 4. `pages.json` 的 3 条 easycom 正则

```json
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^u--(.*)": "uview-plus/components/u-$1/u-$1.vue",
      "^up-(.*)": "uview-plus/components/u-$1/u-$1.vue",
      "^u-([^-].*)": "uview-plus/components/u-$1/u-$1.vue"
    }
  }
}
```

为什么是三条而不是一条 `^u-(.*)`？因为 `uview-plus` 里存在 `u--form`、`u--input` 这种双横杠组件和 `up-` 前缀组件，如果只配一条 `^u-(.*)`，遇到 `u--input` 就会拼出 `u--input.vue` 导致找不到文件。

---

## 四、主题色、暗色模式与升级习惯

1. **主题色统一放 `uni.scss`**：不管是 `uni-ui` 还是 `uview-plus`，项目的品牌主色、边框色、辅助文字色都收口到 `uni.scss` 变量里，不要在页面里到处硬编码色值。
2. **暗色模式用 CSS 变量**：小程序和 App 切换主题时，Sass 变量在编译期就已经写死了，运行期切不动；真正要动态切主题，外层用 CSS 变量（`--bg-page`、`--text-primary`）配合根容器类名切换更稳。
3. **升级前先看 changelog**：这两个库在版本迭代时偶发改默认插槽名或样式类名，锁好 `package.json` 版本范围，升级组件库后把登录、表单、弹窗三个核心页面在 H5 和微信开发者工具里都过一遍。

---

这份配置清单和常见避坑点我也顺手收进了平时自己用的 Vue 3 + uni-app AI 编程技能包里，方便写代码时让工具直接按规范生成，仓库地址放这里供参考：

- https://github.com/MsNan/vue-uniapp-skills

</div>
