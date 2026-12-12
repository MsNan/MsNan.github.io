---
title: 'beforeDestroy 和 destroyed 在 Vue 3 里改名了，this.$mp 也换成了 $scope'
date: 2026-12-12
category: 前端
tags: [JavaScript, uni-app, Vue3]
description: 'uniapp-vue3-migrate-check 的 MIG008 / MIG009：Vue 3 把 beforeDestroy / destroyed 改名为 beforeUnmount / unmounted，this.$mp 调整为 this.$scope。附本地样例运行结果。未在真实项目里逐条升级验证。'
---

<div v-pre>

uni-app 项目从 Vue 2 升到 Vue 3，有一类问题不太显眼：代码不报错，页面也能打开，但某段清理逻辑就是不执行了。组件卸载时的生命周期改名，就是这种情况。

我在 uniapp-vue3-migrate-check 里整理了 uni-app 官方 Vue2 迁移 Vue3 文档中的迁移项，这篇说其中两条：生命周期改名（MIG008）和 `this.$mp`（MIG009）。前面几篇写过模板旧写法、入口和 Vuex，这两条都在页面的 script 里。

**destroyed 改成了 unmounted**

Vue 2 里组件销毁前后的钩子叫 `beforeDestroy` 和 `destroyed`：

```js
export default {
  beforeDestroy() {
    clearInterval(this.timer)
  },
  destroyed() {
    uni.$off('refresh')
  }
}
```

官方迁移文档「生命周期的适配」一节写的是：在 Vue3 中组件卸载的生命周期被重新命名，`destroyed` 修改为 `unmounted`，`beforeDestroy` 修改为 `beforeUnmount`。

所以升级后应该写成：

```js
export default {
  beforeUnmount() {
    clearInterval(this.timer)
  },
  unmounted() {
    uni.$off('refresh')
  }
}
```

如果用组合式 API，对应的是 `onBeforeUnmount` 和 `onUnmounted`。

这类问题麻烦的地方在于，旧名字留在 Vue 3 组件里，不一定会在编译时报错，只是这个钩子不会再被调用。定时器没清、事件监听没解绑，往往要等到页面反复进出几次、出现重复请求或者重复弹提示时才会被发现。所以升级时与其等出问题，不如先把这两个名字全局搜一遍。

**this.$mp 改成了 this.$scope**

另一条是 `this.$mp`。在 uni-app 里，有时会通过 `this.$mp` 拿到当前页面对应的小程序原生对象，比如再取里面的查询或页面实例。官方文档「$mp 调整为 $scope」一节只有一句：在 Vue3 中，this 对象下的 $mp 调整为 $scope。

也就是把 `this.$mp` 换成 `this.$scope`。这条只涉及名字，逻辑本身不变，但漏改的话，运行到这一行才会出问题。

**工具是怎么报的**

MIG008 查 `beforeDestroy` 和 `destroyed` 这两个选项，MIG009 查 `this.$mp`。和仓库里其他规则一样，写在 `#ifdef VUE2` 或 `#ifndef VUE3` 里的旧写法不会编进 Vue 3，会被跳过；项目判定为 Vue 3 时报错误，Vue 2 项目里记为迁移待办警告。

仓库的 Vue 3 样例 `test/fixtures/bad-app/pages/index/index.vue` 里，第 22 行是 `beforeDestroy()`，第 25 行是 `destroyed: function () {}`，第 28 行是 `const q = this.$mp.query`。我在本地（Node v24.22.1）跑了一下，这三行分别报出：

```text
✖ 错误 MIG008 beforeDestroy / destroyed 生命周期
   pages/index/index.vue:22
✖ 错误 MIG008 beforeDestroy / destroyed 生命周期
   pages/index/index.vue:25
✖ 错误 MIG009 this.$mp
   pages/index/index.vue:28
```

Vue 2 样例 `vue2-app` 的第 9 行也有一个 `destroyed`，在那里记为警告，因为对 Vue 2 项目来说它只是升级前的待办。本地 `npm test` 19 个测试全部通过。

**边界**

这两条都是按名字做的静态匹配。如果代码里用字符串动态访问，比如 `this['$mp']`，就不一定能查到。工具也不改代码。另外，官方文档还提到 `created` 和 `onLoad` 的执行顺序在 Vue 2 和 Vue 3 之间有差别，这属于运行时行为，静态看不出来，仓库刻意没有做这条检查。我没有拿真实项目在开发者工具里逐条升级验证，上面的依据是官方迁移文档、仓库代码和本地运行结果。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
