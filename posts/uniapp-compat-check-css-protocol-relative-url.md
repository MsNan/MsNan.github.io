---
title: "App 里背景图变成了本地文件：url(//cdn...) 在 uni-app 里按 file 协议解析"
date: 2026-11-30
category: 前端
tags: [JavaScript, uni-app, CSS]
description: "uniapp-compat-check 0.2.0 新增 CSS003：官方写明 App 端 url(//...) 按 file 协议解析，应改成 https；仅 H5 或排除 App 的写法不报。依据文档原文和本地测试，未做真机抓包。"
---

<div v-pre>

H5 里写背景图，很多人习惯用协议相对路径，省掉 `http:` / `https:`：

```css
.hero { background: url(//cdn.example.com/hero.png); }
```

浏览器会按当前页面的协议去拉这个地址，本地 https 站点上就是 https。这件事在 H5、甚至不少小程序场景里看起来没问题。但我对照 uni-app 官方「注意」页时看到一句很容易漏掉的话：`url(//alicdn.net)` 这类路径，要改成 `url(https://alicdn.net)`，因为在 App 端 `//` 是 file 协议。

也就是说，同一条 CSS 编进 App 之后，背景图可能被当成本地文件路径去解析，当然加载失败。页面在浏览器里是好的，进了 App 却缺图，排障时如果只查域名白名单或 CDN，会绕很远。

正确写法是把协议写死：

```css
.hero { background: url(https://cdn.example.com/hero.png); }
```

如果这条样式本来就只给 H5 用，也可以放进 `/* #ifdef H5 */`。只排除 App 的话，用 `/* #ifndef APP-PLUS */` 也可以。官方的意思是：这条规则针对的是会编进 App 的样式。

我按这个范围核过仓库夹具。`#ifdef H5 || MP-WEIXIN` 会进 H5 和微信小程序，但不会进 App，所以里面的 `url(//...)` 不应该按这条来报；`#ifdef MP-WEIXIN` 里的同样写法也不报。未加条件编译、会打进 App 的 `url(//cdn.example.com/hero.png)`，在 `pages/index.vue` 和独立的 `common.css` 里都会报。带引号的 `url("//...")`、`@import url('//fonts.example.com/x.css')` 同样会抓到。`url(https://...)`、`url(http://...)`、根路径 `url(/static/c.png)` 和相对路径 `url("./d.png")` 不报。

这些是 uniapp-compat-check 0.2.0（提交 e928e64）新增的 CSS003。今天在 Node v24.22.1 下跑仓库测试 30 条全绿，Actions 的 Node 18、20、22 通过（run 46295870691）。没有打 git tag，也没有发 Release。我没有在真实 App 包或云打包结果里抓过 file 协议请求，也没有用 HBuilderX 做过真机预览，判断依据是官方原文和本地夹具。

官方同一节还提到，H5 用 localhost 或 127.0.0.1 做本地服务时，手机 App 访问不到，要换成手机能访问的 IP。这和 `url(//...)` 不是同一条规则，工具也没有拿 localhost 来报。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
