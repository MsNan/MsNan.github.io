---
title: "uni-app 入口里从网页搬来的 new Vue({ el: '#app' })，App 和小程序端为什么不该留着"
date: 2026-12-16
category: 前端
tags: [JavaScript, uni-app, Vue]
description: 'uniapp-compat-check 0.11.0（提交 ee4e3b1）的 VUE022：官方 Vue 2 API 兼容表里 el 挂载选项仅 H5 可用，App 和小程序都不可用。说明与实例属性 $el 的区别、判断范围、条件编译边界和本地样例运行结果。未在真机或开发者工具验证。'
---

<div v-pre>

之前写过一篇 this.$el：组件挂载以后，用它拿到自己的根节点去改样式、量尺寸。这次要说的是另一个 el，它不在组件里，而是写在创建 Vue 实例的时候，也就是 `new Vue({ el: '#app' })` 里的挂载选项。两者名字像，位置和作用都不一样。仓库 uniapp-compat-check 今天更新到 v0.11.0（提交 ee4e3b1），新加的 VUE022 查的就是这个挂载选项。

## 一、官方怎么说

uni-app 官方 Vue 2 API 兼容表的「选项」一栏里，el 这一行的描述是「提供一个在页面上已存在的 DOM 元素作为 Vue 实例的挂载目标」，支持情况是 H5 打勾，App 端和小程序都是叉。

写 Vue 网页的人对这个选项很熟。最早的 Vue 入门代码基本都是：

```js
new Vue({
  el: '#app',
  data: {
    message: 'Hello'
  }
})
```

意思是把这个实例挂到页面上 id 为 app 的元素上。问题在于，这个选项要找的是页面上已经存在的 DOM 元素，而 App 和小程序并没有浏览器那样的 DOM。所以它在官方表里只算 H5 可用。

uni-app 的页面本来也不需要开发者自己去挂载，页面由框架负责创建和挂载。从网页项目里拷过来的入口代码，如果还带着 `el: '#app'`，就属于这种只在 H5 成立的写法。

同一张表里还有一行 `vm.$mount()`，描述是「手动地挂载一个未挂载的实例」，同样是 H5 打勾、App 端和小程序打叉。不过 uni-app 的 Vue 2 入口里本来就会写 `app.$mount()`，所以 VUE022 不检查 `$mount`，只看 `new Vue` 里的 el。

## 二、VUE022 怎么判断

VUE022 只看 `new Vue({ ... })` 传进去的选项对象，并且只看这个对象第一层的 el。`new window.Vue({ ... })` 也算。下面几种写法都会被认出来：

- `el: '#app'`，普通写法
- `el`，对象里的简写
- `'el': '#root'`，带引号的键名

下面这些不报：

- 不在 `new Vue` 里的 el，比如 `data` 里的字段 `el`、普通配置对象 `{ el: '#config' }`、组件选项里的 el
- 方法名 `el()`
- 选项对象先存进变量、再传给 `new Vue(options)` 的写法，这种情况没法静态判断
- 注释和字符串里出现的 `new Vue({ el })`
- 只在 H5 / WEB 下编译的条件编译区块，以及 `platforms/h5` 目录下的文件
- 同一行或上一行写了 `compat-check-ignore` 的位置

条件编译这里要注意范围。官方表里 App 端也不支持 el，所以只有 `#ifdef H5` 这类只留给 H5 的条件编译才不会报。

## 三、本地跑一下

仓库的 `vue2-app` 样例里，`main.js` 就是一个从网页代码搬来的入口：

```js
import Vue from 'vue';
import App from './App';

// Vue 2 项目从网页代码搬来的挂载写法
const vm = new Vue({
  el: '#app',
  ...App,
});
vm.$mount();
```

本地（Node v24.22.3）运行 `node bin/cli.js test/fixtures/vue2-app`，结果是：

```text
uniapp-compat-check：扫描 6 个文件（manifest: manifest.json），1 个错误，0 个警告，0 个提示

[VUE022] 仅 H5 支持 el 挂载选项
  - 错误 main.js:6  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
```

第 9 行的 `vm.$mount()` 没有被报出来，和上面说的一致。

另一个样例 `bad-app` 的 `pages/el-bad.vue` 把几种写法放在了一起。普通写法在第 9 行，简写 `el` 在第 17 行，`new window.Vue` 加带引号的 `'el'` 在第 20、21 行。跑 `node bin/cli.js test/fixtures/bad-app`，VUE022 这一组是：

```text
[VUE022] 仅 H5 支持 el 挂载选项
  - 错误 pages/el-bad.vue:9  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
  - 错误 pages/el-bad.vue:17  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
  - 错误 pages/el-bad.vue:21  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
```

这个文件第 11 行 `data` 里的 `return { el: 1 }`、第 27 行的普通配置对象、第 33 行的方法 `el()`、第 37 行通过变量传入的 `options`，以及第 47 行的 `app.$mount()`，都没有报。第 39 行和第 41 行虽然写了 `new Vue({ el })`，但旁边有 `compat-check-ignore`，也被跳过了。整个 `bad-app` 合计 76 个错误、3 个警告。

条件编译的情况在 `mixed-app` 的 `pages/el-mixed.vue` 里：

```js
// #ifdef H5
new Vue({ el: '#h5' });
// #endif
// #ifdef APP-PLUS
new Vue({ el: '#app-plus' });
// #endif
// #ifdef H5 || MP-WEIXIN
new Vue({ el: '#h5-or-mp' });
// #endif
// #ifndef H5
new Vue({ el: '#not-h5' });
// #endif
```

运行结果只报了第 12、15、18 行：

```text
[VUE022] 仅 H5 支持 el 挂载选项
  - 错误 pages/el-mixed.vue:12  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
  - 错误 pages/el-mixed.vue:15  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
  - 错误 pages/el-mixed.vue:18  new Vue({ el }) 使用了挂载选项 el。官方 Vue 2 API 兼容表：el 选项仅 H5 可用，App 和小程序都不可用。uni-app 由框架挂载页面，请去掉 el，或用 // #ifdef H5 包起来。
```

第 9 行在 `#ifdef H5` 里，不报。第 12 行虽然只在 App 下编译，但 App 端本身不支持 el，所以照样报。第 15 行的 `#ifdef H5 || MP-WEIXIN` 会编进微信小程序，第 18 行的 `#ifndef H5` 会编进所有非 H5 端，这两处也都会报。

`clean-app` 的 `platforms/h5/mount.js` 里也有 `new Vue({ el: '#app' })`，但 `platforms/h5` 下的文件只参与 H5 编译，所以 `clean-app` 跑出来是 0 错误、0 警告、0 提示。

本地 `npm test` 共 83 个测试，全部通过。这个提交的 GitHub Actions（run 49616329192）在 Node 18、20、22 上都是 success。0.11.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

## 四、怎么改

按提示，uni-app 项目里的入口去掉 el 就行，比如改成：

```js
const app = new Vue({
  ...App
})
app.$mount()
```

如果这段挂载代码确实只给 H5 用，也可以用 `// #ifdef H5` 包起来，或者放到 `platforms/h5` 目录下。

页面或组件里自己 `new Vue` 出来的实例，如果也写了 el，同样按这个思路处理。

## 五、说明

工具只做静态文本检查，不改代码。检查通过不等于在各端一定能正常运行。我没有在 HBuilderX、App 真机或小程序开发者工具里实际编译带 `el` 的入口去看表现，上面的依据是官方 Vue 2 API 兼容表、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
