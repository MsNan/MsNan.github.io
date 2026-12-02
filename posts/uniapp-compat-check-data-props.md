---
title: "检查 data 写成对象时，props.data 和箭头函数都不该报"
date: 2026-12-02
category: 前端
tags: [JavaScript, uni-app, Vue]
description: "uniapp-compat-check 0.4.0 的 VUE001 只抓组件选项里的对象字面量 data；props.data、箭头函数和普通配置对象不报。依据官方注意页和 CI。"
---

<div v-pre>

给 uni-app 项目加静态检查时，最怕的不是漏掉官方错误示例，而是把本来合法的写法也喊停。

官方「注意」页要求：data 必须是返回初始对象的函数，写成 `data: { title: 'Hello' }` 时，页面关闭后数据不会销毁，再次打开会显示上次数据。这条本身很清楚。难的是，源码里很多地方都会出现名叫 data 的字段，不能一见 `data:` 后面跟着花括号就报错。

比如组件要接收一个叫 data 的 prop：

```js
export default {
  props: {
    data: { type: Object, default: () => ({}) }
  },
  data() {
    return { title: 'ok' }
  }
}
```

这里的 `props.data` 只是属性名，跟选项 `data` 不是一回事。`inject` 里的同名字段，以及 methods 里叫 `data()` 的方法，也一样。

函数形式都算对。方法简写 `data()`、`data: function () {}`、箭头函数 `data: () => ({ title: 'Hello' })`，以及 TypeScript 的 `data(): { title: string } { return ... }`，都不应该报。`data: loadData` 这种把函数先定义再挂上去的写法，也不是对象字面量。

还要小心普通 JS 配置文件。如果某个 `.js` 只是 `export default { data: { api: '/v1' } }`，没有 methods、生命周期，也不是 `defineComponent` / `Vue.extend` / `Vue.component`，它更像配置对象，不该按组件选项处理。反过来，写在 `.vue` 文件里的同样写法，或 `defineComponent({ data: { title: 1 } })`，则按官方错误示例来抓。

注释和字符串里的示例代码不应报。我在 uniapp-compat-check 0.4.0（提交 f8f1ac0）的 VUE001 里按这些边界写了测试，文件是 `test/vue.test.js`。GitHub Actions 的 Node 18、20、22 全部通过（run 46717778958）。规则从 10 条加到 11 条，测试从 37 条加到 46 条。package.json 版本是 0.4.0，未打 tag、未发 Release。我没有在真实项目里复现「再次打开显示上次数据」，依据是官方文档和仓库测试。

仓库：https://github.com/MsNan/uniapp-compat-check


</div>
