---
title: '用 delimiters 把 {{ }} 换成 [[ ]]，为什么只在 H5 有效'
date: 2026-12-17
category: 前端
tags: [JavaScript, uni-app, Vue]
description: 'uniapp-compat-check 的 VUE016：官方 Vue 2 / Vue 3 API 兼容表里组件选项 delimiters 仅 H5 可用，App 和小程序都不可用。用自建小样例对比条件编译、platforms/h5、方法名和普通配置对象的结果，并列出 mixin、createApp 选项等查不到的写法。未在真机或开发者工具验证。'
---

<div v-pre>

12 月 9 日写实例属性 el（组件挂载后用来拿根节点的那个）的文章时，我在结尾顺带提了一句：组件选项 `delimiters` 也是仅 H5 可用。那次只是一句话带过，没有展开：没说它具体改的是什么，也没说检查工具能认出哪些写法、漏掉哪些写法。今天就把它单独拿出来看看。uniapp-compat-check 里查它的规则是 VUE016，是 0.9.0（提交 039fb7f）加进来的。

**delimiters 是干什么的**

Vue 模板里插入文本默认用双大括号 `{{ }}`。`delimiters` 可以把它换成别的符号，常见的例子是换成 `[[ ]]`：

```js
export default {
  delimiters: ['[[', ']]'],
  data() {
    return {
      title: '商品'
    }
  }
}
```

```html
<text>[[ title ]]</text>
```

网页项目里这么做，多半是为了避开和服务端模板引擎的冲突，比如后端模板也用 `{{ }}` 输出变量。在 uni-app 里自己新写的页面一般用不到这个选项，但如果是从这类网页项目里搬过来的组件，就可能连同 `[[ ]]` 一起带过来。

**官方兼容表**

我今天重新看了两张官方兼容表。Vue 2 的表里，`delimiters` 的描述是「改变纯文本插入分隔符」，H5 是勾，App 端和小程序是叉。Vue 3 的表把它放在「选项/杂项」一节，描述是「设置用于模板内文本插入的分隔符」，支持情况一样：H5 勾，App 端和小程序叉。

同一个选项在 Vue 2 和 Vue 3 两张表里的支持情况没有差别，所以不管项目是哪个版本，判断方式都一样。它不是只有小程序不支持，App 端同样不支持。要限定只在 H5 生效，条件编译得写 `#ifdef H5`，写成 `#ifdef APP-PLUS` 或者 `#ifndef MP` 都不对。

**自己搭了一个小项目**

仓库自带的样例里，`delimiters` 只出现在 `bad-app/pages/api-bad.vue` 第 10 行和 `mixed-app/pages/api-app.vue` 第 12 行，后者在 `#ifdef APP-PLUS` 里。为了把几种写法放在一起对比，我在仓库外面另建了一个很小的 Vue 3 项目。`pages/index.vue` 是这样的：

```html
<template>
  <view class="page">
    <text>[[ title ]]</text>
    <price-tag :value="price"></price-tag>
  </view>
</template>

<script>
export default {
  delimiters: ['[[', ']]'],
  data() {
    return { title: '商品', price: 9.9 };
  },
};
</script>
```

`components/price-tag.vue` 里也写了 `delimiters: ['[[', ']]']`，模板是 `<text class="price">[[ value ]] 元</text>`。`main.js` 里我试着把这个选项放进了全局 mixin：

```js
import { createSSRApp } from 'vue';
import App from './App.vue';

export function createApp() {
  const app = createSSRApp(App);
  app.mixin({
    delimiters: ['[[', ']]'],
  });
  return { app };
}
```

`pages/quoted.vue` 里用了带引号的键名 `'delimiters'`，同时 methods 里有一个叫 `delimiters()` 的方法。`pages/ifdef.vue` 把同一个选项分别放进了三种条件编译：

```js
export default {
  data() {
    return {};
  },
  // #ifdef H5
  delimiters: ['[[', ']]'],
  // #endif
  // #ifdef APP-PLUS
  delimiters: ['{%', '%}'],
  // #endif
  // #ifndef H5
  delimiters: ['<%', '%>'],
  // #endif
};
```

另外，`platforms/h5/extra.js` 里放了一个带 `delimiters` 的 `export default` 对象；`utils.js` 里放了一个自己定义的 `delimiters()` 函数和一个普通配置对象 `const config = { delimiters: ['[[', ']]'] }`。

本地（Node v24.22.3）在这个项目目录里运行 `node bin/cli.js .`，结果是：

```text
uniapp-compat-check：扫描 8 个文件（manifest: manifest.json），5 个错误，0 个警告，0 个提示

[VUE016] 仅 H5 支持 delimiters 选项
  - 错误 components/price-tag.vue:8  使用了组件选项 delimiters。官方 Vue API 兼容表：delimiters 仅 H5 可用，App 和小程序都不可用。请用 // #ifdef H5 包起来，或去掉该选项。
  - 错误 pages/ifdef.vue:10  使用了组件选项 delimiters。官方 Vue API 兼容表：delimiters 仅 H5 可用，App 和小程序都不可用。请用 // #ifdef H5 包起来，或去掉该选项。
  - 错误 pages/ifdef.vue:13  使用了组件选项 delimiters。官方 Vue API 兼容表：delimiters 仅 H5 可用，App 和小程序都不可用。请用 // #ifdef H5 包起来，或去掉该选项。
  - 错误 pages/index.vue:10  使用了组件选项 delimiters。官方 Vue API 兼容表：delimiters 仅 H5 可用，App 和小程序都不可用。请用 // #ifdef H5 包起来，或去掉该选项。
  - 错误 pages/quoted.vue:3  使用了组件选项 delimiters。官方 Vue API 兼容表：delimiters 仅 H5 可用，App 和小程序都不可用。请用 // #ifdef H5 包起来，或去掉该选项。
```

**逐条看**

页面和组件里的 `delimiters` 都报了，带引号的 `'delimiters'` 也报了。`pages/quoted.vue` 里 methods 的 `delimiters()` 没有报，`utils.js` 里自己定义的 `delimiters()` 和普通配置对象也没有报。

`pages/ifdef.vue` 里，`#ifdef H5` 中的那一处没报；`#ifdef APP-PLUS` 中的报了，因为 App 端也不支持；`#ifndef H5` 中的也报了，它会编进所有非 H5 端。`platforms/h5/extra.js` 没报，这个目录下的文件只参与 H5 编译。

同一张兼容表里，实例属性 el 也是 H5 勾、App 端和小程序叉，和 `delimiters` 一样。12 月 9 日那篇说的 el 是实例属性，要拿的是组件的根 DOM 元素；`delimiters` 是组件选项，改的是模板文本插入的符号。两者不支持的平台范围相同，出问题的位置完全不同。

**哪些写法查不到**

我对着 `lib/vue-api.js` 和 `lib/vue.js` 看了一下 VUE016 的判断范围，又单独写了几段代码直接调用检查函数确认。VUE016 找的是组件选项对象第一层的 `delimiters`，这些选项对象来自 `.vue` 文件 script 里的 `export default`、`defineComponent(...)`、`Vue.extend(...)` 和 `Vue.component(...)`。由此有几处会漏：

- `main.js` 里 `app.mixin({ delimiters: [...] })`，也就是我样例里的写法，没有报
- `createApp({ delimiters: [...] })`、`createSSRApp({ delimiters: [...] })` 这种直接传给创建应用函数的选项，没有报
- 写在 `mixins: [{ delimiters: [...] }]` 或 `components` 里局部注册组件中的 `delimiters`，因为不在第一层，没有报
- 选项对象先存进变量、再 `export default opts` 的写法，没有报
- 在 `.js` 文件里，如果 `export default { delimiters: [...] }` 旁边没有其他 Vue 选项，也不会报；`.vue` 文件里没有这个限制

所以跑出来没有 VUE016，不等于项目里一定没有改过分隔符，全局 mixin 和创建应用时传入的选项最好自己再搜一下 `delimiters`。

还有一处我觉得值得说：选项和模板是配套的。如果组件里写了 `delimiters: ['[[', ']]']`，模板里用的就是 `[[ title ]]`。只删掉选项、模板不动，或者只改模板、选项还留着，两边就对不上了。所以改的时候最好把这个组件的模板一起看一遍，确认里面用的是哪一种分隔符。

**怎么改**

uni-app 里最直接的办法是把模板里的 `[[ ]]` 改回 `{{ }}`，再删掉 `delimiters` 选项。如果确实只想在 H5 用自定义分隔符，就把选项和对应的模板写法一起放进只在 H5 生效的条件编译里，或者放到 `platforms/h5` 目录下。

本地 `npm test` 共 85 个测试，全部通过。仓库当前是 v0.12.0，最新提交 49ba5a6，这次加的是 VUE023，VUE016 本身没有改动。

**说明**

工具只做静态检查，不改代码。我没有把带 `delimiters` 和 `[[ ]]` 的页面实际编到 App 或微信开发者工具里，看分隔符没生效时页面具体显示成什么样，上面的依据是官方 Vue 2 / Vue 3 API 兼容表、仓库代码和本地样例的运行结果。

仓库：https://github.com/MsNan/uniapp-compat-check


</div>
