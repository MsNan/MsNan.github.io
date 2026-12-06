---
title: '小程序里为什么不能用 component 动态组件'
date: 2026-12-06
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.6.0 的 VUE005：官方兼容表里 component / is 在小程序不可用，H5 和 App 可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

在 uni-app 里按网页习惯写动态组件，很容易写成：

```html
<component :is="currentComp"></component>
```

或者在普通标签上写 `<view :is="currentComp">`。H5 预览往往是正常的，一编到微信小程序，这块就会失效。uni-app 的 Vue 2 / Vue 3 API 兼容表写得很清楚：内置组件 `component` 和特殊属性 `is` 在 H5 和 App 可用，App 端的 `is` 还必须是字符串；小程序不可用。这不是运行时偶尔抽风，是官方兼容表里就划掉的能力。

要在小程序里按条件换组件，得换成各端都支持的写法，比如用 `v-if` / `v-else` 把几个静态组件写开，或者用条件编译把动态组件限制在 H5（以及需要的话 App）里：

```html
<!-- #ifdef H5 || APP-PLUS -->
<component :is="currentComp"></component>
<!-- #endif -->
```

我把这条收进了 uniapp-compat-check 0.6.0（提交 7d0510b）。新规则 VUE005 会检查模板里的 `<component>` / `<Component>`，以及属性名恰好是 `is` / `:is` / `v-bind:is` 的写法。`<uni-transition>` 这类自定义组件不会报，`is-xxx`、`:isActive` 这种只是名字里带了 is 的属性也不会报。用 `<!-- #ifdef H5 -->` 或只覆盖 App 的条件编译包起来的，不会报。检查只看 `<template>` 里的开始标签和属性，注释、`<script>`、`<style>` 里的字样不会误报。

同一次更新还加了 VUE003、VUE004、VUE006，分别对应小程序不支持的 `v-once` / `v-pre`、仅 H5 可用的 `v-cloak` / `v-is`，以及仅 H5 可用的 `transition` / `keep-alive`。依据是官方这两张兼容表，不是我自己发明的限制。

这个检查离线、零依赖，不联网。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47554916548）。package.json 版本是 0.6.0，没有打 git tag，也没有发 GitHub Release，也没有发 npm。我没有在本地再跑 npm test，也没有在微信开发者工具里对真实项目把这些写法全核对一遍，判断依据是官方兼容表和仓库里的测试夹具。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
