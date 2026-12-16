---
title: 'App 里调 plus 没问题，编到 H5 和小程序为什么会出问题'
date: 2026-12-16
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 的 APP001：plus、Native.js 是 App 特有能力，出现在会编进 H5、小程序或快应用的代码里会报。用自建小样例对比 #ifdef APP-PLUS、#ifndef MP、#ifdef APP-PLUS || H5、typeof plus 判断和 platforms/app-plus 的结果。未在真机或开发者工具验证。'
---

<div v-pre>

平时排查 uni-app 跨端问题，常见的是 H5 上好好的，编到小程序或 App 才出错。也有反过来的情况：在 App 上写好的代码里用了 `plus`，同一份代码再去编 H5 或小程序，就可能出问题。uniapp-compat-check 里查这件事的规则是 APP001，之前一直没有单独写过，今天补上。

**官方把它列在哪一类**

uni-app 官方「注意事项」里有一节「App正常，小程序、H5异常的可能性」，下面写的是：

> 代码中使用了App端特有的plus、Native.js、subNVue、原生插件等功能

前面「小程序或App正常，但H5异常的可能性」一节里也提到，App 端使用了 App 特有的 API 和功能，比如 plus、Native.js、subNVue、原生插件等。也就是说，`plus` 和 Native.js 在 App 上是正常能力，问题出在它们被编进了小程序或 H5。

APP001 的说明是：plus、Native.js 等是 App 特有能力，编进 H5 或小程序会无法运行，须用 `#ifdef APP-PLUS`（或 APP）包裹。

**自己搭了一个小样例**

仓库自带的 `bad-app` 里只有一处 `plus`，在 `pages/index.vue` 第 31 行的 `plus.runtime.quit();`。为了把几种条件编译的写法放在一起对比，我在仓库外面另建了一个很小的项目，`pages/index/index.vue` 的 script 部分是这样的：

```js
export default {
  methods: {
    checkUpdate() {
      plus.runtime.getProperty(plus.runtime.appid, (info) => {
        console.log(info.version);
      });
    },
    openUrl(url) {
      // #ifdef APP-PLUS
      plus.runtime.openURL(url);
      // #endif
      // #ifndef MP
      plus.navigator.setStatusBarStyle('dark');
      // #endif
      // #ifdef APP-PLUS || H5
      plus.screen.lockOrientation('portrait-primary');
      // #endif
      // #ifdef APP
      plus.device.vibrate(100);
      // #endif
    },
    closeSplash() {
      if (typeof plus !== 'undefined') {
        plus.navigator.closeSplashscreen();
      }
    },
  },
};
```

另外 `utils/native.js` 里放了一个自己定义的 `plus(a, b)` 函数、一处 `window.plus.os.name`，以及 `plus.android.importClass` 这种 Native.js 的调用；`platforms/app-plus/exit.js` 里放了 `plus.runtime.quit()`。

本地（Node v24.22.3）在这个项目目录里运行 `node bin/cli.js .`，结果是：

```text
uniapp-compat-check：扫描 5 个文件（manifest: manifest.json），9 个错误，0 个警告，0 个提示

[APP001] App 专用 API（plus / Native.js）出现在非 App 代码
  - 错误 pages/index/index.vue:9  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 pages/index/index.vue:9  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 pages/index/index.vue:18  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 pages/index/index.vue:21  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 pages/index/index.vue:29  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 utils/native.js:6  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 utils/native.js:11  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。
  - 错误 utils/native.js:17  使用了 plus.*。官方：plus 是 App 特有 API，编进 H5 或小程序无法运行。请用 // #ifdef APP-PLUS 包裹。

[WEB001] 非 H5 使用浏览器对象
  - 错误 utils/native.js:6  使用了浏览器对象 window。官方：非 H5 端的 JS 跑在独立引擎里，没有该对象。非 H5 端没有 window；需要浏览器对象时请用条件编译或 App 端 renderjs。
```

**逐条看**

第 9 行一行里有 `plus.runtime.getProperty` 和 `plus.runtime.appid` 两个 `plus.`，所以同一行报了两次。

第 15 行在 `#ifdef APP-PLUS` 里，没有报。第 24 行在 `#ifdef APP` 里，也没有报，这和规则说明里写的「`#ifdef APP-PLUS`（或 APP）」一致。

第 18 行我觉得最容易弄错。它外面是 `#ifndef MP`，看起来像是排除了小程序，但 `#ifndef MP` 排除的只是小程序，H5 仍然会编进去，所以还是报了。

第 21 行的 `#ifdef APP-PLUS || H5` 同理，它明确包含了 H5，也会报。

第 29 行外面套了 `if (typeof plus !== 'undefined')`。这种运行时判断工具不分析，它只认条件编译、renderjs 和 `platforms/` 目录，所以这一行照样报。

`utils/native.js` 第 1 行自己定义的 `plus(a, b)` 没有报，因为 APP001 找的是 `plus.` 这种属性访问。第 11 行的 `plus.android.importClass` 是 Native.js 调用，按 `plus.*` 报出来。第 9、16 行注释里的 Native.js 字样没有报。`platforms/app-plus/exit.js` 里的 `plus.runtime.quit()` 也没有报，这个目录下的文件只参与 App 编译。

**怎么改**

把 `plus` 相关的代码放进 `// #ifdef APP-PLUS`，或者放进 `platforms/app-plus` 目录。H5 和小程序上需要的同类功能，换成各自能用的写法，比如 H5 打开链接可以用 `window.open`，但这部分要另外放进 `#ifdef H5`。

本地 `npm test` 共 83 个测试，全部通过。仓库当前是 v0.11.0，最新提交 ee4e3b1，这次加的是 VUE022，APP001 本身没有改动。

**说明**

工具只做静态检查，不改代码。我没有把带 `plus` 的页面实际编到 H5 或微信开发者工具里去看报错，上面的依据是官方注意事项文档、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
