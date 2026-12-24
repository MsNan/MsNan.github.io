---
title: '微信小程序主包超 2MB 传不上去？uni-app 分包配置与 optimization.subPackages 踩坑笔记'
date: 2026-12-24
category: 前端
tags: [uni-app, 微信小程序, 前端, Vue]
description: '基于 vue-uniapp-skills uniapp-subpackages 梳理 uni-app 微信小程序分包划分、manifest.json optimization.subPackages 开关、preloadRule 预加载及代码依赖分析瘦身方法。'
---

<div v-pre>

做 uni-app 微信小程序项目，业务跑个两三个月，最容易卡住发版的往往不是功能 Bug，而是点击上传时微信开发者工具弹出那句熟悉的报错：**主包体积超过 2MB**。

很多同学的第一反应是去 `pages.json` 里把几个页面挪到 `subPackages`，结果重新编译一看，主包只小了几十 KB，`common/vendor.js` 还是撑得满满的。我自己带项目拆包时也反复踩过几次，下面把一套实操下来最省时间的分包与瘦身排查顺序整理出来。

## 1. 先分清主包里到底该留什么

微信小程序当前限制主包不超过 2MB、总包不超过 20MB（以官方最新限制为准）。主包不是“越空越好”，有些东西微信本身就要求必须在主包里：

- `tabBar` 配置的所有页面（放分包会直接报错或无法跳转）
- 启动首页、登录/授权页
- 多个分包都会用到的公共组件和核心 `utils`（比如请求封装、权限判断、Pinia store）

剩下的订单、售后、设置、报表、活动页，按业务域拆进独立目录，不要堆在 `pages/` 下面。典型的 `pages.json` 配置长这样：

```json
{
  "pages": [
    { "path": "pages/index/index" },
    { "path": "pages/mine/mine" }
  ],
  "subPackages": [
    {
      "root": "pkg-order",
      "pages": [
        { "path": "list/list" },
        { "path": "detail/detail" }
      ]
    },
    {
      "root": "pkg-user",
      "pages": [
        { "path": "setting/setting" }
      ]
    }
  ],
  "preloadRule": {
    "pages/index/index": {
      "network": "all",
      "packages": ["pkg-order"]
    }
  }
}
```

这里有两个细节新手经常写错：

1. **跳转路径必须带上分包 root**：进入订单详情要写 `/pkg-order/detail/detail?id=1`，不能按习惯写成 `/pages/detail/detail`。
2. **分包之间不能互相引用资源**：`pkg-order` 里的页面不能直接 import `pkg-user` 里的组件、JS 或静态图片。如果两个分包都要用同一份工具函数或组件，统一抽回主包。

加了 `preloadRule` 之后，用户在首页停留时微信就会在后台静默拉取 `pkg-order`，点进订单列表基本感觉不到加载延迟。

## 2. 拆完包主包没变小？八成漏了 optimization.subPackages

这是最常见的坑。只改 `pages.json` 移动页面路径时，如果分包页面引用了某个只在该分包里用到的 npm 包或大组件，uni-app 默认依然会把它打进主包的 `common/vendor.js`。

必须去 `manifest.json` 的 `mp-weixin` 节点下显式打开分包优化开关：

```json
{
  "mp-weixin": {
    "optimization": {
      "subPackages": true
    }
  }
}
```

打开之后，编译器会做一次引用归属分析：**只被某一个分包引用的 JS 模块、组件和静态资源，才会真正挪进该分包自己的 `vendor.js`**。

要注意它的边界条件：只要某个大库（比如 `echarts` 或某个富文本解析器）同时被两个分包引用，或者不小心在主包 `main.ts` 里顺手 import 了一次，它还是会被抬回主包。

## 3. 别靠猜，用「代码依赖分析」看真实占比

拆完包如果还是接近 2MB，不要盲目删代码，直接打开 **微信开发者工具 → 右上角详情 → 基本信息 → 代码依赖分析**。

里面会按主包和各分包列出每个文件占了多少 KB，通常一眼就能抓出三个大头：

1. **全量引入的图表库或 UI 库**：比如直接 `import * as echarts from 'echarts'`，一个文件就能吃掉七八百 KB。小程序端要么去 ECharts 官网做在线定制构建（只勾折线/柱状/饼图），要么换更轻量的 `uCharts`。UI 库（如 uView / uv-ui）也要确认按需 easycom 引入，别在入口全量挂载。
2. **塞在 `static/` 目录里的大图**：很多人把 banner、空状态插画、引导页背景图全扔在 `static/` 里，两张 300KB 的 PNG 就能把主包空间吃掉一大块。经验线很简单：**超过 50KB 的静态图片一律传 OSS/CDN，代码里只放 HTTPS 链接**；小图标优先用 iconfont 或按需 SVG。
3. **误打进来的工具库**：像 `moment.js` 连带所有语言包、整个 `lodash`（而不是 `lodash-es` 或单函数），换成 `dayjs` 或手写十几行工具函数，主包往往立减几百 KB。

## 4. 一份发版前自查清单

每次新增业务模块准备提审前，按这四条过一遍基本不会再被 2MB 卡住：

- 新模块先建分包目录，不往主包 `pages/` 硬塞。
- `manifest.json` 已开启 `mp-weixin.optimization.subPackages: true`。
- 跑一次生产构建，在微信开发者工具里点开「代码依赖分析」，确认主包留出 200KB–300KB 的余量（方便后续加隐私弹窗或热修）。
- `static/` 下没有大于 50KB 的未压缩图片，也没有跨分包引用。

这套 uni-app 分包与体积规范我整理在了平时配合 AI 写代码用的规则集里，有需要的同学可以直接参考：https://github.com/MsNan/vue-uniapp-skills

</div>
