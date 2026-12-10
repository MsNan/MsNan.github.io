---
title: 'Vue.config.devtools 只在 H5 有用？uni-app 官方兼容表里容易忽略的几项全局配置'
date: 2026-12-10
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.10.0 的 VUE018 / VUE019：官方 Vue 2 兼容表里 Vue.config.devtools / keyCodes / performance 与组件选项 comments 仅 H5 可用，productionTip 等各端可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

Vue 2 项目的入口文件里，经常能看到这样几行：

```js
import Vue from 'vue'

Vue.config.productionTip = false
Vue.config.devtools = true
```

把这类代码搬到 uni-app，`productionTip` 这一行没问题，`devtools` 那一行就要留意了。我对照 uni-app 官方的 Vue 2 API 兼容表「Vue 全局配置」一栏看了一遍：`Vue.config.productionTip` 在 H5、App 端、小程序三列都是勾；`Vue.config.devtools` 只有 H5 是勾，App 端和小程序都是叉，说明列写的是「只在Web环境下支持」。

同一栏里还有两项也是仅 H5：

- `Vue.config.keyCodes`，描述是「给 v-on 自定义键位别名」。小程序和 App 里本来就没有网页那样的键盘事件场景，这一项不支持也说得通。
- `Vue.config.performance`，描述是在浏览器开发工具的性能/时间线面板里启用组件初始化、编译、渲染和打补丁的性能追踪，说明列同样是「只在Web环境下支持」。

而 `Vue.config.silent`、`errorHandler`、`warnHandler`、`optionMergeStrategies`、`ignoredElements` 和 `productionTip` 一样，三端都是勾。所以不能笼统地说「Vue.config 在非 H5 不能用」，要看具体是哪一项。

还有一个容易和业务字段撞名的选项：组件选项 `comments`。它在官方表「Vue 选项」一栏，描述是「当设为 true 时，将会保留且渲染模板中的 HTML 注释」，同样只有 H5 是勾。

```js
export default {
  comments: true,
  data() {
    return { comments: [] }
  }
}
```

上面这段里，组件选项位置的 `comments: true` 是 Vue 的那个选项；`data` 里的 `comments: []` 只是一个普通的评论列表字段，和这个选项无关。

只在 H5 需要的话，用条件编译圈起来：

```js
// #ifdef H5
Vue.config.devtools = true
// #endif
```

这里要注意用 `#ifdef H5`，不要写成 `#ifndef MP`，因为 App 端也不支持这几项。

这几条我收进了 uniapp-compat-check 0.10.0（提交 e5dad62）。VUE018 只报会编进非 H5 端的 `Vue.config.devtools` / `keyCodes` / `performance`，`productionTip` 等其他全局配置不报，`app.config.performance` 这种 Vue 3 写法也不报。VUE019 只在组件选项 `comments` 的值是 `true` 或 `false` 时才报，值是数组或对象、或者是 methods 里的 `comments()` 方法都不报。注释和字符串里的字样不报。同一次更新还加了 VUE020（小程序不支持的 `$isServer`）和 VUE021（仅 H5 的 Vue 3 渲染辅助 API）。

检查离线、零依赖。这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 48375346873）。版本号 0.10.0 只写在 package.json 里，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在微信开发者工具或真机上把这几项逐个编译核对，判断依据是官方兼容表和仓库里的测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
