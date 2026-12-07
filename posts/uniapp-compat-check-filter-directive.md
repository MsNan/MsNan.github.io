---
title: '小程序里为什么不能用 Vue.filter 和 Vue.directive'
date: 2026-12-07
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.7.0 的 VUE007：官方兼容表里 Vue.filter / Vue.directive / directives 在小程序不可用，H5 和 App 可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

在 uni-app 的 Vue 2 项目里注册全局过滤器或指令，很常见会写成：

```js
Vue.filter('cap', (v) => v.toUpperCase())
Vue.directive('focus', { inserted(el) { el.focus() } })
```

组件里再配一个 `directives: { focus: {} }`。H5 和 App 往往没问题，一编到微信小程序，这些就会失效。官方 Vue 2 API 兼容表写得很清楚：`Vue.filter`、`Vue.directive` 以及组件选项 `directives` 在 H5 和 App 可用，小程序不可用。这不是偶发 bug，是兼容表里就划掉的能力。

容易搞混的是：组件选项 `filters` 和模板里的 `{{ title | cap }}`，官方表里各端都可用，并不在这条限制里。小程序里不能用的是全局注册 `Vue.filter(` / `Vue.directive(`，以及组件上的 `directives` 选项，不是管道过滤器和组件 `filters`。

如果这段只想留给 H5 和 App，要用条件编译把小程序排除出去：

```js
// #ifndef MP
Vue.filter('cap', (v) => String(v).toUpperCase())
// #endif
```

我把这条收进了 uniapp-compat-check 0.7.0（提交 ccfbbe7）。新规则 VUE007 会检查脚本里的 `Vue.filter(` / `Vue.directive(`，以及组件选项 `directives`。组件选项 `filters`、模板过滤器 `{{ x | filter }}` 不会报。注释和字符串里的字样不会报。非 Vue 配置对象上碰巧叫 `directives` 的键也不会报。

同一次更新还加了 VUE008、VUE009、VUE010，分别对应仅 H5 可用的 `functional`、字符串 `template` / `render` / `Vue.compile`，以及 Vue 3 的 `defineAsyncComponent`。`defineComponent` 虽然官方 Vue 3 表也标了仅 H5，但官方模板普遍在用，这条检查故意没报。依据是官方这两张兼容表，不是我自己发明的限制。

这个检查离线、零依赖，不联网。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 47685750691）。package.json 版本是 0.7.0，没有打 git tag，也没有发 GitHub Release，也没有发 npm。我没有在本地再跑 npm test，也没有在微信开发者工具里对真实项目把这些写法全核对一遍，判断依据是官方兼容表和仓库里的测试夹具。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
