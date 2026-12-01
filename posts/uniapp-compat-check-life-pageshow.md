---
title: "组合式组件里监听页面显示，不要写 onShow，更不要从 vue 里导入"
date: 2026-12-01
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: "uniapp-compat-check 0.3.0 的 LIFE001 另一角度：组合式组件应使用 onPageShow/onPageHide，且须从 @dcloudio/uni-app 导入。依据官方文档和 CI，未做真机完整编译。"
---

<div v-pre>

换到 `<script setup>` 之后，我见过一种比较隐蔽的失效：页面自己的 `onLoad` 还好排查，组件想在每次页面显示时刷新一次数据，随手写了 `onShow`，结果要么和页面钩子搅在一起，要么压根没执行。

官方 Vue3 组合式 API 页有一句专门说明：应用和页面都有 `onShow`、`onHide`，会重名；所以在组合式的组件里监听页面显示和隐藏，要改成 `onPageShow` 和 `onPageHide`。这两个名字同样不是 Vue 自带的，得从 `@dcloudio/uni-app` 导入。

也就是说，这里其实有两件事容易一起搞错。第一件是钩子名字：组件里不要用页面的 `onShow`。第二件是导入来源：即便写对了 `onPageShow`，如果写成 `import { onPageShow } from 'vue'`，一样不会按 uni-app 的页面生命周期去注册。

```js
// 组件里不要这样
import { onShow, onPageShow } from 'vue'

// 应该这样
import { onPageShow, onPageHide } from '@dcloudio/uni-app'
```

Vue2 项目也是同一条分界。基础组合式 API 从 `@vue/composition-api` 导入，生命周期还是要从 `@dcloudio/uni-app` 导入，不能因为已经在用 `@vue/composition-api`，就把 `onReady` 一并从那里引入。

选项式可以继续写 `export default { onLoad() {}, onShow() {} }`，不用改导入。`onMounted` 仍然从 `vue` 来。

我在 uniapp-compat-check 0.3.0（提交 c314990）里用 LIFE001 抓错误导入。除了常见的 named import，多行别名、`export { onLaunch } from 'vue'`、`const { onHide } = require('vue')`，以及 `vue/dist/vue.runtime.esm-bundler.js` 这类子路径，都会被当成错误来源。字符串和注释里的示例代码、纯类型导入不会报。选项式页面里的 `onLoad()` 也不会报。

夹具方面：`setup-bad.vue` 同时覆盖了从 `vue` 引入 `onLoad` 和从 `@vue/composition-api` 引入 `onReady`；`setup-ok.vue` 是拆开的正确导入，clean-app 扫描结果里没有 LIFE001。

这次提交的 GitHub Actions 在 Node 18、20、22 上都是成功（run 46486147226）。版本号 0.3.0，未打 tag、未发 Release。我没有在真实小程序工程或微信开发者工具里完整编译核对组件 `onPageShow` 的实际触发时机，判断依据是官方文档和仓库测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
