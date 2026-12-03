---
title: "从微信小程序迁到 uni-app：id="item-{{id}}" 为什么绑不上"
date: 2026-12-03
category: 前端
tags: [JavaScript, uni-app, Vue]
description: "uniapp-compat-check 0.5.0 新增 VUE002：属性里不要写微信小程序式插值，应改成 v-bind 或 :id。依据官方注意页和 CI，未做真机全量编译核对。"
---

<div v-pre>

昨天写过选项式里把 data 写成对象、再次打开页面还留着上次数据的事。从微信小程序迁到 uni-app 时，还有一个更隐蔽的绑定问题，官方「注意」页同样给了正误对照。

在微信里大家很习惯这样写：

```html
<view id="item-{{id}}"></view>
```

搬到 uni-app 之后，这个 id 往往绑不上。官方的意思是：在微信小程序端，uni-app 把数据绑定交给 Vue，并不支持微信小程序那种属性插值写法。要用 Vue 的绑定：

```html
<view v-bind:id="'item-' + id"></view>
```

写成 `:id="'item-' + id"` 也一样。

我把这条做成了 uniapp-compat-check 0.5.0（提交 d957171）的 VUE002。它只看 `<template>` 里的静态属性，官方错误示例那种 `id="item-{{id}}"`，以及 `src="{{url}}"`、`class="item-{{id}}"` 都会报。文本插值 `<text>{{ title }}</text>` 是 Vue 的正常写法，不会报。已经写成 `:id`、`v-bind:id`、`@click`、`v-if` 的属性，即使值里出现 `{{`，也不报。注释里的示例、`<script>` / `<style>` 里的字符串、带 `v-pre` 的标签（mustache 会当普通文本），都放过。只有这段模板还会编进小程序时才报；写在仅 H5 生效的条件编译里不报。

测试加在 `test/template.test.js` 里。同一份提交还加了 FILE001（Vue3 目录下不要放与 vue/nvue 同名的 js/ts），规则从 11 条加到 13 条，测试从 46 条加到 56 条。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 46942398985）。package.json 版本是 0.5.0，没有打 git tag，也没有发 GitHub Release。我没有在微信开发者工具里对着真实上线项目做全量编译核对，判断依据是官方「注意」页原文，再加上仓库测试和 CI。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
