---
title: '写了 transition 和 keep-alive，到了 App 和小程序怎么没效果'
date: 2026-12-06
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.6.0 的 VUE006：官方兼容表里 transition / keep-alive 仅 H5 可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

H5 里给列表加个淡入淡出，或用 keep-alive 把切走的组件缓存下来，是很顺手的写法：

```html
<transition name="fade">
  <view v-if="show">内容</view>
</transition>

<keep-alive>
  <comp />
</keep-alive>
```

放到 uni-app 里，H5 还能看到效果，App 和小程序端却常常像没写一样。官方 Vue 2 / Vue 3 API 兼容表对这几个内置组件的划分是：`transition`、`transition-group`、`keep-alive` 只在 H5 可用，App 和小程序都不可用。PascalCase 的 `<Transition>`、`<KeepAlive>` 也是同一组。如果这段必须保留，要用条件编译限制在 H5：

```html
<!-- #ifdef H5 -->
<keep-alive>
  <comp />
</keep-alive>
<!-- #endif -->
```

不要和样式里的 `transition: all .2s` 混在一起，那是 CSS 属性，不是这个内置组件。uni-app 自己的 `<uni-transition>` 也不在这张表里，不能当成同一个东西。

我在 uniapp-compat-check 0.6.0（提交 7d0510b）里用 VUE006 抓会编进非 H5 端的这几个标签。注释里的示例、`<script>` 里的字符串、样式里的 `transition` 属性，以及 `<uni-transition>` 都不会报。官方兼容表还提到 Teleport 在微信、支付宝、京东小程序从列出的版本起可用，这条检查故意没把它算进去。

同一次还加了小程序不支持的 `v-once` / `v-pre` 和动态组件 `component`，以及仅 H5 的 `v-cloak` / `v-is`，依据同样是这两张官方兼容表。

检查离线、零依赖。这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 47554916548）。版本号写在 package.json 里，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在本地再跑 npm test，也没有在已上线项目里用开发者工具把过渡和缓存全核对一遍。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
