---
title: "navigateTo 跳到 tabBar 页为什么会失败"
date: 2026-12-04
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: "uniapp-route-check 0.1.0：navigateTo / redirectTo 不能打开 tabBar 页，只能用 switchTab。依据官方路由文档和 CI，未做真机全量跳转核对。"
---

<div v-pre>

做 uni-app 或微信小程序时，底部 tab 页如果用 `uni.navigateTo({ url: '/pages/index/index' })`，或 `<navigator url="/pages/index/index">` 去打开，控制台里常见一句：`navigateTo:fail can not navigateTo a tabbar page`。

这不是偶发 bug。uni-app 路由文档和微信的 wx.navigateTo 都写明了：`navigateTo`、`redirectTo` 只能打开非 tabBar 页面，跳转 tabBar 只能用 `switchTab`（组件则要设 `open-type="switchTab"`）。`redirectTo` 同样不能去 tabBar，否则是同一类失败。

这类问题 ESLint 一般抓不住，因为它不读 `pages.json` 里的 tabBar 配置。我把这条收进了离线检查 uniapp-route-check 0.1.0（提交 876775a）。RTE001 会报 `navigateTo`，以及默认或 `open-type="navigate"` 的 `navigator`，目标是 tabBar 页；RTE002 管 `redirectTo` / `open-type="redirect"`。它只看源码里能静态看到的路径，例如 `url: '/pages/index/index'`，以及 `url: '/pages/index/index?id=' + id` 这种路径是字面量、只在查询部分拼接的写法。变量或路径中间拼接（`url: p`、`'/pages/' + name`）会跳过，避免误报。

同仓库还覆盖了 switchTab 用错目标或带参数、reLaunch 去 tabBar 时带参数、目标页未在 pages.json / app.json 注册、navigator 的 url 加了 `.vue` 后缀，一共 7 条规则，测试 19 个。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47176941964）。package.json 版本是 0.1.0，没有打 git tag，也没有发 GitHub Release，也没有发 npm。仓库维护时在练习项目 bishe-kit 的 client 和 taohaowu-shop 上做过冒烟，都是 0 错误 0 警告 0 提示。我没有在微信开发者工具里对着真实上线项目做全量跳转核对，判断依据是官方路由文档、navigator 文档和仓库测试。页面栈超过 10 层这类运行时才能知道的情况，这个检查故意不覆盖。

仓库：https://github.com/MsNan/uniapp-route-check

</div>
