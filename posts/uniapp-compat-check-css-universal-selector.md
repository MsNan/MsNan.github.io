---
title: "写了 * { box-sizing }，小程序样式却丢了：uni-app 非 H5 不认通用选择器"
date: 2026-11-30
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: "uniapp-compat-check 0.2.0 新增 CSS001：官方写明非 H5 不支持 * 选择器；属性选择器、属性值乘法和 :nth-child 不报。依据文档原文和本地 30 条测试，未做真机完整编译。"
---

<div v-pre>

前两天写过 uni-app 条件编译那两篇，一篇说 ESLint 抓不住 `#ifdef`，一篇说 `#ifdef H5 || MP-WEIXIN` 里的 `document` 还是会进小程序。今天想补一个更容易被当成「样式问题」的坑：H5 调试看起来一切正常，一编微信小程序，全局样式却像没写过一样。

我后来对过官方「注意」页，里面写得很直接：非 H5 端不支持 `*` 选择器。很多人会在 `App.vue` 或全局 CSS 里随手写：

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
```

这在浏览器里完全合法。编到小程序或 App 之后，这条规则不会按你在 H5 里看到的方式生效。页面边距、盒模型一下子对不上，看起来像「样式丢了」，其实是选择器本身在非 H5 端就不被支持。

修法也很具体。只给 H5 用的，就用条件编译包起来：

```css
/* #ifdef H5 */
* { box-sizing: border-box; margin: 0; padding: 0; }
/* #endif */
```

各端都要重置盒模型的，就不要用 `*`，改成自己的页面根节点或具体 class。注意：`#ifdef H5 || MP-WEIXIN` 仍然会编进微信小程序，块里的 `*` 一样有问题，得再包一层 `#ifdef H5`，或把这段拆走。这和前两天说的 `document` 是同一类条件编译范围问题。

还有几个容易误判的写法，并不是 `*` 选择器。属性选择器 `[class*="foo"]` 里的 `*` 是「包含」匹配；`width: 10px * 2` 是属性值里的运算；`:nth-child(2n * 1)` 是伪类参数。这些都不该当成通用选择器处理。

这几条我写进了 uniapp-compat-check 0.2.0（提交 e928e64）的 CSS001 规则里。今天在 Node v24.22.1 下对着这个提交跑仓库测试，30 条全绿；GitHub Actions 的 Node 18、20、22 也通过（run 46295870691）。用仓库自带的夹具复核过：`bad-app` 里，写在 `pages/index.vue` 和独立 `common.css` 中的 `*` 都会报 CSS001；`clean-app` 里的 `[class*="foo"]`、属性值乘法、`:nth-child` 以及被 `/* #ifdef H5 */` 包住的 `*`，一条都不报；`mixed-app` 里写在 `#ifdef H5 || MP-WEIXIN` 中的 `*` 会报，内层仅 H5 的 `*` 不报。package.json 版本是 0.2.0，没有打 git tag，也没有发 GitHub Release。

我没有用微信开发者工具或 HBuilderX 对真实项目做过一次完整编译来核对这条规则的观感，结论依据是官方「注意」页原文，再加上本地夹具和测试。这个工具只做确定性规则，不替代 ESLint，也不扫描密钥。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
