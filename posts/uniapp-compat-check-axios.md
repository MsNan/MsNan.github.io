---
title: '从网页搬来的 axios，编到小程序为什么可能发不出请求'
date: 2026-12-15
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 的 WEB002：官方注意事项写明非 H5 端不能使用依赖浏览器对象的框架，axios 依赖 XMLHttpRequest。区分代码里使用 axios 的错误与 package.json 依赖声明的警告，以及 #ifdef H5 与 renderjs 的例外。'
---

<div v-pre>

把一个 Vue 网页项目搬到 uni-app 的时候，请求层经常是原样带过来的：页面里 `import axios from 'axios'`，然后 `axios.get('/api/list')`。在 H5 里跑，这样没问题。但同一份代码去编小程序或 App，请求就可能发不出去。uniapp-compat-check 里查这件事的规则是 WEB002，它同时查 jQuery 和 axios。今天单独说说 axios 这一边。

**官方原文**

uni-app 官方「注意事项」里的「JS 注意」写的是：

> 非H5端，不能使用浏览器自带对象，比如document、window、localstorage、cookie等，更不能使用jquery等依赖这些浏览器对象的框架。因为各家小程序快应用都不支持这些对象。

官方点名的是 jQuery。axios 没有被点名，但 axios 在浏览器里发请求靠的是 `XMLHttpRequest`，而 `XMLHttpRequest` 属于浏览器对象。所以 WEB002 的说明里写的是：axios 依赖 XMLHttpRequest，同样不能打进小程序/App 逻辑层；请改用 `uni.request`，或仅在 `#ifdef H5` / `#ifdef WEB` 中引入。

官方同一段还提到，App 端如果要用操作 window、document 的库，需要通过 renderjs 来实现。所以 WEB002 不会检查 renderjs 里的代码。

**报出来是什么样**

仓库的 `bad-app` 样例里，`pages/index.vue` 第 14、15 行是：

```js
import axios from 'axios';
import jQuery from 'jquery';
```

第 29、30 行又各调用了一次：

```js
axios.get('/api');
jQuery('#app');
```

本地（Node v24.22.3）跑 `node bin/cli.js test/fixtures/bad-app`，WEB002 这一组是：

```text
[WEB002] 依赖浏览器对象的库（jQuery / axios）
  - 错误 pages/index.vue:14  使用了 axios。axios 依赖 XMLHttpRequest，请改用 uni.request，或仅在 #ifdef H5 中使用。
  - 错误 pages/index.vue:15  使用了 jQuery。官方：非 H5 端不能使用 jQuery 等依赖浏览器对象的框架。
  - 错误 pages/index.vue:29  使用了 axios。axios 依赖 XMLHttpRequest，请改用 uni.request，或仅在 #ifdef H5 中使用。
  - 错误 pages/index.vue:30  使用了 jQuery。官方：非 H5 端不能使用 jQuery 等依赖浏览器对象的框架。
  - 警告 package.json  dependencies 里有 axios，默认会被打进各端产物。非 H5 端不要用依赖浏览器对象的库；请改用 uni.request，或把它放到仅 H5 构建才会安装/打包的位置。
  - 警告 package.json  dependencies 里有 jquery，默认会被打进各端产物。非 H5 端不要用依赖浏览器对象的库；请改用 uni.request，或把它放到仅 H5 构建才会安装/打包的位置。
```

**代码里的用法和依赖里的声明，分开看**

我觉得这里值得注意的是错误和警告的区别。

页面代码里引入或使用 axios，是错误。因为这段代码会被编进小程序或 App 的逻辑层。

`package.json` 的 `dependencies` 里写了 axios，只是警告。依赖声明本身不代表代码里一定用了它，但如果它留在 dependencies 里，默认会被打进各端产物。所以提示说的是：改用 `uni.request`，或者把它放到只有 H5 构建才会安装、打包的位置。

另外，引入语句和调用会分别记下来。上面样例里第 14 行的 `import axios` 和第 29 行的 `axios.get` 各报了一条；如果只删掉调用、留下引入，引入那一行仍然会被报出来。

**哪些情况不算**

从代码看，WEB002 只看 script 里的内容，并且跳过三种情况：

- renderjs 里的代码
- 只在 H5 / WEB 生效的条件编译区块，比如 `// #ifdef H5` 包起来的引入
- 注释和字符串里出现的 axios 字样

所以如果确实只想在 H5 用 axios，可以这样写：

```js
// #ifdef H5
import axios from 'axios'
// #endif
```

其他端的请求改成 `uni.request`。`uni.request` 是 uni 自己的 API，官方也说 uni 的 API 是多端可用的，编译到 web 平台时会转成浏览器的请求接口。

**改的时候顺手看一眼拦截器**

如果原来的 axios 封装里有请求拦截器、响应拦截器、统一的错误提示，换成 `uni.request` 时这些逻辑要自己重新接一遍，`uni.request` 的参数和返回结构和 axios 不完全一样。这一步工具不会替你检查，它只负责把 axios 和 jQuery 找出来。

本地 `npm test` 81 个测试全部通过。这个仓库最新提交还是 e5dad62（v0.10.0），这次没有新改动。

**说明**

工具只做静态检查，不改代码。我没有在微信开发者工具或 App 真机里实际运行带 axios 的页面去看报错，上面的依据是官方注意事项文档、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
