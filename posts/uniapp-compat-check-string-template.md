---
title: '写了字符串 template 或 render，App 和小程序为什么编不过'
date: 2026-12-07
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.7.0 的 VUE009：官方兼容表里字符串 template / render / Vue.compile 仅 H5 可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

有人会在 uni-app 里沿用网页 Vue 的写法，给组件直接塞一个字符串模板，或者手写 render：

```js
export default {
  template: '<view>{{ title }}</view>',
  render(h) {
    return h('view', this.title)
  }
}
```

再或者调用 `Vue.compile('<view></view>')`。H5 预览有时还能过，App 和小程序端就编不过或根本没有效果。官方 Vue 2 / Vue 3 API 兼容表对这几项的划分是：`template`、`render`、`renderError` 和 `Vue.compile` 只在 H5 可用。官方还专门注了一句：uni-app 使用的 Vue 是只包含运行时的版本，App 和小程序这边没有编译器去消化字符串模板。

这跟单文件组件顶部的 `<template>` 不是一回事。`.vue` 里的 `<template>` 各端都能用；检查也只抓字符串字面量形式的 `template` 选项，写成 `template: compiled` 这种变量赋值不会报。`render` 如果只是普通方法名的简写，也不按这项报。

必须保留时，用条件编译限制在 H5：

```js
// #ifdef H5
export default {
  template: '<div>{{ title }}</div>',
}
// #endif
```

非 H5 端继续用单文件组件的 `<template>` 就行。

我在 uniapp-compat-check 0.7.0（提交 ccfbbe7）里用 VUE009 抓这些写法。同一次还加了小程序不支持的 `Vue.filter` / `Vue.directive` / `directives`，以及仅 H5 的 `functional` 和 `defineAsyncComponent`。`defineComponent` 虽然同表也标了仅 H5，但官方 Vue 3 模板普遍使用，这条检查故意没报。

检查离线、零依赖。这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 47685750691）。版本号写在 package.json 里，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在本地再跑 npm test，也没有在已上线项目里用开发者工具把字符串模板和 render 全核对一遍。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
