---
title: '微信小程序上线前最容易漏掉的 3 个开发期习惯：直连 api.weixin.qq.com、setEnableDebug 没关、urlCheck 设为 false'
date: 2026-12-20
category: 前端
tags: [微信小程序, uni-app, 安全, 前端]
description: 'uniapp-sec-check 规则 SEC006 / DBG003 / NET003：梳理微信小程序开发期容易顺手留下、上线前必炸的三个配置与代码写法。'
---

<div v-pre>

做 uni-app 或微信小程序项目，很多上线前的事故其实不是业务逻辑写错了，而是开发阶段为了联调方便随手留下的「临时写法」，提审甚至发到正式版之后才暴露出来。

最近整理上线前自查清单的时候，我把最容易在开发期顺手写进去、但上线一定会出问题的三个点单独拎了出来：前端直连 `api.weixin.qq.com`、`setEnableDebug` 忘记关，以及 `manifest.json` 里的 `urlCheck: false`。

## 1. 前端代码里直接请求 api.weixin.qq.com

刚接触小程序登录或者订阅消息时，最常见的一个捷径是：拿到 `uni.login()` 返回的 `code` 后，直接在前端用 `uni.request` 去调 `https://api.weixin.qq.com/sns/jscode2session`，把 `appid` 和 `secret` 一起传过去换 `openid`。

在微信开发者工具里如果勾了「不校验合法域名」，这段代码能跑通，于是很容易一路留到提审前。这里其实同时踩了两个硬坑：

1. **域名根本配不进去**：微信官方文档明确写着，`api.weixin.qq.com` 不能配置为小程序的服务器合法域名，相关接口不允许在小程序端直接调用。一旦关掉「不校验域名」或者发到体验版/正式版，请求直接被拦截。
2. **AppSecret 等于明文公开**：小程序包（`.wxapkg`）是可以反编译的。把 `AppSecret` 写在前端代码或 `VITE_` / `VUE_APP_` 开头的环境变量里，打包后都会原样落进静态产物里。谁解包拿到 `AppSecret`，就能直接换取 `access_token` 调后台接口。

正确做法只有一条：前端只把 `code` 传给自己的业务后端，由后端拿着 `AppSecret` 去请求 `api.weixin.qq.com`，再把业务登录态（比如 token）返回给前端。如果旧代码已经把 `AppSecret` 提交进过仓库，别只删代码，记得去微信公众平台重置一遍密钥。

```js
// 错误：前端直接拿 code + secret 请求微信官方接口
uni.request({
  url: 'https://api.weixin.qq.com/sns/jscode2session',
  data: { appid, secret: 'xxx', js_code: code, grant_type: 'authorization_code' }
})

// 正确：把 code 交给自己后端换登录态
uni.request({
  url: 'https://api.example.com/auth/wx-login',
  method: 'POST',
  data: { code }
})
```

## 2. wx.setEnableDebug({ enableDebug: true }) 对正式版也生效

另一个很容易被忽略的 API 是 `wx.setEnableDebug`（或 `uni.setEnableDebug`）。

开发时为了在真机上看 console 日志和网络请求，有人会在 `App.vue` 的 `onLaunch` 里随手加一行：

```js
// 联调时图省事写死了 true
uni.setEnableDebug({ enableDebug: true })
```

很多人以为开发版、体验版才有调试面板，发成正式版会自动屏蔽。实际上微信文档专门提醒过：**`setEnableDebug` 对正式版小程序同样生效**，而且打开一次之后会在客户端持久保持，直到再次调用 `enableDebug: false` 或者用户删除小程序。

上线前如果忘了删这行代码，普通用户打开正式版小程序时，屏幕右下角就会多出一个绿色的 `vConsole` 悬浮按钮，点开能直接看到所有 `console.log` 和接口返回数据。

如果真有线上排查需求，应该通过环境判断或者隐藏触发方式（例如连点版本号多次、且校验白名单账号）按需开启，绝不要在 `onLaunch` 里无条件写死 `enableDebug: true`。

## 3. manifest.json 里的 mp-weixin.setting.urlCheck: false

第三个是配置项的问题。在 uni-app 项目的 `manifest.json` 中，`mp-weixin.setting` 下经常能看到：

```json
{
  "mp-weixin": {
    "setting": {
      "urlCheck": false
    }
  }
}
```

这个选项对应微信开发者工具里的「不校验合法域名、web-view（业务域名）、TLS 版本以及 HTTPS 证书」。

本地联调用 `http://` 或内网 IP 时把它关掉很正常，但如果长期设成 `false`，团队在开发阶段就完全感知不到以下问题：

- 代码里混进了未配置在微信公众平台白名单里的新接口域名；
- 某个接口地址还写着 `http://` 而不是 `https://`；
- 测试环境证书配置不规范、TLS 版本不达标。

结果就是开发者工具里一切正常，一上传体验版或正式版，接口全部 `request:fail url not in domain list`。建议在提测前就把 `urlCheck` 改回 `true`，把域名和 HTTPS 问题提前在开发工具阶段暴露出来。

## 用静态自查把这几类坑拦在提审前

靠人肉 Code Review 去翻几十个文件和 `manifest.json` 很容易漏，尤其是多人协作或者临近发版赶进度的时候。我把这些有明确官方文档依据的上线前检查项做成了一个零依赖的离线自查工具，发版前跑一条命令就能扫出 `api.weixin.qq.com` 直连、`AppSecret` 硬编码、`setEnableDebug` 开启、`urlCheck: false`、明文 `http://` 等问题，也支持直接放进 CI 里卡门禁：

```bash
npx -y github:MsNan/uniapp-sec-check
```

仓库地址：https://github.com/MsNan/uniapp-sec-check

</div>
