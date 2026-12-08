---
title: '全局 Vue.nextTick 只在 H5 可用，this.$nextTick 才是各端都认的'
date: 2026-12-08
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.8.0 的 VUE014：官方 Vue 2 兼容表里全局 Vue.nextTick 仅 H5 可用；this.$nextTick 和 Vue 3 的 nextTick 各端可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

改完数据想等视图更新完再量尺寸、再聚焦，常见会写 nextTick。uni-app 里容易把两种写法当成同一个：

```js
Vue.nextTick(() => {
  // 等 DOM 更新
})

export default {
  mounted() {
    this.$nextTick(() => {
      // 等 DOM 更新
    })
  }
}
```

官方 Vue 2 API 兼容表把它们分开了。全局 API `Vue.nextTick`：H5 可用，App 和小程序不可用。实例方法 `vm.$nextTick()`：H5、App、小程序都可用。Vue 3 兼容表里，`nextTick` 这一项（从 vue 引入后直接调用的那种）也是各端都可用，实例上的 `$nextTick` 同样各端可用。

所以问题不在「要不要等下一次 DOM 更新」，而在你调用的是不是那个全局 `Vue.nextTick(`。组件里写 `this.$nextTick`，或者 Vue 3 里 `import { nextTick } from 'vue'` 再调用 `nextTick()`，按官方表不需要为了 App 和小程序改掉。

如果全局写法只想留在 H5：

```js
// #ifdef H5
Vue.nextTick(() => {})
// #endif
```

非 H5 端改用 `this.$nextTick` 即可。

我在 uniapp-compat-check 0.8.0（提交 f5eedea）里用 VUE014 只抓 `Vue.nextTick(`。`this.$nextTick` 和 Vue 3 的 `import { nextTick } from 'vue'` 不报。注释和字符串里的 `Vue.nextTick(` 也不报。

同一次还加了小程序不支持的组件选项 `model` / `inheritAttrs`、实例属性 `$attrs` / `$listeners`，以及 `activated` / `deactivated`。v-model 指令各端可用，不按 model 选项报。依据仍是官方 Vue 2 / Vue 3 API 兼容表。

检查离线、零依赖。这次提交的 GitHub Actions 在 Node 18、20、22 都通过（run 47893520138）。版本号在 package.json 里是 0.8.0，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在已上线项目里用开发者工具把这两种 nextTick 全核对一遍。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
