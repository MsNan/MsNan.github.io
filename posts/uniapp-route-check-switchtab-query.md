---
title: "switchTab 不能带参数，reLaunch 去 tabBar 也不行"
date: 2026-12-04
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: "uniapp-route-check 0.1.0 的 RTE004 / RTE005：switchTab 不能带查询参数，reLaunch 去 tabBar 时也不能带。另覆盖未注册页面和 navigator 的 .vue 后缀。"
---

<div v-pre>

tab 之间跳转，有人会写成：

```js
uni.switchTab({ url: '/pages/user/user?id=1' })
```

微信的 wx.switchTab 写得很清楚：路径后面不能带参数。带了 `?`，这条跳转会失败。reLaunch 本身可以打开任意页面，但如果目标是 tabBar 页，uni-app 路由文档同样要求不能带参数。

这和「navigateTo 不能去 tabBar」是另一类问题。我在 uniapp-route-check 0.1.0（提交 876775a）里用 RTE004 抓 switchTab 的 url 带了查询参数，用 RTE005 抓 reLaunch / `open-type="reLaunch"` 打开 tabBar 页时带了参数。路径是字面量、只在 `?` 后面拼接参数的，可以静态判断；路径本身是变量的会跳过。

另外两条也容易踩：目标路径没有写进 `pages.json` 或 `app.json`（含分包）会直接打不开，对应 RTE006；`<navigator url="/pages/list/list.vue">` 这种加了 `.vue` / `.nvue` / `.uvue` 后缀的写法，官方 navigator 文档明确说不能加，对应 RTE007。

这个检查离线、零依赖，只看源码里能确定的路径，不联网。测试 19 个，GitHub Actions 的 Node 18、20、22 全部通过（run 47176941964）。版本 0.1.0，未打 tag、未发 Release、未发 npm。仓库维护时在练习项目 bishe-kit 的 client 和 taohaowu-shop 上做过冒烟，没有报错。我没有在微信开发者工具里对真实上线项目做全量跳转核对，依据是官方文档和仓库测试。

仓库：https://github.com/MsNan/uniapp-route-check

</div>
