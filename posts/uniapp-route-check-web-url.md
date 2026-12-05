---
title: '用 navigateTo 打开 https 网页为什么打不开'
date: 2026-12-05
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-route-check 0.2.0 的 RTE008：路由 API 和 navigator 不能打开 http(s) 网页，应改用 plus.runtime.openURL、window.open 或 web-view。依据官方文档和 CI，未做真机全量跳转核对。'
---

<div v-pre>

做 uni-app 的时候，想从页面里打开一个 https 链接，很容易写成：

```js
uni.navigateTo({ url: 'https://example.com' })
```

或者在模板里写 `<navigator url="https://example.com">`。这在页面路由里是行不通的。uni-app 路由文档写得很清楚：目标必须是 `pages.json` 里注册的本地页面。`navigateTo`、`redirectTo`、`reLaunch`、`switchTab` 和 `navigator` 都是这个范围，不能拿它们去打开 `http://` 或 `https://` 网页。打开网页要用 `plus.runtime.openURL`、`window.open`，或者用 `web-view` 组件。

我把这条收进了 uniapp-route-check 0.2.0（提交 94db1d3）。新规则 RTE008 会检查这几种路由 API 和 `navigator` 的目标是不是网页地址，大小写都行（比如 `HTTPS://EXAMPLE.COM/x` 也会报）。如果只是查询参数里带着 `https://`，例如 `uni.navigateTo({ url: '/pages/detail/detail?src=https://example.com' })`，这不是在打开网页，不会报 RTE008，也不会再误报成「未注册页面」。`plus.runtime.openURL`、`window.open` 和 `<web-view>` 是文档里的正确写法，检查不会对它们报警。某一行不想查，可以在该行或上一行写 `route-check-ignore`。

同一次更新还加了 RTE009：查询参数字面量里有空格，或 url 表达式里用了未经 `encodeURIComponent` 包裹的 `JSON.stringify`，也会报错。官方示例就是 `'...?item=' + encodeURIComponent(JSON.stringify(item))`。这两条都只看源码里能静态看到的路径。

这个检查离线、零依赖，不联网。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47398796262）。package.json 版本是 0.2.0，没有打 git tag，也没有发 GitHub Release，也没有发 npm。我没有在本地再跑 npm test，也没有在微信开发者工具里对真实项目做全量跳转核对，判断依据是官方路由 / navigator 文档和仓库里的测试夹具。

仓库：https://github.com/MsNan/uniapp-route-check

</div>
