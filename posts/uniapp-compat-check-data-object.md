---
title: "页面关上再打开，数据还是上次的：uni-app 里 data 为什么不能写成对象"
date: 2026-12-02
category: 前端
tags: [JavaScript, uni-app, Vue]
description: "uniapp-compat-check 0.4.0 新增 VUE001：data 必须是返回对象的函数，写成对象字面量时页面关闭后数据不会销毁。依据官方注意页和 CI，未在真实项目复现该现象。"
---

<div v-pre>

前两天写过组合式里把 `onLoad` 从 `vue` 引入、页面生命周期不执行的事。还有一个更像「缓存没清掉」的坑，其实官方「注意」页早就写了，而且给了正误对照。

选项式组件里，有人会把 `data` 写成对象字面量：

```js
export default {
  data: {
    title: 'Hello'
  }
}
```

这在语法上能过。官方的原文是：data 属性必须声明为返回一个初始数据对象的函数；否则页面关闭时，数据不会自动销毁，再次打开该页面时，会显示上次数据。

正确写法按官方示例，用函数返回对象：

```js
export default {
  data() {
    return {
      title: 'Hello'
    }
  }
}
```

我把这条做成了 uniapp-compat-check 0.4.0（提交 f8f1ac0）的 VUE001。它只抓组件选项里的 `data: { ... }`，也就是官方错误示例那种写法。`data()`、`data: function () {}`、`data: () => ({})`，以及 TypeScript 带返回类型的 `data(): { title: string } { return ... }`，都不会报。

还有几个容易看走眼的地方，规则里特意放过了。`props: { data: { type: Object } }`、`inject` 里名为 data 的字段、methods 里刚好叫 `data` 的方法，都不是组件的 data 选项。`data: loadData` 这种指向函数标识符的写法也不报。如果是在普通 `.js` 里单独写一个 `export default { data: { api: '/v1' } }`，没有 methods、生命周期等其它 Vue 选项，也不是 `defineComponent` / `Vue.extend`，工具不会当组件选项来报，以免误伤配置对象；同样的对象写在 `.vue` / `.nvue` / `.uvue` 里，或跟 methods 写在一起，仍会报。

测试加在 `test/vue.test.js` 里。GitHub Actions 对这次提交的 Node 18、20、22 都通过（run 46717778958）。测试从 37 条加到 46 条，规则从 10 条加到 11 条。package.json 版本是 0.4.0，没有打 git tag，也没有发 GitHub Release。我没有在真实上线项目里亲手复现「再次打开还显示上次数据」，判断依据是官方「注意」页原文，再加上仓库测试和 CI。

仓库：https://github.com/MsNan/uniapp-compat-check


</div>
