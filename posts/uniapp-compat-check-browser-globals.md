---
title: 'uni-app 里用了 window、document、localStorage，为什么 H5 正常一编小程序就白屏'
date: 2026-12-19
category: 前端
tags: [JavaScript, uni-app, 小程序, 跨端]
description: 'uniapp-compat-check 规则 WEB001：为什么非 H5 端直接用 window/document/localStorage 会白屏，常见跨端替换写法，以及 #ifdef H5、renderjs、platforms/h5 与 typeof 特征检测的合法边界。'
---

<div v-pre>

做 uni-app 项目时，最常见的一类线上事故就是：浏览器里开着 H5 调了一下午，页面、缓存、埋点、弹窗全都没问题，临下班打个微信小程序或者 App 包，一进页面直接白屏，控制台报 `window is not defined`、`document is not defined` 或者 `localStorage is not defined`。

这事看着基础，但只要项目里接了几个 Web 工具函数、或者从 Vue 后台项目拷了一段工具代码过来，几乎每个团队都踩过。

## 为什么非 H5 端没有这些对象

在 uni-app 官方文档《注意》和《JS 语法》里写得很明确：

- H5 端跑在浏览器里，完整拥有 `window`、`document`、`localStorage`、`sessionStorage`、`navigator`、`location`、`XMLHttpRequest`、`indexedDB` 这些 BOM/DOM 对象；
- 小程序端和 App 端的逻辑层跑在独立的 JS 引擎（如小程序的 JSCore / V8、App 端的独立 JS 运行时）里，**没有浏览器宿主，也没有 DOM 树**。

所以你在逻辑层里直接读 `localStorage.getItem('token')`、`window.innerWidth`、`document.querySelector(...)`、`location.href`，在 H5 编译和运行期都不会报错，一到非 H5 端就会直接抛 ReferenceError，如果刚好写在 `onLoad`、`mounted` 或者模块顶层，整页就直接白屏了。

## 常见误用和对应的跨端替换写法

把项目里最容易顺手写出来的几类整理一下，对应替换其实都不复杂：

### 1. 本地存储：`localStorage` / `sessionStorage`

```js
// 错误：小程序和 App 端直接报错
const token = localStorage.getItem('token');
localStorage.setItem('token', newToken);

// 正确：用 uni 的跨端存储 API
const token = uni.getStorageSync('token');
uni.setStorageSync('token', newToken);
```

如果需要类似 `sessionStorage` 的「本次启动有效」语义，可以放在 Pinia / Vuex 状态里，或者挂在 `getApp().globalData` 上，而不是去摸 `sessionStorage`。

### 2. 视口宽高和设备信息：`window.innerWidth` / `navigator.userAgent`

```js
// 错误：非 H5 端没有 window 和 navigator
const width = window.innerWidth;
const isIOS = /iPhone|iPad/i.test(navigator.userAgent);

// 正确：用 uni 的窗口和设备信息 API
const { windowWidth } = uni.getWindowInfo();
const { platform } = uni.getDeviceInfo();
const isIOS = platform === 'ios';
```

### 3. 节点尺寸查询：`document.querySelector`

```js
// 错误：非 H5 端没有 DOM
const el = document.querySelector('#header');
const height = el.getBoundingClientRect().height;

// 正确：用 uni.createSelectorQuery()
uni.createSelectorQuery()
  .in(this) // Vue 3 setup 里传 getCurrentInstance().proxy
  .select('#header')
  .boundingClientRect((rect) => {
    if (rect) {
      console.log(rect.height);
    }
  })
  .exec();
```

### 4. 网络请求：`XMLHttpRequest` / 直接引入 `axios`

默认版 `axios` 在浏览器适配器里依赖 `XMLHttpRequest`，在小程序里默认适配器跑不通，跨端请求还是老老实实用 `uni.request`，或者在 uni-app 里封装一层基于 `uni.request` 的请求器。

## 什么时候用 `window` / `document` 是安全的？

并不是项目里一出现 `window` 或 `document` 就一定是错的。在 uni-app 里，至少有四种合法边界：

1. **包在 `#ifdef H5` 或 `#ifdef WEB` 条件编译块里**

```js
// #ifdef H5
window.open('https://example.com', '_blank');
// #endif
```

编译到小程序和 App 时，这段代码会在预处理阶段直接被裁掉，不会进入非 H5 产物。

2. **写在 `lang="renderjs"` 的 `<script>` 里**

App 端如果需要做复杂 Canvas 动画、ECharts 交互或者直接操作视图层 DOM，官方提供了 `renderjs`，它运行在视图层 WebView 里，可以访问 `window` 和 `document`。

```html
<script module="chart" lang="renderjs">
export default {
  mounted() {
    const dom = document.getElementById('my-chart');
    // 在视图层初始化图表
  }
}
</script>
```

3. **放在 `platforms/h5`（或 `platforms/web`）专用目录里**

uni-app 按平台目录分文件编译，`platforms/h5` 下的模块只会编进 H5 端。

4. **做特征检测：`typeof window !== 'undefined'`**

很多跨端工具库里会写 `if (typeof window !== 'undefined') { ... }` 来判断宿主环境。JS 里对未声明标识符做 `typeof` 不会抛异常，这类防御性判断本身是安全的（前提是分支内部在非 H5 端不会被执行到）。

## 为什么通用的 ESLint `no-restricted-globals` 不太好用

不少团队试过在 ESLint 里把 `window`、`document`、`localStorage` 加进 `no-restricted-globals`，结果很快就会遇到一堆误报：

- ESLint 看不懂 `// #ifdef H5` 和 `// #endif`，把本来只给 H5 用的代码也全标红；
- 它也分不清 `<script lang="renderjs">` 和普通 `<script>`；
- 为了消红线，大家只好满项目写 `eslint-disable-next-line`，最后把真正漏包条件编译的地方也一起屏蔽掉了。

我自己给 uni-app 写了一个零依赖的静态自查工具，把上面这些边界（`#ifdef H5` / `#ifdef WEB`、嵌套条件编译、`renderjs`、`platforms/h5`、`typeof` 特征检测）都按 uni-app 规则处理了，专门负责查这类跨端兼容问题（对应规则 `WEB001`）。在项目根目录跑一行命令就能把漏网的浏览器对象全扫出来：

```bash
npx -y github:MsNan/uniapp-compat-check
```

如果你也在维护同时发 H5、小程序和 App 的 uni-app 仓库，建议在发版前或者 CI 里顺手跑一遍，比上线后等测试截白屏图省心不少。

项目地址：https://github.com/MsNan/uniapp-compat-check

</div>
