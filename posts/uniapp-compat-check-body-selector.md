---
title: 'uni-app 里给 body 写背景色，为什么 H5 生效了、小程序和 App 却还是白的'
date: 2026-12-19
category: 前端
tags: [CSS, uni-app, 小程序, 前端]
description: 'uniapp-compat-check 规则 CSS002：为什么 uni-app 里给 body 写样式在非 H5 端会静默失效，换成 page 时的 scoped 与 pages.json 常见误区，以及 .body/#body/tbody 的区分。'
---

<div v-pre>

刚从常规 Vue Web 项目转写 uni-app 的时候，有一个小坑几乎人人都踩过：在 `App.vue` 或者页面样式里顺手写了：

```css
body {
  background-color: #f5f5f5;
  font-size: 28rpx;
  color: #333;
}
```

在浏览器里开 H5 预览，灰底正常出来了，字体颜色也对了；一编到微信小程序或者打 App 包，页面底色直接变回一片白，全局默认字号也没生效。

排查半天，不是样式文件没引入，也不是权重不够，而是 **非 H5 端根本没有 `body` 这个根节点，页面根节点叫 `page`**。

## 官方文档怎么说

uni-app 官方《注意》文档里把样式差异写得很直白：

- 在微信小程序、App 等非 H5 端，页面的根容器标签是 `page`，不是 HTML 里的 `body`；
- 如果你给 `body` 写样式，H5 端因为最终渲染在真实浏览器里，`body` 选择器碰巧能命中；但编译到小程序时，WXSS 里压根不存在 `body` 节点，整条规则直接静默失效，既不报错也不给提示。

所以跨端要设置页面背景色、默认字体、默认文字颜色，写法应该是：

```css
page {
  background-color: #f5f5f5;
  font-size: 28rpx;
  color: #333;
}
```

反过来，你在 H5 端写 `page { background-color: #f5f5f5; }`，uni-app 的编译器会自动把它转成对应页面容器的选择器（`uni-page-body`），所以 **`page` 是三端都生效的，`body` 只在 H5 生效**。

## 写 `page` 时顺带容易踩的 3 个坑

把 `body` 改成 `page` 之后，实际项目里还有三个地方经常让人以为「怎么还是没生效」：

### 1. 页面组件里加了 `scoped`

这是最常见的原因。如果在单个页面的 `.vue` 文件里写了：

```html
<style scoped>
page {
  background-color: #f5f5f5;
}
</style>
```

Vue 的 `scoped` 会给选择器自动拼接属性哈希，变成类似 `page[data-v-xxxx]`。而 `page` 是小程序框架生成在页面最外层的根节点，上面并不会挂组件自己的 `data-v-xxxx`，结果这条样式就废了。

如果某个页面想单独改底色，要单独开一个不带 `scoped` 的 `<style>` 块：

```html
<style>
page {
  background-color: #f5f5f5;
}
</style>

<style scoped>
.card {
  padding: 24rpx;
}
</style>
```

### 2. `pages.json` 里的 `backgroundColor` 不是页面内容背景色

不少人看到 `pages.json` 里有个 `globalStyle.backgroundColor`，以为配了它就能改页面底色。其实在微信小程序里，`pages.json` 的 `backgroundColor` 配的是 **下拉刷新露出来的窗口底色**，页面内容区域本身还是由 `page { background-color }` 决定。想改整个页面的灰底，还是得在样式里给 `page` 设背景色。

### 3. 以为 `.body`、`#body`、`tbody` 也不能写

需要注意，不能用的是 **元素选择器 `body`**（包括 `body { ... }`、`html, body { ... }`、`body .wrap { ... }`）。

至于：
- 类选择器 `.body { ... }`（比如卡片正文区域常见命名）
- ID 选择器 `#body { ... }`
- 表格标签 `tbody { ... }`

这些都不是 HTML 的 `body` 元素选择器，在各端都能正常使用，没必要一刀切全改名。

## 为什么 `div` / `span` / `img` 没报错，`body` 却失效？

同样是 HTML 标签，很多人会疑惑：我模板里写了 `<div>`、`<span>`，甚至样式里写了 `div { ... }`，小程序怎么好像还能跑？

因为 uni-app 编译器对 `div`、`span`、`a`、`img` 这些常见内容标签做了兼容转换（虽然官方还是建议直接写 `view`、`text`、`image`），但页面根节点在小程序体系里固定就是 `page`，编译器不会把你 CSS 里的 `body` 全部自动替成 `page`。

如果只在 H5 需要针对浏览器 `body` 做处理（比如禁止 H5 橡皮筋滚动或覆盖第三方 H5 样式），用条件编译显式包起来就行：

```css
/* #ifdef H5 */
body {
  overscroll-behavior-y: none;
}
/* #endif */
```

## 怎么在提测前自动扫出来

肉眼去翻几十个 `.vue` 和 `.scss` 文件找 `body` 选择器挺费劲的，尤其是从 Web 端拷进来的 reset.css 或者第三方主题样式里经常藏着 `html, body { margin: 0; }`。

我在自己维护的 uni-app 跨端兼容自查工具里专门加了一条 `CSS002` 规则：只检查会编进非 H5 端的 `body` 元素选择器，自动放行 `.body`、`#body`、`tbody` 以及 `#ifdef H5` 里的写法。在项目根目录跑一行命令就能查完：

```bash
npx -y github:MsNan/uniapp-compat-check
```

不需要装任何依赖，也能直接接进 CI。日常同时维护 H5 和小程序的话，把 `body` 统一换成 `page`，能少掉很多「明明我改了背景色怎么小程序还是白的」这类来回排查。

项目地址：https://github.com/MsNan/uniapp-compat-check

</div>
