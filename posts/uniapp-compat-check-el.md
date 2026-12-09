---
title: 'this.$el 在 H5 能拿到根节点，到了 App 和小程序为什么不行'
date: 2026-12-09
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.9.0 的 VUE017 / VUE016：官方兼容表里 vm.$el 与组件选项 delimiters 仅 H5 可用，App 和小程序都不可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

网页里想在组件挂载后改一下根元素的样式，或者量一下它的尺寸，常会写 `this.$el`：

```js
export default {
  mounted() {
    this.$el.style.display = 'none'
    const height = this.$el.offsetHeight
  }
}
```

`vm.$el` 是 Vue 实例对应的根 DOM 元素。问题在于，小程序和 App 端并没有浏览器那种 DOM。官方 Vue 2 API 兼容表里，实例属性 `vm.$el` 这一行是仅 H5 可用，App 和小程序都不可用；Vue 3 的兼容表对 `vm.$el` 也是同样的划分。所以这不是选择器写错了，是这两端本来就不提供这个实例属性。

整理这条规则时我注意到一个容易忽略的差别：`activated` 这类钩子是 H5 和 App 可用、小程序不可用，而 `$el` 连 App 也不可用。条件编译时如果顺手写成 `#ifndef MP`，App 端还是会带着 `this.$el`，要排除非 H5 端得用 `#ifdef H5`：

```js
export default {
  mounted() {
    // #ifdef H5
    this.$el.style.display = 'none'
    // #endif
  }
}
```

跨端要拿节点信息，uni-app 提供的是 `uni.createSelectorQuery()`，给节点加个 class 或 id，再通过 `select` 查询尺寸和位置。只是改显示隐藏的话，用 `:class` 或 `:style` 绑定一个数据字段就够了，不必去碰根元素。

顺带说一个同批的选项：组件选项 `delimiters` 用来改插值分隔符，比如把 `{{ }}` 换成 `[[ ]]`，官方 Vue 2 / Vue 3 兼容表里它也是仅 H5 可用，App 和小程序都不支持。

这两条我收进了 uniapp-compat-check 0.9.0（提交 039fb7f）。VUE017 只报 `.$el` 这种属性访问，比如 `this.$el`、`vm.$el`、`this?.$el`，以及模板里的 `$el`；单独声明的 `$el` 变量、`$element` 不报。VUE016 只报组件选项 `delimiters`，methods 里叫 `delimiters()` 的方法不报。注释和字符串里的字样都不报。同一次还加了 VUE015，针对小程序不支持的全局 API `Vue.extend(`，组件选项 `extends` 不报。

检查离线、零依赖，这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 48132148122）。版本号 0.9.0 只写在 package.json 里，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在真机或开发者工具里把 `$el` 在各端的表现逐个跑一遍，依据是官方兼容表和仓库测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
