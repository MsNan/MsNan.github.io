---
title: 'uni-app 里用 Vue.extend 造出来的组件，小程序端为什么不能当组件用'
date: 2026-12-09
category: 前端
tags: [JavaScript, uni-app, 小程序]
description: 'uniapp-compat-check 0.9.0 的 VUE015：官方 Vue 2 兼容表里 Vue.extend 在 H5 和 App 可用，小程序不可用；组件选项 extends 各端可用。依据官方文档和 CI，未做真机全量核对。'
---

<div v-pre>

从网页 Vue 2 项目搬代码到 uni-app 时，偶尔会碰到用 `Vue.extend` 动态生成一个组件构造器的写法。比如想弹一个提示框，先把组件定义扩展出来，再用 `new` 挂到页面上：

```js
const ToastCtor = Vue.extend({
  data() {
    return { text: '' }
  }
})

const toast = new ToastCtor()
toast.$mount()
document.body.appendChild(toast.$el)
```

这套写法依赖两样东西：一是 `Vue.extend`，二是能直接操作 DOM 的 `$mount` 和 `document.body`。在 uni-app 里，官方 Vue 2 API 兼容表对 `Vue.extend` 这一行写的是 H5 和 App 可用，小程序不可用，说明列还专门补了一句「不可作为组件使用」。也就是说，就算小程序端没有直接报出语法错误，这样生成的构造器也不能像网页那样当作组件去挂载使用。

容易混的是组件选项 `extends`。两者只差一个字母顺序：

```js
import Base from './Base.vue'

export default {
  extends: Base,
  data() {
    return {}
  }
}
```

`extends` 是在组件选项里声明「继承另一个组件的选项」，官方表里各端都可用，不在这条限制里。所以看到 `extend` 字样先分清是全局 API `Vue.extend(`，还是选项 `extends:`，前者才是小程序端不支持的那个。

如果确实只在 H5 或 App 上需要动态构造组件，可以用条件编译把它圈起来：

```js
// #ifndef MP
const ToastCtor = Vue.extend({})
// #endif
```

小程序端要做弹窗、提示这类效果，更稳的办法是写成普通的 `.vue` 组件，通过 props 和事件控制显示隐藏，或者直接用 uni-app 自带的 `uni.showToast`、`uni.showModal`，不走 `Vue.extend` 加手动挂载这条路。

我把这条收进了 uniapp-compat-check 0.9.0（提交 039fb7f），编号 VUE015。它只报 `Vue.extend(`，组件选项 `extends` 不报，写在注释或字符串里的 `Vue.extend(` 也不报。同一次更新还加了 VUE016 和 VUE017：仅 H5 可用的组件选项 `delimiters`，以及仅 H5 可用的实例属性 `$el`。上面示例里的 `toast.$el` 就属于 VUE017 会报的写法。依据都是官方 Vue 2 / Vue 3 API 兼容表，不是我自己定的限制。

这个检查离线、零依赖。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 48132148122）。package.json 里版本是 0.9.0，没有打 git tag，也没有发 GitHub Release 或 npm。我没有在微信开发者工具里对真实项目把这些写法逐个编译核对一遍，判断依据是官方兼容表和仓库里的测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
