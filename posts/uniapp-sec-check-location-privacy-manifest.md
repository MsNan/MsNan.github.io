---
title: 'uni-app 里用了 getLocation，manifest.json 里 requiredPrivateInfos 和 permission.desc 怎么配才不踩坑'
date: 2026-12-20
category: 前端
tags: [uni-app, 微信小程序, 隐私合规, 前端]
description: 'uniapp-sec-check 规则 MAN003 / MAN004 / MAN006 / MAN007：微信小程序定位接口在 manifest.json 中的声明细节与废弃字段清理。'
---

<div v-pre>

做微信小程序的定位功能时，不少同学都遇到过一种很憋屈的情况：在微信开发者工具里调用 `uni.getLocation` 或 `uni.chooseLocation` 一切正常，经纬度拿得稳稳的，结果一上传体验版或提审，定位直接报错失败，或者直接被审核打回。

这类问题大半不是定位代码本身写错了，而是 `manifest.json`（原生小程序是 `app.json`）里的两块声明没配齐：**`requiredPrivateInfos`** 和 **`permission['scope.userLocation'].desc`**。顺带还有一个经常在老项目里残留、其实早就失效的配置 `__usePrivacyCheck__`。

## 1. 漏配 requiredPrivateInfos：2022 年 7 月后发布的小程序会直接无法调用

从 2022 年 7 月 14 日起，微信要求小程序在使用以下 8 个地理位置相关接口前，必须在全局配置里通过 `requiredPrivateInfos` 显式声明：

- `getLocation`
- `getFuzzyLocation`
- `chooseLocation`
- `chooseAddress`
- `choosePoi`
- `onLocationChange`
- `startLocationUpdate`
- `startLocationUpdateBackground`

在 uni-app 里，这个字段要写在 `manifest.json` 的 `mp-weixin` 节点下：

```json
{
  "mp-weixin": {
    "requiredPrivateInfos": [
      "getLocation",
      "chooseLocation"
    ]
  }
}
```

这里有两个特别容易踩的细节：

1. **按实际用到的接口声明，不要乱塞**：只用了 `chooseLocation` 就不要顺手把 `getLocation` 和 `startLocationUpdateBackground` 也写进去。微信后台对 `getLocation` 等精确定位接口的开通审核很严格，声明了却没在核心场景里用，反而容易导致提审不通过。
2. **字段名区分大小写，且只认上述 8 个值**：偶尔会见到有人把 `chooseImage`、`getUserProfile` 甚至 `scope.userLocation` 写进 `requiredPrivateInfos`，这属于无效值，真正需要的是上面那 8 个地理位置接口名。

## 2. permission.scope.userLocation.desc 缺失或超过 30 字

只要代码里调了 `getLocation` 这类需要用户授权位置权限的接口，仅仅配 `requiredPrivateInfos` 还不够，还要在 `mp-weixin.permission` 里写清楚用途说明：

```json
{
  "mp-weixin": {
    "permission": {
      "scope.userLocation": {
        "desc": "用于展示附近门店及计算配送距离"
      }
    }
  }
}
```

微信官方对 `desc` 有两条明确约束：

- **不能为空**：缺了 `desc` 会导致权限弹窗文案缺失，提审直接不通过；
- **长度不能超过 30 个字**：超出 30 字会被截断或校验报错。

另外从实操经验看，文案尽量写具体业务场景（比如「用于展示附近门店及计算配送距离」），不要写「获取您的位置信息」「用于定位」这种空泛描述，不然即使格式过了，人工审核也容易打回要求补充具体用途。

## 3. 老项目里的 __usePrivacyCheck__ 可以删掉了

翻接手的老 uni-app 项目时，经常会在 `manifest.json` 的 `mp-weixin` 里看到一行：

```json
"__usePrivacyCheck__": true
```

这是 2023 年微信灰度推行新版隐私协议弹窗时的过渡开关。根据微信《小程序用户隐私保护指引》开发指南，2023 年 10 月 17 日之后，无论配不配这个字段，小程序都会默认走新的隐私保护机制，`__usePrivacyCheck__` 已经不再起作用了。

留着它虽然不会直接报错，但容易误导后来接手的同事以为隐私校验靠这个开关控制。实际上现在该做的是两件事：一是去微信公众平台后台把《用户隐私保护指引》里实际用到的隐私接口（位置、相册、剪贴板、手机号等）如实补齐；二是前端在触发隐私接口前处理好 `onNeedPrivacyAuthorization` 回调。

## 4. 提测前把这些配置项自动化扫一遍

项目大了之后，谁在哪个业务页面新加了一个 `uni.getLocation`、却忘了同步改 `manifest.json`，靠肉眼很难每次都盯住。我把这套检查规则整理进了一个离线、零依赖的静态自查 CLI 工具，发版前跑一遍，能自动对照源码里的定位和隐私接口调用，检查 `requiredPrivateInfos` 漏配/多配、`permission.desc` 缺失或超 30 字、以及废弃的 `__usePrivacyCheck__` 字段：

```bash
npx -y github:MsNan/uniapp-sec-check
```

仓库地址：https://github.com/MsNan/uniapp-sec-check

</div>
