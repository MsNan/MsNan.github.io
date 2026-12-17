---
title: "Vue 3 里的 app.config.performance，在 uni-app 的 App 和小程序端为什么不支持"
date: 2026-12-17
category: 前端
tags: [JavaScript, uni-app, Vue]
description: 'uniapp-compat-check 0.12.0（提交 49ba5a6）的 VUE023：官方 Vue 3 API 兼容表「应用配置」里 performance 仅 H5 可用，App 和小程序都不可用。说明与 Vue 2 的 Vue.config.performance 的区别、判断范围、条件编译边界和本地样例运行结果。未在真机或开发者工具验证。'
---

<div v-pre>

12 月 10 日我写过一篇 Vue.config 全局配置的文章，里面提到 `Vue.config.performance` 只有 H5 支持，也写了一句：`app.config.performance` 这种 Vue 3 写法当时还不报。今天仓库 uniapp-compat-check 更新到 v0.12.0（提交 49ba5a6），新加的 VUE023 补上的正是这一处。

## 一、Vue 2 和 Vue 3 里的 performance 写在哪

Vue 2 的全局配置挂在 `Vue.config` 上，所以是 `Vue.config.performance = true`。Vue 3 改成了应用实例：先用 `createSSRApp` 或 `createApp` 拿到 app，再去改 `app.config`。uni-app 的 Vue 3 入口一般是这样：

```js
import { createSSRApp } from 'vue'
import App from './App.vue'

export function createApp() {
  const app = createSSRApp(App)
  app.config.performance = true
  return {
    app
  }
}
```

两处写法不同，但说的是同一件事：打开组件初始化、编译、渲染和更新的性能追踪。

## 二、官方兼容表怎么写

我今天重新看了 uni-app 官方 Vue 3 API 兼容表的「应用配置」一节。这一节列了 6 项：

- `errorHandler`、`warnHandler`、`globalProperties`、`isCustomElement`、`optionMergeStrategies`：H5、App 端、微信小程序三列都是勾
- `performance`：描述是「设置为 true 以在浏览器开发工具的 performance/timeline 面板中启用对组件初始化、编译、渲染和更新的性能追踪」，H5 是勾，App 端和微信小程序是叉，说明列写的是「只在Web环境下支持」

描述里说的是浏览器开发工具的面板，说明列也限定在 Web 环境，所以它在 App 和小程序端不可用，和这个用途是对得上的。官方表只写了不支持，没有说写了之后在这两端具体会怎样，这一点我没有实测，就不替官方下结论了。

Vue 2 那张表里的 `Vue.config.performance`，描述是在浏览器开发工具的性能/时间线面板里启用组件初始化、编译、渲染和打补丁的性能追踪，同样只有 H5 是勾，说明列也是「只在Web环境下支持」。两张表对这一项的判断是一致的，区别只在写法：Vue 2 写在 `Vue.config` 上，Vue 3 写在应用实例的 `app.config` 上。Vue 2 项目从网页搬过来时，更容易留下前一种；Vue 3 项目里要找的是后一种。

同一页的「应用 API」一节里，`config` 本身（包含应用配置的对象）三端都是勾。也就是说，`app.config` 可以用，要看的是它下面具体改了哪一项。

## 三、VUE023 认哪些写法

performance 这个词在业务代码里很常见，图表、请求配置里都可能出现 `config.performance`。所以 VUE023 不按字面去找，而是先确认前面那个对象是不是 Vue 3 的应用实例。它会报这几种：

- `app.config.performance`，变量名叫 app 的情况
- 同一个文件里由 `createApp(` 或 `createSSRApp(` 赋值的变量，比如 `const vueApp = createVueApp({})` 之后的 `vueApp.config.performance`；`import { createApp as createVueApp }` 这种别名也认，`Vue.createApp({})` 赋值的变量也认
- `createApp(...)` 或 `createSSRApp(...)` 后面直接链式写的 `.config.performance`
- `app.config = { performance: true }`，只看这个对象第一层的 performance

可选链和方括号写法也支持，比如 `app?.config?.['performance']`、`app['config'].performance`。

下面这些不报：

- 其他对象上的 `.config.performance`，比如 `settings.config.performance`、`chart.config.performance`
- `app.config` 上的其他配置项，比如 `errorHandler`、`globalProperties`
- `Vue.config.performance`，这是 Vue 2 的写法，仍然由 VUE018 报
- 注释和字符串里的字样
- 只在 H5 下编译的条件编译区块，以及 `platforms/h5` 目录下的文件
- 同一行或上一行写了 `compat-check-ignore` 的位置

也有查不到的写法。`createApp(...).use(...)` 之后再链 `.config.performance` 不在检查范围里；应用实例如果是从别的文件传进来的，而且变量不叫 app，也认不出来。

## 四、本地跑一下

仓库的 `bad-app` 样例里，`main.js` 第 12 到 18 行就是上面那种 Vue 3 入口，第 16 行是 `app.config.performance = true;`。本地（Node v24.22.3）运行 `node bin/cli.js test/fixtures/bad-app`，整个样例是 82 个错误、3 个警告，VUE023 这一组是：

```text
[VUE023] 仅 H5 支持 Vue 3 应用配置 performance
  - 错误 main.js:16  使用了 Vue 3 应用配置 app.config.performance。官方 Vue 3 API 兼容表「应用配置」：performance 仅 H5 可用，App 和小程序都不可用（说明：只在Web环境下支持）。请去掉该设置，或用 // #ifdef H5 包起来。app.config 的 errorHandler / warnHandler / globalProperties 等各端都可用，不用改。
  - 错误 pages/perf-bad.vue:11  使用了 Vue 3 应用配置 vueApp.config.performance。官方 Vue 3 API 兼容表「应用配置」：performance 仅 H5 可用，App 和小程序都不可用（说明：只在Web环境下支持）。请去掉该设置，或用 // #ifdef H5 包起来。app.config 的 errorHandler / warnHandler / globalProperties 等各端都可用，不用改。
  - 错误 pages/perf-bad.vue:12  使用了 Vue 3 应用配置 app.config.performance。官方 Vue 3 API 兼容表「应用配置」：performance 仅 H5 可用，App 和小程序都不可用（说明：只在Web环境下支持）。请去掉该设置，或用 // #ifdef H5 包起来。app.config 的 errorHandler / warnHandler / globalProperties 等各端都可用，不用改。
  - 错误 pages/perf-bad.vue:13  使用了 Vue 3 应用配置 createSSRApp().config.performance。官方 Vue 3 API 兼容表「应用配置」：performance 仅 H5 可用，App 和小程序都不可用（说明：只在Web环境下支持）。请去掉该设置，或用 // #ifdef H5 包起来。app.config 的 errorHandler / warnHandler / globalProperties 等各端都可用，不用改。
  - 错误 pages/perf-bad.vue:16  使用了 Vue 3 应用配置 app.config = { performance }。官方 Vue 3 API 兼容表「应用配置」：performance 仅 H5 可用，App 和小程序都不可用（说明：只在Web环境下支持）。请去掉该设置，或用 // #ifdef H5 包起来。app.config 的 errorHandler / warnHandler / globalProperties 等各端都可用，不用改。
```

`pages/perf-bad.vue` 里几种写法是这样排的：

```js
import { createApp as createVueApp } from 'vue';

export default {
  onLoad() {
    const vueApp = createVueApp({});
    vueApp.config.performance = true;
    app?.config?.['performance'] = false;
    createSSRApp({}).config.performance = true;
    app.config = {
      errorHandler() {},
      performance: true,
    };
  },
};
```

第 11 行的 `vueApp` 是用别名 `createVueApp` 创建的，照样报出来了。第 12 行是可选链加方括号，第 13 行是链式写法，第 16 行是整体赋值 `app.config = { ... }` 里的 performance。

同一个文件后面几行是用来确认不误报的：

```js
// app.config.performance = true;
const text = 'app.config.performance = true';
const settings = { config: { performance: true } };
settings.config.performance = false;
chart.config.performance = 1;
app.config.errorHandler = () => {};
app.config.globalProperties.$x = 1;
Vue.config.performance = true;
app.config.performance = false; // compat-check-ignore
```

这几行都没有出现在 VUE023 里。其中 `Vue.config.performance = true;` 被报成了 VUE018，这是 Vue 2 那条规则负责的，两条规则各管各的写法。

条件编译的边界在 `mixed-app` 的 `pages/perf-mixed.vue` 里：

```js
// #ifdef H5
app.config.performance = true;
// #endif
// #ifdef APP-PLUS
app.config.performance = true;
// #endif
// #ifdef H5 || MP-WEIXIN
app.config.performance = true;
// #endif
// #ifndef H5
app.config.performance = true;
// #endif
```

运行 `node bin/cli.js test/fixtures/mixed-app`，VUE023 报的是第 10、13、16 行。第 7 行在 `#ifdef H5` 里，不报。第 10 行虽然只在 App 下编译，但 App 端本身不支持，所以照样报。第 13 行的 `#ifdef H5 || MP-WEIXIN` 会编进微信小程序，第 16 行的 `#ifndef H5` 会编进所有非 H5 端，这两处也报。

`clean-app` 的 `platforms/h5/perf.js` 里也有 `app.config.performance = true;`，但 `platforms/h5` 下的文件只参与 H5 编译，所以 `clean-app` 跑出来是 0 错误、0 警告、0 提示。

本地 `npm test` 共 85 个测试，全部通过（上一版是 83 个）。这个提交的 GitHub Actions（run 49873600045）在 Node 18、20、22 上都是 success。0.12.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

## 五、怎么处理

如果这个开关只是开发时在浏览器用的，可以去掉，或者用条件编译只留给 H5：

```js
const app = createSSRApp(App)
// #ifdef H5
app.config.performance = true
// #endif
```

也可以把只给 H5 用的设置放到 `platforms/h5` 目录下。同一个入口里的 `app.config.errorHandler`、`app.config.globalProperties` 这类配置各端都可用，不用跟着改。

排查老代码时，可以先看项目是 Vue 2 还是 Vue 3，再决定找 `Vue.config.performance` 还是 `app.config.performance`。如果项目里两种写法都有，工具会分别用 VUE018 和 VUE023 报出来，按提示里的位置逐个处理就行。

## 六、说明

工具只做静态文本检查，不改代码。我没有在 HBuilderX、App 真机或小程序开发者工具里实际编译带 `app.config.performance` 的入口去看表现，上面的依据是官方 Vue 3 API 兼容表、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check


</div>
