---
title: 'uni-app 升 Vue 3 后，nvue 用了 mapState，createApp 为什么还要 return Vuex'
date: 2026-12-15
category: 前端
tags: [JavaScript, uni-app, Vue]
description: 'uniapp-vue3-migrate-check 0.5.0（提交 4ea3852）的 MIG015：官方迁移文档要求 Vue 3 中 nvue 使用 Vuex 的 map 辅助方法时，main.js 的 createApp 返回值里要 return Vuex。说明判断范围、例外和本地样例运行结果。未在 HBuilderX 里编译验证。'
---

<div v-pre>

前几天写 uni-app 从 Vue 2 升 Vue 3 的检查项时，Vuex 那一篇讲的是 store 的创建方式：`new Vuex.Store` 要换成 `createStore`。这次仓库 uniapp-vue3-migrate-check 更新到 v0.5.0（提交 4ea3852），新加的 MIG015 还是和 Vuex 有关，但位置换了：它看的是 App 端 nvue 页面里的 map 辅助方法，以及 `main.js` 里 `createApp` 的返回值。

## 一、官方怎么说

uni-app 官方《Vue2 迁移 Vue3》文档里有一节「在 nvue 使用 Vuex」，原文是：

> 在 Vue3 中，如果 nvue 使用了 Vuex 的相关 API，需要在 main.js 的 createApp 的返回值中 return 一下 Vuex

官方示例：

```js
import Vuex from "vuex";
export function createApp() {
  const app = createSSRApp(App);
  app.use(store);
  return {
    app,
    Vuex, // 如果 nvue 使用 vuex 的各种map工具方法时，必须 return Vuex
  };
}
```

注释写得很具体：如果 nvue 使用 vuex 的各种 map 工具方法时，必须 return Vuex。也就是说，Vue 3 的 uni-app 项目里，store 用 `createStore` 创建、在 `createApp` 里 `app.use(store)` 装上，这些做完以后，如果有 nvue 页面用了 `mapState`、`mapGetters`、`mapMutations`、`mapActions`，返回值里还要多带一个 `Vuex`。

这一条容易漏，是因为普通 `.vue` 页面不受影响。项目里大部分页面都是 `.vue`，升级后看起来一切正常，只有用了 map 方法的 nvue 页面会出问题。

## 二、MIG015 怎么判断

MIG015 分两步：

1. 在 `.nvue` 文件的 script 里找从 `vuex` 导入的 `mapState` / `mapGetters` / `mapMutations` / `mapActions` 的调用。别名导入（比如 `import { mapState as ms }`）、`Vuex.mapState` 这类默认导入或命名空间导入后的写法，以及 `require('vuex')` 的写法都能识别。
2. 如果找到了，再看 `main.js`（或 `src/main.js`）里 `createApp` 返回的对象里有没有 `Vuex`。没有就报，报在 `main.js` 上，提示里会写明是哪个 nvue 文件、第几行用了 map 方法。

下面这些情况不报：

- 项目里没有 nvue 页面用 map 方法
- 名字相同但不是从 `vuex` 导入的函数
- `.vue` 文件里的 map 方法（官方这一节说的是 nvue）
- 字符串和注释里出现的写法
- `<!-- #ifdef VUE2 -->` 或 `#ifndef VUE3` 包起来的部分
- `createApp` 的返回值不是对象字面量，或者对象里有 `...` 展开，这种情况没法静态判断

`main.js` 里任意位置写 `migrate-check-ignore` 可以忽略这一条；`--disable MIG015` 也可以关掉。

级别和前面几条一样：项目判定为 Vue 3 时报错误；判定为 Vue 2 或判断不出来时，记为迁移待办警告。

## 三、本地跑一下

我先自己建了一个很小的 Vue 3 样例：`manifest.json` 里 `vueVersion` 是 3，`main.js` 是标准的 `createApp`，只返回 `{ app }`，另外有一个 `pages/nvue/list.nvue`，里面 `import { mapState } from 'vuex'`，在 `computed` 里 `...mapState(['count'])`。本地（Node v24.22.3）运行 `node bin/cli.js`，结果是：

```text
✖ 错误 MIG015 nvue 使用 Vuex map 辅助方法，但 createApp 返回值里没有 Vuex
   main.js:5
   nvue 里用了 Vuex 的 map 辅助方法（pages/nvue/list.nvue:8）。官方迁移文档：在 Vue3 中，如果 nvue 使用了 Vuex 的相关 API，需要在 main.js 的 createApp 的返回值中 return 一下 Vuex。这里 createApp 的返回值里没有 Vuex。在 main.js 里 import Vuex from "vuex"，并让 createApp 返回 { app, Vuex }（官方示例：如果 nvue 使用 vuex 的各种map工具方法时，必须 return Vuex）。

合计：1 错误，0 警告，0 提示
```

然后按提示改 `main.js`：加上 `import Vuex from "vuex"`，把返回值改成 `{ app, Vuex }`，再跑一次：

```text
没有发现官方迁移文档列出的 Vue 2 专有写法。（只做静态文本检查，不等于升级后一定能编译通过）

合计：0 错误，0 警告，0 提示
```

仓库自带的样例里也能看到另外两种情况。`bad-app` 的 `pages/nvue/list.nvue` 第 15 行用了 `mapState`，但 `main.js` 还是 Vue 2 的 `new Vue` 入口，所以提示是「这里没有 createApp（可能还是 Vue 2 入口）；迁移到 Vue 3 的 createApp 时，返回值里要加上 Vuex」，报在 `main.js:1`。这个样例合计 22 个错误，比上一版多出来的就是这一条。

`vue2-app` 的 nvue 用的是 `import Vuex from 'vuex'` 加 `...Vuex.mapGetters(['done'])`，项目是 Vue 2，所以记为警告：

```text
⚠ 警告 MIG015 nvue 使用 Vuex map 辅助方法，但 createApp 返回值里没有 Vuex
   main.js:1
```

`clean-app` 的 nvue 也用了 `mapState`，但它的 `createApp` 返回 `{ app, Vuex }`，跑出来是 0 错误、0 警告、0 提示。

本地 `npm test` 40 个测试全部通过，其中 7 个是这次为 MIG015 新加的；这个提交的 GitHub Actions（run 49362350705）结果是 success。0.5.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

## 四、迁移时怎么改

按官方示例，改动只有两处，都在 `main.js`：

```js
import Vuex from 'vuex'
// ...
return {
  app,
  Vuex,
}
```

如果项目还在 Vue 2，入口还是 `new Vue`，那就在改成 `createApp` 的时候顺手把 `Vuex` 加上，不用等以后再回来补。

## 五、说明

工具只做静态文本检查，不改代码。检查通过不等于升级后一定能编译或运行成功。我没有在 HBuilderX 里把 nvue 页面编译到 Vue 3，去看缺少 `return Vuex` 时的实际报错，上面的依据是官方迁移文档、仓库代码和本地运行结果。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
