---
title: 'uni-app 升 Vue 3 前，nvue 里的 recycle-list 要先找出来'
date: 2026-12-14
category: 前端
tags: [JavaScript, uni-app, Vue3, nvue]
description: 'uniapp-vue3-migrate-check 0.4.0（提交 106d433）的 MIG014：官方迁移文档写明 vue3 nvue 暂不支持 recycle-list 组件，且没有给出替代写法。说明判断范围、例外和本地样例运行结果。未在 HBuilderX 里编译验证。'
---

<div v-pre>

这几天写 uni-app 从 Vue 2 升 Vue 3 的检查项，前面几篇说的是入口、模板、生命周期、Vuex 和样式里的 `/deep/`。这次仓库 uniapp-vue3-migrate-check 更新到 v0.4.0（提交 106d433），新加的 MIG014 落在一个比较少被提到的地方：App 端 nvue 页面里的 `recycle-list` 组件。

## 一、官方怎么说

uni-app 官方《Vue2 迁移 Vue3》文档里有一小节，标题就是「vue3 nvue 暂不支持 recycle-list 组件」，正文也只有这一句：

```text
vue3 nvue 暂不支持 recycle-list 组件
```

文档没有在这里给出替代写法，也没有说明以后哪个版本会支持。所以和 `destroyed` 改名、`/deep/` 换成 `::v-deep` 这类有明确改法的项不同，这一条只能先找出来、记成迁移待办，再单独决定怎么处理。

## 二、recycle-list 是什么

按官方 recycle-list 组件文档，它是「app端nvue专用组件」，自 HBuilderX 2.2.6+ 起支持。文档的描述是：它是一个新的列表容器，具有回收和复用的能力，可以大幅优化内存占用和渲染性能，性能比 list 组件更高，但写法受限制。

官方示例大概是这样：

```html
<recycle-list for="(item, i) in longList" switch="type">
  <cell-slot case="A">
    <text>- A {{i}} -</text>
  </cell-slot>
  <cell-slot case="B">
    <text>- B {{i}} -</text>
  </cell-slot>
</recycle-list>
```

也就是说，用到它的项目一般是 App 端、数据量比较大的长列表。这类页面如果升级到 Vue 3，就正好落在上面那句「暂不支持」里。

## 三、MIG014 怎么判断

MIG014 只看模板里的开始标签，标签名必须完整匹配 `recycle-list`，大小写不敏感，所以 `<RecycleList>`、`<recycleList>` 和自闭合写法 `<RecycleList ... />` 也会报。

下面这些不算：

- HTML 注释里的 `<recycle-list>`
- `<!-- #ifdef VUE2 -->` 或 `<!-- #ifndef VUE3 -->` 包起来的部分，它们不会编进 Vue 3
- script 里字符串中的 `'<recycle-list>'`
- 名字不同的标签，比如 `<recycle-list-item>`、`<my-recycle-list>`
- class、属性值或文本里出现的 recycle-list 字样

和前面几条规则一样，某一行不想查，可以在该行或上一行写 `migrate-check-ignore`。

级别也按项目版本来定：项目判定为 Vue 3 时报错误；判定为 Vue 2 或判断不出来时，记为迁移待办警告。

## 四、本地跑一下

Vue 3 样例 `test/fixtures/bad-app` 这次多了一个 `pages/nvue/list.nvue`，第 2 行就是上面那段官方示例的开始标签。我在本地（Node v24.22.3）跑 `node bin/cli.js test/fixtures/bad-app`，这一行报出：

```text
✖ 错误 MIG014 nvue 的 recycle-list 组件
   pages/nvue/list.nvue:2
   模板里用了 <recycle-list>。官方迁移文档：vue3 nvue 暂不支持 recycle-list 组件（recycle-list 是 App 端 nvue 专用组件）。
```

整个样例合计 21 个错误、0 个警告，比上一版多出来的就是这一条。

Vue 2 样例 `vue2-app` 里同样有一个 `pages/nvue/list.nvue`，第 2 行是 `<recycle-list for="item in longList">`，跑出来是警告：

```text
⚠ 警告 MIG014 nvue 的 recycle-list 组件
   pages/nvue/list.nvue:2
```

`clean-app` 的 `pages/nvue/list.nvue` 用的是 `<list>` 加 `<cell v-for>`，另外故意放了注释里的 `<recycle-list>`、`<recycle-list-item />`、class 和属性里的 recycle-list，以及 script 字符串里的 `'<recycle-list>'`。这个样例跑出来是 0 错误、0 警告、0 提示。

本地 `npm test` 33 个测试全部通过，其中 5 个是这次为 MIG014 新加的；这个提交的 GitHub Actions（run 49147584117）结果是 success。0.4.0 只是 package.json 里的版本号，没有打 git tag，也没有发 Release。

## 五、迁移前怎么处理

工具的提示写的是：官方迁移文档只写明「vue3 nvue 暂不支持 recycle-list 组件」，没有给出替代写法；迁移前需要另行评估替代的列表方案，并在目标版本上实测。仓库附带的技能说明里也写了，不要擅自批量替换。

我自己的看法是，先把项目里所有 `recycle-list` 找出来，看看每个页面的数据量和对滚动的要求，再决定是继续留在 Vue 2，还是换成别的列表写法。换写法以后要在 App 端真机上看滚动和内存表现，因为 recycle-list 本来就是为性能选的。

## 六、说明

工具只做静态文本检查，不改代码。检查通过不等于升级后一定能编译或运行成功。我没有在 HBuilderX 里把带 recycle-list 的 nvue 页面编译到 Vue 3 去看实际表现，上面的依据是官方迁移文档、recycle-list 组件文档、仓库代码和本地运行结果。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
