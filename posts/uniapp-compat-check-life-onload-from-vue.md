---
title: "从 vue 引入 onLoad，小程序生命周期为什么不执行"
date: 2026-12-01
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: "uniapp-compat-check 0.3.0 新增 LIFE001：组合式里的 onLoad/onShow 须从 @dcloudio/uni-app 导入，不能从 vue 引入。选项式与 onMounted 不报。依据官方文档和 CI，未做真机完整编译。"
---

<div v-pre>

昨天写过 uni-app 里 `*` 选择器在非 H5 端不生效的事。今天想补一个更像「逻辑没跑」的坑：页面已经改成组合式 API，也写了 `onLoad`，H5 调试有时还能看不出异常，一编到微信小程序，生命周期回调却像没注册过一样。

最常见的写法，是把 uni-app 的页面钩子和 Vue 的 API 写在同一行：

```js
import { ref, onLoad, onShow } from 'vue'
```

这在语法上完全合法，可 `vue` 包里并没有这些页面生命周期。官方 Vue3 组合式 API 文档写得很清楚：基础组合式 API 从 `vue` 包导入；应用生命周期和页面生命周期，要从 `@dcloudio/uni-app` 导入。Vue2 也是同一思路，只是基础 API 走 `@vue/composition-api`，生命周期仍然从 `@dcloudio/uni-app` 来。

正确写法可以按官方示例拆开：

```vue
<script setup>
import { ref } from 'vue'
import { onLoad, onShow } from '@dcloudio/uni-app'

const title = ref('ok')
onLoad(() => {})
onShow(() => {})
</script>
```

如果还在用选项式，不必改导入：

```js
export default {
  onLoad() {},
  onShow() {},
}
```

`onMounted`、`ref`、`computed` 这些本来就是 Vue 的，继续从 `vue` 导入即可。

官方同一页还提到：应用和页面都有 `onShow` / `onHide`，组合式写法里会重名。所以在组件里要监听页面显示或隐藏，应使用 `onPageShow` / `onPageHide`，同样从 `@dcloudio/uni-app` 导入。页面本身继续用 `onShow` 就可以。

我把这条写成了 uniapp-compat-check 0.3.0（提交 c314990）的 LIFE001。它会抓从 `vue` 或 `@vue/composition-api` 导入（也包括 `vue/dist/...` 这类子路径），以及 `export { onLaunch } from 'vue'`、`const { onHide } = require('vue')` 这类写法。注释、字符串里的示例、`import type { onLoad } from 'vue'` 这种仅类型导入，还有选项式的 `onLoad()`，都不会报。

对照仓库夹具：`bad-app/pages/setup-bad.vue` 里从 `vue` 引入的 `onLoad` / `onShow`、从 `@vue/composition-api` 引入的 `onReady` 会报 LIFE001；同项目里选项式的 `pages/index.vue` 不报。`clean-app/pages/setup-ok.vue` 从 `@dcloudio/uni-app` 引入生命周期，整份 clean-app 没有 LIFE001。

GitHub Actions 对这次提交的 Node 18、20、22 测试都通过（run 46486147226）。测试从 30 条加到 37 条，规则从 9 条加到 10 条。package.json 版本是 0.3.0，没有打 git tag，也没有发 GitHub Release。我没有用微信开发者工具或 HBuilderX 对真实项目做过一次完整编译来核对观感，结论依据是官方组合式 API 文档原文，再加上仓库夹具和 CI。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
