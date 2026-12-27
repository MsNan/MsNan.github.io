---
title: 'uni-app 一套代码跑 H5、微信小程序和 App，条件编译与跨端差异怎么写才不乱'
date: 2026-12-27
category: 前端
tags: [uni-app, 微信小程序, 跨端, Vue3, 前端]
description: '总结 uni-app 多端（H5 / 微信小程序 / App）开发中的条件编译注释规范、platform 适配层拆分方式以及 7 个高频跨端踩坑点。'
---

<div v-pre>

做 uni-app 项目，最吸引人的卖点当然是「一套代码同时发 H5、微信小程序和 App」。但真正跑到三个端上联调过一次就知道，如果不提前定好跨端边界，用不了两周，页面文件里就会长满一层套一层的 `#ifdef`，改一处 H5 样式把小程序改炸，或者在浏览器里跑得好好的代码，打成微信小程序直接白屏。

结合平时做 uni-app 多端交付踩过的坑，整理一套比较克制的条件编译写法和几个最高频的跨端差异点，写业务页面之前先对齐好，后面省很多返工。

## 1. 条件编译语法别写混，三处注释格式不一样

uni-app 的条件编译靠注释语法在编译期裁切代码，**template、script、style 里的注释格式各不相同**，写错了不会报错，只会直接失效：

```vue
<template>
  <!-- #ifdef MP-WEIXIN -->
  <button open-type="getPhoneNumber" @getphonenumber="onPhone">
    微信手机号快捷登录
  </button>
  <!-- #endif -->

  <!-- #ifdef H5 || APP-PLUS -->
  <SmsLogin />
  <!-- #endif -->
</template>

<script setup lang="ts">
// #ifdef MP-WEIXIN
function onPhone(e: any) {
  console.log('微信加密手机号回调', e.detail)
}
// #endif
</script>

<style scoped>
.footer-bar {
  /* #ifdef H5 */
  max-width: 750px;
  margin: 0 auto;
  /* #endif */
}
</style>
```

几个常用的平台标识顺手记一下：
- `H5`：浏览器端
- `MP-WEIXIN` / `MP-ALIPAY`：微信 / 支付宝小程序
- `MP`：所有小程序
- `APP-PLUS`（Vue 3 里也可以写 `APP`）：App 端

## 2. 平台差异大时，别把 `#ifdef` 堆在页面里，拆到 `platform/` 目录

如果只是某个按钮文案或一行样式不同，直接在 `.vue` 里写条件编译没问题。但一旦涉及**登录、支付、分享、定位、文件上传**这种各端底层机制完全不一样的模块，把逻辑全塞在页面里，很快就会变成几百行谁也不敢动的意大利面代码。

更稳的做法是拆成统一的适配层，比如 `src/platform/share.ts`，对外只暴露一个函数签名，平台差异全部收敛在文件内部（注意 uni-app 目前并不支持 `login.mp-weixin.vue` 这种按后缀自动匹配的组件文件，所以拆 TS 模块是最通用的方案）：

```ts
// src/platform/share.ts
export interface SharePayload {
  title: string
  path: string
  imageUrl?: string
}

export function triggerShare(payload: SharePayload): Promise<void> {
  // #ifdef APP-PLUS
  return new Promise((resolve, reject) => {
    uni.share({
      provider: 'weixin',
      scene: 'WXSceneSession',
      type: 0,
      title: payload.title,
      href: payload.path,
      imageUrl: payload.imageUrl,
      success: () => resolve(),
      fail: reject,
    })
  })
  // #endif

  // #ifdef H5
  if (navigator.clipboard) {
    return navigator.clipboard.writeText(location.origin + payload.path).then(() => {
      uni.showToast({ title: '链接已复制', icon: 'none' })
    })
  }
  return Promise.resolve()
  // #endif

  // #ifdef MP-WEIXIN
  uni.showToast({ title: '请点击右上角转发', icon: 'none' })
  return Promise.resolve()
  // #endif
}
```

业务页面只需要 `triggerShare(...)`，后面加支付宝小程序或改 H5 降级策略，只改这一个文件就行。

## 3. 最容易让小程序/App 翻车的 7 个跨端细节

### （1）别顺手写 `window`、`document`、`localStorage` 和 `axios`
小程序没有 DOM，也没有浏览器原生的 `XMLHttpRequest`。凡是网络请求、本地存储、路由跳转，一律走 `uni.request`、`uni.setStorageSync`、`uni.navigateTo`。第三方工具库如果内部直接读了 `window`，引之前最好先确认有没有小程序适配版。

### （2）标签用 `view / text / image`，App 端纯文本必须包在 `<text>` 里
在 H5 里写 `<div>`、`<span>` 能正常渲染，但在 App（尤其是 nvue）里直接把文字写在 `<view>` 里面而不包 `<text>`，会出现文字不显示或者样式不生效的问题。统一用 `view / text / image` 是最省心的习惯。

### （3）`rpx` 和 `1px` 别混用
750px 设计稿下 `1px = 1rpx`，布局宽高和间距用 `rpx` 没毛病；但**细边框（`border: 1px solid #eee`）不要写成 `1rpx`**，在部分安卓机或低分屏上 `1rpx` 会被四舍五入成 0px，边框直接消失。

### （4）样式选择器克制一点，用 `page` 代替 `body`
微信小程序不支持通配符 `*` 选择器，对标签名选择器支持也受限，尽量统一写 class。改页面背景色用 `page { background: #f5f6f7; }` 而不是 `body`；需要穿透第三方组件样式时用 `:deep(.target-class)`。

### （5）路由注意 10 层页面栈和 tabBar
- 跳 `pages.json` 里配置过的 tabBar 页面，必须用 `uni.switchTab`，`navigateTo` 会直接静默失败。
- 小程序页面栈上限是 10 层，商品详情 -> 推荐商品 -> 详情 这种可以无限套娃的路径，深层跳转要换成 `uni.redirectTo`。
- 路由传对象参数记得 `encodeURIComponent(JSON.stringify(obj))`，避免特殊字符截断 URL。

### （6）生命周期：组件里拿不到 `onLoad`
`onLoad`、`onShow`、`onReachBottom`、`onPullDownRefresh` 这些（从 `@dcloudio/uni-app` 导入）都是**页面级生命周期**。在子组件里写 `onLoad` 永远不会触发，组件初始化该用 `onMounted` 或监听 props。

### （7）图片、底部安全区和富文本
- `<image>` 组件默认尺寸是 `320×240`，一定要显式指定宽高和 `mode="aspectFill"`；微信小程序主包有 2MB 限制，本地 `static/` 只放小图标，banner 和商品大图全部走 CDN。
- 吸底按钮、底部弹窗别忘了留出全面屏安全区：`padding-bottom: env(safe-area-inset-bottom);`。
- H5 常用的 `v-html` 在小程序端不支持复杂样式和事件绑定，展示图文详情统一换成 `<rich-text>` 或专门的富文本解析组件。

## 4. 一句开发习惯建议

每次写完一个涉及平台能力的页面，顺手在注释或 PR 说明里标一下「已测平台（比如：H5 / 微信小程序真机）」以及「非目标端的降级行为」。多端项目最怕的不是有差异，而是谁都不知道哪块代码只在 H5 上跑过。

这套跨端规范和常见坑我也整理成了可直接给 AI 编程工具（Cursor / Claude Code 等）复用的规则文件，放在开源仓库里，平时写 uni-app 页面时顺手对照很方便：

https://github.com/MsNan/vue-uniapp-skills

</div>
