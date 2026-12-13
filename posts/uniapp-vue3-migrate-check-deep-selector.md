---
title: 'uni-app 升 Vue 3 后，样式里的 /deep/ 为什么会报 SassError: expected selector'
date: 2026-12-13
category: 前端
tags: [JavaScript, uni-app, Vue3, Sass]
description: 'uniapp-vue3-migrate-check 0.3.0（提交 de6b887）的 MIG013：官方迁移文档「sass预处理器」一节写明 Vue 3 默认使用 dart-sass，/deep/ 会报 SassError: expected selector，改为 ::v-deep。说明检查范围、注释/字符串/url 里的例外和本地样例运行结果。未在 HBuilderX 里编译验证。'
---

<div v-pre>

前两天写了 uni-app 从 Vue 2 升 Vue 3 时模板、入口、Vuex 和生命周期的改动，这些都在 script 和 template 里。样式里其实也有一处要改：深度选择器 `/deep/`。仓库 uniapp-vue3-migrate-check 这次更新到 v0.3.0（提交 de6b887），新增的 MIG013 就是查它。

## 一、为什么 /deep/ 会报错

老项目里想在父组件里改子组件内部的样式，常见写法是：

```scss
.page /deep/ .child {
  color: red;
}
```

uni-app 官方《Vue2 迁移 Vue3》文档里有一节「sass预处理器」，开头说明：因为 node-sass 已经停止维护，所以 vue3 默认使用 dart-sass。下面「node-sass升级dart-sass常见问题及改进方法」列了三条，第一条就是：

```text
SassError: expected selector. /deep/
解决方案：/deep/ 替换成::v-deep
```

也就是说，问题出在 Sass 预处理器换了，dart-sass 不再接受 `/deep/` 这种写法，编译样式时就会报错。所以它和过滤器、旧插槽那类「编译不一定报错、只是不生效」的问题不一样，属于会直接卡住编译的一类。

按官方给的改法，上面那段写成：

```scss
.page ::v-deep .child {
  color: red;
}
```

MIG013 的提示里还给了另一种写法 `:deep(...)`，把要穿透的选择器放进括号里：

```scss
.page :deep(.child) {
  color: red;
}
```

## 二、Vue 2 项目也可能碰到

同一节文档还有一句：从 HBuilderX 4.56+，vue2 项目也将默认使用 dart-sass 预编译器。所以 `/deep/` 不只和 Vue 3 有关，Vue 2 项目如果用了较新的 HBuilderX，也可能遇到同样的报错。

MIG013 的级别仍然按项目版本来定：项目判定为 Vue 3 时报错误；判定为 Vue 2 或判断不出来时报迁移待办警告。仓库的 Vue 2 样例 `vue2-app` 里 `styles/common.scss` 第 1 行写了 `.card /deep/ .title {`，本地跑出来是警告。

## 三、MIG013 查哪些文件

- `.vue` 和 `.nvue` 里的 `<style>` 区块，不管 `lang` 写的是什么
- 独立的样式文件：`.scss`、`.sass`、`.css`、`.less`、`.styl`、`.stylus`

独立样式文件只跑 MIG013，不跑 JS 规则。仓库测试里有一个例子：在 `.css` 文件里故意写了一行 `const x = require('y')`，这行不会按 CommonJS（MIG004）报，只有下面那行 `/deep/` 会报。

另外，匹配的是字面的 `/deep/`，前后都要有斜杠。`::v-deep`、`:deep(`、`>>>` 都不报。

## 四、哪些 /deep/ 不算

为了少误报，MIG013 先把样式注释去掉，再去匹配，所以注释里的 `/deep/` 不会报。去掉注释时会区分语言：scss、sass、less、stylus 里 `//` 到行尾算注释，普通 css 里 `//` 不是注释。处理 `//` 时，`url(...)` 里的 `//`、字符串里的 `//`，以及紧跟在 `:` 后面的 `//`（比如 `http://`）不会被当成注释开头，免得把后面的内容误删。

字符串和 `url(...)` 里的 `/deep/` 也不算。比如：

```scss
.icon { background: url(//cdn.example.com/deep/icon.png); }
```

这里的 `/deep/` 是图片路径的一部分，不是深度选择器。

和前面几条规则一样，写在 `#ifdef VUE2` 或 `#ifndef VUE3` 里的旧写法不会编进 Vue 3，会跳过；某一行不想查，可以在该行或上一行写 `migrate-check-ignore`。

## 五、本地跑一下

Vue 3 样例 `test/fixtures/bad-app` 这次多了两处 `/deep/`：`pages/index/index.vue` 第 34 行在 `<style lang="scss" scoped>` 里，`styles/common.scss` 第 2 行。我在本地（Node v24.22.3）跑 `node bin/cli.js test/fixtures/bad-app`，这两行分别报出：

```text
✖ 错误 MIG013 Sass 深度选择器 /deep/
   pages/index/index.vue:34
✖ 错误 MIG013 Sass 深度选择器 /deep/
   styles/common.scss:2
```

同一个页面第 37 行注释里的 `/deep/`、第 39 行 `#ifdef VUE2` 里的 `/deep/`、第 41 行的 `::v-deep` 都没有出现在报告里。`styles/common.scss` 第 6 行是 `//` 注释，第 10 行行尾写了 `migrate-check-ignore`，也都没有报。整个样例一共 20 个错误、0 个警告。

`clean-app` 的样式里有 `::v-deep`、`:deep(.title)`、`>>>`，以及注释和 `url(...)` 里的 `/deep/`，跑出来是 0 错误 0 警告。本地 `npm test` 28 个测试全部通过，其中 9 个是这次为 MIG013 新加的；这个提交的 GitHub Actions 在 Node 18、20、22 都通过（run 49010801864）。

## 六、说明

官方这一节还列了另外两个 dart-sass 的问题：除号写法的弃用警告「WARNING: Using / for division is deprecated」，以及 `calc` 在特定情况下需要带单位（`SassError: xxx and xxx are incompatible`）。README 写明这两项先不检查，也不检查依赖里是否装了 node-sass。

工具只做静态文本检查，不改代码。README 也写了，检查通过不等于升级后一定能编译或运行成功。我没有拿真实项目在 HBuilderX 里编译验证 `/deep/` 的报错，上面的依据是官方迁移文档、仓库代码和本地运行结果。0.3.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
