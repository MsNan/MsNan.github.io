---
title: 'uni-app 升 Vue 3，store 里的 new Vuex.Store 要换成 createStore'
date: 2026-12-12
category: 前端
tags: [JavaScript, uni-app, Vue3]
description: 'uniapp-vue3-migrate-check 0.2.0（提交 a5fcbe0）新增的 MIG012：Vuex 3 的 Vue.use(Vuex) 和 new Vuex.Store 在 Vue 3 里改为 createStore，main.js 用 app.use(store) 安装，nvue 用到 map 辅助方法时 createApp 返回值要 return Vuex。附本地样例运行结果。未在真实项目里做升级验证。'
---

<div v-pre>

昨天写了 uni-app 升 Vue 3 时模板里的旧插槽、.native 和过滤器，以及 main.js、index.html、.env 这些工程层面的改动。今天补一块容易被漏掉的：Vuex。仓库 uniapp-vue3-migrate-check 昨天更新到 v0.2.0（提交 a5fcbe0），新增了一条 MIG012，专门查 Vuex 3 的写法。

## Vue 2 项目里的 store 长什么样

很多 Vue 2 的 uni-app 项目，`store/index.js` 是这样写的：

```js
import Vue from 'vue'
import Vuex from 'vuex'
Vue.use(Vuex)
const store = new Vuex.Store({
  state: {},
})
export default store
```

uni-app 官方 Vue2 迁移 Vue3 文档里有一节「vuex 用法」，左边给的 Vue 2 示例就是这几行，右边 Vue 3 的写法是：

```js
import { createStore } from "vuex";
const store = createStore({
  state: {},
});
export default store;
```

差别有两处：不再需要 `import Vue from 'vue'` 和 `Vue.use(Vuex)`，创建 store 也从 `new Vuex.Store` 换成了从 vuex 里导入的 `createStore`。这一步对应的是 Vuex 4，Vuex 4 才是配合 Vue 3 的版本。

## main.js 里怎么装

store 改完，main.js 里的安装方式也要跟着入口一起改。Vue 3 的入口是导出 `createApp`，store 用 `app.use(store)` 装进去。官方文档在「在 nvue 使用 Vuex」一节给了完整示例：

```js
import Vuex from "vuex";
export function createApp() {
  const app = createSSRApp(App);
  app.use(store);
  return {
    app,
    Vuex, // 如果 nvue 使用 vuex 的各种map工具方法时，必须 return Vuex
  };
}
```

这里有个细节：如果项目里有 nvue 页面，而且 nvue 里用了 Vuex 的 mapState、mapMutations 这类辅助方法，`createApp` 的返回值里还要带上 `Vuex`。只做小程序或 H5 的项目一般碰不到，但做 App 的项目升级后如果发现 nvue 页面里的 map 方法不对，可以先看这里。

## MIG012 查什么、不查什么

MIG012 只匹配两种写法：`new Vuex.Store(` 和 `Vue.use(Vuex)`。

为了少误报，匹配时前面不能紧挨着字母、数字、下划线、`$` 或 `.`，所以 `myVue.use(Vuex)` 这种不会报；`Vue.use(uView)`、`Vue.use(VueRouter)` 这种装别的插件的也不报，因为官方迁移文档没有明确说其他插件的 `Vue.use` 在 uni-app 的 Vue 3 入口里还能不能用，仓库 README 里写了这一点，先不报。Vue 3 的 `createStore` 和 `app.use(store)` 当然也不报。

和前面几条规则一样，放在 `#ifdef VUE2` 或 `#ifndef VUE3` 里的旧写法不会编进 Vue 3，会被跳过。项目判定为 Vue 3 时报错误，判定为 Vue 2 或判断不出来时报迁移待办警告。

## 本地跑一下

仓库的 Vue 3 样例 `test/fixtures/bad-app` 这次多了一个 `store/index.js`，内容就是上面那段 Vue 2 写法，第 7 到 9 行还有一个放在 `#ifdef VUE2` 里的 `new Vuex.Store`。我在本地（Node v24.22.1）跑 `node bin/cli.js test/fixtures/bad-app`，store 相关只报了两条：

```text
✖ 错误 MIG012 Vuex 3 写法（new Vuex.Store / Vue.use(Vuex)）
   store/index.js:3
✖ 错误 MIG012 Vuex 3 写法（new Vuex.Store / Vue.use(Vuex)）
   store/index.js:4
```

第 3 行是 `Vue.use(Vuex)`，第 4 行是 `new Vuex.Store({`，`#ifdef VUE2` 里的那一处没有出现。整个样例一共 18 个错误、0 个警告。`clean-app` 里的 store 用的是 `createStore`，没有报 MIG012。

本地 `npm test` 19 个测试全部通过，其中两条是这次为 MIG012 新加的；这个提交的 GitHub Actions 也通过了（run 48849020679）。

## 说明

工具只做静态文本检查，不改代码。如果项目里的 store 不是叫 `Vuex`，比如 `import VuexLib from 'vuex'` 再 `new VuexLib.Store`，按现在的匹配规则是查不到的。README 也写了，检查通过不等于升级后一定能编译或运行成功。我没有拿真实项目在 HBuilderX 或微信开发者工具里做升级验证，上面的依据是官方迁移文档、仓库代码和本地测试结果。0.2.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
