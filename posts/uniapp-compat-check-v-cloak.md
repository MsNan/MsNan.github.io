---
title: 'v-cloak 只有 H5 支持：App 和小程序里的条件编译边界'
date: 2026-12-14
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 的 VUE004：官方 Vue 2 / Vue 3 API 兼容表里 v-cloak 和 Vue 3 的 v-is 仅 H5 可用。对比 #ifdef H5 与 #ifdef APP-PLUS 两种条件编译下的检查结果。'
---

<div v-pre>

之前写 uni-app 在小程序端的兼容问题时，我按官方兼容表一条条看过 `v-once`、`transition`、`keep-alive`、动态组件这些。翻兼容表的时候，我注意到「指令」那一块还有一个 `v-cloak`，它旁边的格子和 `v-once` 不太一样：`v-once` 在 H5 和 App 都是支持，只有小程序不支持；`v-cloak` 则是只有 H5 支持，App 和小程序都不支持。uniapp-compat-check 里查它的规则是 VUE004，这条顺带也查 Vue 3 的 `v-is`。今天把这两个单独拿出来看看。

**v-cloak 本来是干什么的**

在普通 Vue 网页里，页面还没编译完的时候，模板里的 `{{ title }}` 可能会先原样闪一下。常见做法是给元素加 `v-cloak`，再配一条 CSS：

```css
[v-cloak] { display: none; }
```

编译结束后 Vue 会把这个属性去掉，内容才显示出来。官方 Vue 2 API 兼容表对它的描述是：这个指令保持在元素上直到关联实例结束编译。

问题在于，这张表里 `v-cloak` 那一行，H5 是 √，App 端和小程序都是 x。官方 Vue 3 API 兼容表里也一样，`v-cloak` 只有 H5 可用。所以从网页搬过来的项目，如果带着 `v-cloak` 去编 App 或小程序，就不符合官方兼容表。

**Vue 3 的 v-is**

`v-is` 只出现在 Vue 3 的兼容表里，说明是：在 DOM 内模板使用时，模板受原生 HTML 解析规则的约束。它那一行同样是 H5 √、App 端 x、小程序 x。

**VUE004 实际报什么**

仓库的 `bad-app` 样例里，`pages/syntax-bad.vue` 第 5、6 行是：

```html
<view v-cloak></view>
<view v-is="Foo"></view>
```

本地（Node v24.22.3）跑出来：

```text
[VUE004] 仅 H5 支持 v-cloak / v-is
  - 错误 pages/syntax-bad.vue:5  使用了 v-cloak。官方 Vue API 兼容表：v-cloak / v-is 仅 H5 可用，App 和小程序不可用。请用 <!-- #ifdef H5 --> 包起来，或去掉该指令。
  - 错误 pages/syntax-bad.vue:6  使用了 v-is。官方 Vue API 兼容表：v-cloak / v-is 仅 H5 可用，App 和小程序不可用。请用 <!-- #ifdef H5 --> 包起来，或去掉该指令。
```

处理方式和提示里写的一样：如果只是 H5 需要，就用 `<!-- #ifdef H5 -->` 包起来；不需要的话直接去掉。

**条件编译的边界在哪里**

这里我觉得最容易弄错的是条件编译的范围。`v-once`、`v-pre` 只要排除了小程序就行，所以 `#ifdef H5 || APP-PLUS` 里写它们不会报。`v-cloak` 连 App 也不支持，放进这种区块里仍然会被编进 App。

`mixed-app` 样例的 `pages/index.vue` 正好能对比出来：

```html
<!-- #ifdef H5 -->
<view v-cloak></view>
<!-- #endif -->
<!-- #ifdef APP-PLUS -->
<view v-cloak></view>
<!-- #endif -->
```

第 11 行在 `#ifdef H5` 里，没有报；第 17 行在 `#ifdef APP-PLUS` 里，报了 VUE004。`clean-app` 里的 `v-cloak` 在第 16 行，外面是 `#ifdef H5`，也没有报。

**哪些写法不会被当成 v-is**

代码里对 `v-is` 的判断是：指令名等于 `v-is`，或者以 `v-is:` 开头。普通属性不会因为名字里带 is 就报，比如 `clean-app` 里的 `:is-preview="title"` 就没有出现在报告里。

本地 `npm test` 81 个测试全部通过。这个仓库最新提交还是 e5dad62（v0.10.0），这次没有新改动。

**说明**

工具只做静态检查，不改代码。我没有在 App 真机或微信开发者工具里实际看 `v-cloak` 不支持时的表现，上面的依据是官方 Vue 2 / Vue 3 API 兼容表、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
