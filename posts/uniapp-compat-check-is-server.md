---
title: 'this.$isServer 在 H5 和 App 能用，小程序为什么不行'
date: 2026-12-10
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.10.0 的 VUE020：官方 Vue 2 兼容表里实例属性 vm.$isServer 在 H5 和 App 可用、小程序不可用，说明列写 App 端总是返回 false。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

`vm.$isServer` 是 Vue 2 的实例属性，官方描述是「当前 Vue 实例是否运行于服务器」。做服务端渲染时，用它区分代码跑在服务端还是浏览器端：

```js
export default {
  mounted() {
    if (!this.$isServer) {
      // 只在浏览器端执行
    }
  }
}
```

模板里也可能直接拿它做判断：

```html
<view v-if="$isServer"></view>
```

uni-app 官方 Vue 2 API 兼容表「实例属性」一栏里，`vm.$isServer` 这一行 H5 和 App 端是勾，小程序是叉，说明列补了一句「App端总是返回false」。

这句说明值得单独记一下。App 端可以用这个属性，但它的值总是 false，所以在 App 里写 `if (this.$isServer)` 永远不会走进去。如果有人指望靠它在 App 端判断什么，结果会和预期不一样。

另外，它和前两天提到的 `this.$el` 不一样：`$el` 是仅 H5，App 也不行；`$isServer` 是小程序不行，App 可以。条件编译时如果把两者都用 `#ifdef H5` 包起来，`$isServer` 在 App 端就被白白排除了；只想排除小程序，用 `#ifndef MP` 就够：

```js
export default {
  mounted() {
    // #ifndef MP
    console.log(this.$isServer)
    // #endif
  }
}
```

如果只是想知道当前跑在哪个平台，uni-app 有自己的办法，比如条件编译本身，或者 `uni.getSystemInfoSync()` 返回的平台信息，不必依赖 Vue 的这个实例属性。

这条我收进了 uniapp-compat-check 0.10.0（提交 e5dad62），编号 VUE020。它只报 `.$isServer` 这种属性访问（比如 `this.$isServer`）和模板里的 `$isServer`；单独声明的 `$isServer` 变量不报，注释和字符串里的也不报。写在 `#ifdef H5` 或 `#ifdef APP-PLUS` 这类不会编进小程序的条件编译块里，也不报；但如果写成 `#ifdef H5 || MP-WEIXIN`，小程序端仍会编进去，照样会报。

同一次更新还有三条：VUE018 针对仅 H5 的 `Vue.config.devtools` / `keyCodes` / `performance`，VUE019 针对仅 H5 的组件选项 `comments`，VUE021 针对仅 H5 的 Vue 3 渲染辅助 API。

检查离线、零依赖，这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 48375346873）。0.10.0 只是 package.json 里的版本号，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在真机上验证 `$isServer` 在各端的返回值，依据是官方兼容表和仓库测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
