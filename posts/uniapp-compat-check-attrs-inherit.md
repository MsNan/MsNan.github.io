---
title: 'H5 里用 $attrs 透传属性，小程序为什么接不住'
date: 2026-12-08
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.8.0 的 VUE011 / VUE012：官方兼容表里 inheritAttrs、$attrs、$listeners 在 H5 和 App 可用，小程序不可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

封装一个输入框组件时，父组件常会多传一些没声明成 props 的属性，子组件再用 `v-bind="$attrs"` 把它们落到内部的原生控件上。Vue 2 里如果还要把父组件的事件监听一起透下去，还会用到 `$listeners`。

```html
<template>
  <view v-bind="$attrs" v-on="$listeners"></view>
</template>
```

```js
export default {
  inheritAttrs: false,
  mounted() {
    console.log(this.$attrs, this.$listeners)
  }
}
```

这套写法在 H5 和 App 上能用。官方 Vue 2 API 兼容表里，实例属性 `vm.$attrs`、`vm.$listeners`，以及选项 `inheritAttrs`，H5 和 App 都是勾，小程序是叉。Vue 3 的兼容表里，`$attrs` 和 `inheritAttrs` 同样是 H5、App 可用，微信小程序不可用。所以不是透传代码写错了一处，是小程序端本来就不支持这组实例属性和这个选项。

容易混的有两处。第一，父组件给子组件用的 `v-model` 指令，官方表里各端都可用，不在这条限制里。第二，组件选项 `model: { prop, event }` 是用来定制 v-model 绑到哪个 prop、触发哪个事件的，它和 `inheritAttrs` 一样，官方写的是 H5 和 App 可用、小程序不可用。`data` 里碰巧有个叫 model 的字段，不是这个选项。

如果透传只需要留给 H5 和 App，用条件编译把小程序排除：

```html
<!-- #ifndef MP -->
<view v-bind="$attrs"></view>
<!-- #endif -->
```

小程序里要传属性，改成显式声明 props，再在模板里逐个绑定，不要依赖 `$attrs` 回落到根节点。

我把这两条收进了 uniapp-compat-check 0.8.0（提交 f5eedea）。VUE011 检查组件选项 `model: { prop, event }` 和 `inheritAttrs`，v-model 指令、data 里名为 model 的字段不报。VUE012 检查 `this.$attrs` / `this.$listeners`，以及模板里的 `$attrs` / `$listeners`（例如 `v-bind="$attrs"`）。注释和字符串里的字样不报。`useAttrs()` 官方表没有点名，这条检查也不报。

同一次更新还加了 VUE013、VUE014：小程序不支持的 `activated` / `deactivated`，以及仅 H5 可用的全局 `Vue.nextTick(`。`this.$nextTick` 和 Vue 3 从 vue 引入的 `nextTick` 各端都可用，不报。依据是官方这两张兼容表，不是我自己发明的限制。

这个检查离线、零依赖。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47893520138）。package.json 版本是 0.8.0，没有打 git tag，也没有发 GitHub Release，也没有发 npm。我没有在微信开发者工具里对真实项目把这些写法全核对一遍，判断依据是官方兼容表和仓库里的测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
