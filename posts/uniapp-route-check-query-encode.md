---
title: '跳转参数里有空格或 JSON.stringify，不编码会传失败'
date: 2026-12-05
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-route-check 0.2.0 的 RTE009：查询参数里的空格，以及未经 encodeURIComponent 包裹的 JSON.stringify，需要按官方示例编码。依据官方文档和 CI，未做真机全量跳转核对。'
---

<div v-pre>

把一个对象或带空格的名字塞进页面参数，常见写法是：

```js
uni.navigateTo({ url: '/pages/detail/detail?item=' + JSON.stringify(item) })
uni.navigateTo({ url: '/pages/detail/detail?name=hello world' })
```

uni-app 路由文档和 navigator 文档都说了：参数里出现空格等特殊字符时要编码。官方示例是：

```js
uni.navigateTo({ url: '/pages/detail/detail?item=' + encodeURIComponent(JSON.stringify(item)) })
```

只 `JSON.stringify` 而不套 `encodeURIComponent`，或者把空格直接写在 `?` 后面，都可能传失败。模板字符串里的 `${JSON.stringify(item)}` 是同一类问题。还有一种更容易写反：`JSON.stringify(encodeURIComponent(item))`，编码包在 stringify 里面，并不是官方那种「先序列化再编码」，检查还是会报。

我在 uniapp-route-check 0.2.0（提交 94db1d3）里用 RTE009 抓这两类未编码参数，`navigator` 的 `:url` 同样检查。按官方示例包了 `encodeURIComponent(JSON.stringify(...))` 的不会报；普通的 `'...?id=' + id` 也不会仅仅因为有拼接就误报。

同一次更新的 RTE008 管另一件事：用 `navigateTo` / `redirectTo` / `reLaunch` / `switchTab` 或 `navigator` 去打开 `https://` 网页。路由 API 只能跳本地已注册页面，打开网页请用 `plus.runtime.openURL`、`window.open` 或 `web-view`。查询参数里带着 `https://` 不算打开网页，不会报。

检查离线、零依赖。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47398796262）。版本 0.2.0，未打 tag、未发 Release、未发 npm。我没有在本地再跑 npm test，也没有在微信开发者工具里对真实项目做全量跳转核对，依据是官方文档和仓库测试。

仓库：https://github.com/MsNan/uniapp-route-check

</div>
