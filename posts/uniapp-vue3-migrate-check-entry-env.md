---
title: 'uni-app 从 Vue 2 升 Vue 3，先看项目是 Vue 2 还是 Vue 3，再改 main.js、index.html 和 .env'
date: 2026-12-11
category: 前端
tags: [JavaScript, uni-app, Vue3]
description: 'uniapp-vue3-migrate-check 0.1.0（提交 3edebdb）的版本判断与 MIG001 / MIG002 / MIG003 / MIG004 / MIG011：Vue 2 入口、Vue.prototype、缺少 index.html、CommonJS 和 VUE_APP_ 环境变量，以及 Vue 3 项目记错误、Vue 2 项目记警告的区别。未在真实项目里完整走升级流程。'
---

<div v-pre>

接手一个老的 uni-app 项目，想升到 Vue 3，第一步往往不是改代码，而是先弄清楚它现在到底是 Vue 2 还是 Vue 3。原因很实际：同一行 `new Vue(...)`，放在 Vue 2 项目里是正常写法，只是以后升级要改；放在一个已经标成 Vue 3 的项目里，就是迁移没改干净的残留。

我新建了 uniapp-vue3-migrate-check（提交 3edebdb，v0.1.0），按 uni-app 官方 Vue2 迁移 Vue3 文档整理了 11 条规则。模板里的旧插槽、`.native`、过滤器放在另一篇里说，这篇说工程层面的几处：版本怎么判断，以及 `main.js`、`index.html`、模块写法和 `.env`。

**版本是怎么判断的**

工具按这个顺序判断，前一项有结果就不再往后看：

1. `manifest.json`（或 `src/manifest.json`）里的 `vueVersion`
2. `package.json` 里 `vue` 依赖的主版本号
3. `package.json` 里有没有 `@dcloudio/vite-plugin-uni`，有就按 Vue 3 算

我拿仓库里的 Vue 2 样例 `test/fixtures/vue2-app` 复制了一份，手动改这几个文件试了一遍：`manifest.json` 写着 `"vueVersion": "2"`、同时 `package.json` 里是 `"vue": "^3.2.0"` 时，报告写的是「依据：manifest.json vueVersion=2」；删掉 `manifest.json` 后变成「依据：package.json vue ^3.2.0」；再把 `package.json` 换成只依赖 `@dcloudio/vite-plugin-uni`，依据变成这一项；三个都没有时显示「Vue 版本：未知」。

判定结果决定级别：项目是 Vue 3，发现的 Vue 2 写法记为错误，退出码 1；项目是 Vue 2 或判断不出来，同样的写法记为迁移待办警告，默认退出码 0。Vue 2 项目想把待办清零再升级，可以加 `--strict`，这时有警告也会返回 1。我本地跑过，`vue2-app` 默认退出 0，加 `--strict` 后是 1。

**main.js：入口、全局属性和 require**

官方文档给的 Vue 2 入口是这样的：

```js
import Vue from 'vue'
import App from './App'
Vue.config.productionTip = false    // vue3 不再需要
App.mpType = 'app'    // vue3 不再需要
const app = new Vue({
...App
})
app.$mount()
```

Vue 3 改成导出 `createApp`：

```js
import App from './App'
import { createSSRApp } from 'vue'
// 不能修改导出的 createApp 方法名，不能修改从 Vue 中导入的 createSSRApp。
export function createApp() {
  const app = createSSRApp(App)
  return {
      app
  }
}
```

挂全局属性也跟着变。Vue 2 写 `Vue.prototype.$http = () => {}`，Vue 3 改成 `app.config.globalProperties.$http = () => {}`；像 vuex 的 store，Vue 2 常写成 `Vue.prototype.$store = store`，Vue 3 用 `app.use(store)`。这两类分别是 MIG001 和 MIG002。

还有模块写法。官方「只支持使用 ES6 模块规范」一节要求把 `var utils = require("../../../common/util.js")` 改成 `import utils from "../../../common/util.js"`，`module.exports.X = X` 改成 `export default { X }`，这是 MIG004。不过 `vite.config.js` 这类构建配置文件本来就可以用 `require`，工具对 `*.config.js` 不做这项检查。

**根目录的 index.html**

这一处最容易忘，因为 Vue 2 的 uni-app 项目根目录本来就没有它。官方迁移文档单列了一节「项目根目录必需创建 index.html 文件」，并给出了可以直接复制的内容，里面有 `<div id="app">` 和 `<script type="module" src="/main.js">`。MIG003 只在目录看起来像 uni-app 项目（有 `manifest.json` 或 `pages.json`）时才检查根目录有没有 `index.html`。

**.env：VUE_APP_ 换成 VITE_**

官方「环境变量」一节的对照是：Vue 2 根目录 `.env` 文件里的变量必须 `VUE_APP_` 开头，用 `process.env.VUE_APP_SOME_KEY` 读取；Vue 3 必须 `VITE_` 开头，用 `import.meta.env.VITE_SOME_KEY` 读取。同一节还有个提示：Vue3 非 H5 端，应直接访问 `process.env.*` 获取环境变量，不支持访问 `process`。

MIG011 查两处：根目录 `.env`、`.env.production` 这类文件里以 `VUE_APP_` 开头的赋值，以及代码里的 `process.env.VUE_APP_*`、`import.meta.env.VUE_APP_*`。因为 Vue 2 项目里 `VUE_APP_` 本来就是对的，这条只在项目判定为 Vue 3 时才检查。

**两个样例的结果**

本地（Node v24.22.1）跑 Vue 3 样例 `test/fixtures/bad-app`，一共 16 个错误、0 个警告，其中工程层面的有：`.env:1` 的 `VUE_APP_API_BASE`（MIG011）、根目录缺 `index.html`（MIG003）、`main.js` 第 4、5、8 行的 `Vue.config.productionTip`、`App.mpType`、`new Vue`（MIG001）、第 6 行的 `Vue.prototype`（MIG002），以及 `main.js:7` 和 `components/card/card.vue:5` 的 `require` / `module.exports`（MIG004）。`vite.config.js` 里的 `require('vite')` 没有报。

Vue 2 样例 `vue2-app` 跑出来是 0 个错误、5 个警告，其中也包含缺 `index.html` 和 `new Vue`，因为在 Vue 2 项目里它们只是升级前要处理的待办。

本地 `npm test` 17 个测试全部通过，这个提交的 GitHub Actions 在 Node 18、20、22 都通过（run 48618139296）。0.1.0 只是 package.json 里的版本号，没有打 tag，也没有发 Release。

工具不改代码，也有几项刻意不查：Promise 化 API 返回值的差异、`created` 和 `onLoad` 的先后顺序等。README 写明检查通过不等于升级后一定能编译或运行成功。我没有拿真实项目完整走一遍升级流程，上面的判断依据是官方迁移文档、仓库代码和本地跑出来的结果。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
