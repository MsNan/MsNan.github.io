---
title: 'Vue 3 里的 app.directive 注册全局指令，在 uni-app 小程序端为什么不可用'
date: 2026-12-18
category: 前端
tags: [JavaScript, uni-app, Vue3, 小程序]
description: 'uniapp-compat-check 0.13.0（提交 afba36e）新增 VUE024：官方 Vue 3 API 兼容表中 app.directive 在 H5 和 App 可用、微信小程序不可用。说明常见调用变体、条件编译边界与小程序替代写法。'
---

<div v-pre>

昨天刚写完 `app.config.performance`（VUE023），今天 `uniapp-compat-check` 更新到了 v0.13.0（提交 `afba36e`），又补了 Vue 3 兼容表里紧挨着的一条：应用 API `app.directive`（规则 VUE024）。

很多人从 Vue 3 Web 项目切到 uni-app 时，都会顺手把 `main.js` 里的全局自定义指令一起搬过来，比如按钮防抖 `v-debounce`、权限控制 `v-permission`、自动聚焦 `v-focus`，或者图片懒加载指令。在 H5 里跑得好好的，打个 App 包也能生效，一编到微信小程序就发现指令完全没触发。

## 官方兼容表怎么写

翻 uni-app 官方《Vue 3 API》文档的「应用 API」一节，`directive` 这一行的说明是「注册或检索全局指令」，三端支持情况是：

- H5：支持
- App 端：支持
- 微信小程序：不支持

它和昨天说的 `app.config.performance` 不太一样：`performance` 是仅 H5 可用，App 和小程序都不支持；而 `app.directive` 是 **H5 和 App 都支持，只有小程序不支持**。

原因其实很好理解：自定义指令的底层依赖直接操作 DOM 节点（`mounted(el)`、`updated(el)` 拿到的是真实 DOM 元素），而小程序是逻辑层和视图层分离的双线程架构，JS 运行环境里根本没有 DOM，也就没法像浏览器那样把元素引用直接传给指令钩子。

## 和 Vue 2 里的 Vue.directive、组件 directives 怎么区分

在 `uniapp-compat-check` 里，之前已经有一条 `VUE007` 负责查 Vue 2 的全局 `Vue.directive(...)` 和组件选项 `directives: { ... }`。

升到 Vue 3 后，入口文件不再是 `import Vue from 'vue'` 然后 `Vue.directive(...)`，而是通过 `createApp` 或 `createSSRApp` 拿到 `app` 实例，再调 `app.directive(...)`：

```js
import { createSSRApp } from 'vue';
import App from './App.vue';

export function createApp() {
  const app = createSSRApp(App);
  app.directive('focus', {
    mounted(el) {
      el.focus?.();
    },
  });
  return { app };
}
```

如果只盯着 `Vue.directive`，这种 Vue 3 入口写法就完全漏掉了。所以 VUE024 专门负责 Vue 3 应用实例上的 `.directive(`，同时明确不重复报 `Vue.directive(` 和组件内的 `directives` 选项（那两类继续归 VUE007 管）。

## 静态检查里容易漏掉的几种写法

真实项目里，大家调 `app.directive` 不一定都老老实实写成 `app.directive('focus', ...)`。这次 v0.13.0 在 `lib/vue-api.js` 里把几种常见变体也一并覆盖了：

1. **换了变量名或给 `createApp` 起了别名**：比如 `import { createApp as createVueApp } from 'vue'`，然后 `const vueApp = createVueApp(App); vueApp.directive('focus', {})`。
2. **可选链和中括号访问**：`app?.directive('hl', {})`、`app['directive']('pin', {})`。
3. **链式调用**：很多人的 `main.js` 习惯一路链式写下去，中间夹着 `.use(pinia)`、`.component(...)`、`.mixin(...)`、`.provide(...)`，最后再接 `.directive(...)`：

```js
createSSRApp(App).use(pinia).directive('chain', {});
```

与此同时，静态检查必须避开误报：

- 注释和字符串里的 `app.directive(...)` 不报；
- 其他业务对象上的同名方法（比如 `editor.directive('other', {})`）不报；
- 只读取引用、不带括号调用的 `const reg = app.directive` 不报；
- 写在 `platforms/h5` 目录下，或者已经用 `// #ifdef H5` / `// #ifdef APP-PLUS` 包起来的，不报。

## 条件编译怎么写才不会漏

这里有一个很容易写错的细节。既然 `app.directive` 在 H5 和 App 都可用、仅小程序不可用，那下面几种条件编译写法的结果是不一样的：

```js
// #ifdef H5
app.directive('h5', {});         // 通过：只编进 H5
// #endif

// #ifdef APP-PLUS
app.directive('app', {});        // 通过：只编进 App
// #endif

// #ifdef H5 || MP-WEIXIN
app.directive('h5mp', {});       // 报错：依然会编进微信小程序
// #endif

// #ifndef H5
app.directive('notH5', {});      // 报错：非 H5 包含小程序
// #endif

// #ifndef MP-WEIXIN
app.directive('notMp', {});      // 报错：排除微信后仍会编进支付宝/抖音等其他小程序
// #endif
```

我在仓库的 `test/fixtures/mixed-app/pages/appdir-mixed.vue` 里专门放了这五段，本地跑 `node bin/cli.js test/fixtures/mixed-app`，前两段通过，后三段（第 13、16、19 行）都会命中 VUE024。如果想同时在 H5 和 App 启用、排除所有小程序，写 `// #ifdef H5 || APP-PLUS` 或者 `// #ifndef MP` 会更稳妥。

## 小程序里真的需要同类功能怎么办

如果你的自定义指令只是为了省事，在小程序端通常有更直接的替代方案：

- **权限控制（原 `v-permission`）**：改成组合式函数（比如 `hasPerm('order:export')`）配合 `v-if`，三端一致，不用碰 DOM。
- **防抖点击（原 `v-debounce`）**：在事件处理函数外包一层防抖工具，或者抽成通用按钮组件，把点击节流收进组件内部。
- **自动聚焦（原 `v-focus`）**：uni-app 的 `<input>` 和 `<textarea>` 自带 `:focus` 属性，直接绑定响应式布尔值就行，不需要操作 DOM。

本地跑了一遍 `uniapp-compat-check` 的测试套件（87/87 通过），顺手把这一条记下来。如果你也在维护多端 Vue 3 的 uni-app 项目，提交代码前扫一遍 `main.js` 和工具文件里的全局指令调用，能省下不少切到微信开发者工具才排查的时间。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
