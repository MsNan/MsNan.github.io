---
title: 'uni-app 升级 Vue 3 后，旧插槽 slot="xxx"、.native 和过滤器为什么会失效'
date: 2026-12-11
category: 前端
tags: [JavaScript, uni-app, Vue3]
description: 'uniapp-vue3-migrate-check 0.1.0（提交 3edebdb）的 MIG006 / MIG007 / MIG005 / MIG010：官方 Vue2 迁移 Vue3 文档里要求改的旧插槽 slot="xxx"、.native 修饰符、过滤器和同一元素 v-if+v-for，附本地样例运行结果。未在真实项目里逐条升级验证。'
---

<div v-pre>

前几天一直在写 uni-app 的跨端差异，今天换个方向：Vue 2 升 Vue 3。我新建了一个仓库 uniapp-vue3-migrate-check（提交 3edebdb，v0.1.0），把 uni-app 官方 Vue2 迁移 Vue3 文档里列出的、源码里能直接看出来的 Vue 2 写法整理成 11 条规则。这篇先说模板里最容易漏掉的几处。

## 插槽：slot="xxx" 写成 v-slot:xxx

Vue 2 项目里给具名插槽塞内容，常见写法是把 `slot` 属性直接写在内容元素上：

```html
<uni-nav-bar>
  <view slot="left" class="city">
    <!-- ... -->
  </view>
</uni-nav-bar>
```

官方迁移文档「插槽的适配」一节原文是：Vue3 将不支持 `slot="xxx"` 的用法，请使用 `v-slot:xxx` 用法。改法就是在外面套一层 `<template>`：

```html
<uni-nav-bar>
  <template v-slot:left>
    <view class="city">
      <!-- ... -->
    </view>
  </template>
</uni-nav-bar>
```

`v-slot:left` 也可以简写成 `#left`。

这里要分清两种 `slot`。子组件里定义插槽出口的 `<slot name="footer"></slot>`，是组件自己声明「这里留一个叫 footer 的位置」，不是旧写法，不用改。要改的是使用方写在内容元素上的 `slot="xxx"`。仓库里 MIG006 就是按这个区分的：`<slot>` 自身不报，`v-slot` 和 `#` 不报，只有其他元素上的 `slot=`（包括 `:slot=`）才报。

## 事件：.native 被移除了

Vue 2 里想监听子组件根元素上的原生点击，会写 `@click.native`：

```html
<card @click.native="onTap"></card>
```

官方「事件的适配」一节提到，Vue 3 去除了 `.native` 修饰符。后面「小程序平台 / 监听原生的点击事件」一节又补了一句：Vue 3 移除了 `.native`，编译器无法预知 `click` 是要触发原生事件，还是组件的自定义事件，所以没有转换成小程序的 tap 事件。也就是说，在 Vue 3 的小程序端，这件事不只是修饰符没了，还关系到点击到底能不能触发。

改法：先去掉 `.native`；子组件用 `emits` 声明自己会发出的事件；小程序端监听原生点击可以先用 `@tap`。这条对应 MIG007，`@click.native` 和 `v-on:click.native` 都会报，普通的 `@click` 不报。

## 过滤器：{{ price | currency }} 改成方法调用

```html
<text>{{ price | currency }}</text>
```

官方写的是：从 Vue 3.0 开始，过滤器已删除，不再支持，建议用方法调用或计算属性替换。也就是改成：

```html
<text>{{ currency(price) }}</text>
```

同时把 `currency` 放进 methods，组件里的 `filters: { ... }` 选项删掉。MIG005 两处都查：模板插值里的过滤器和 `filters` 选项。

过滤器这条最容易误报的是逻辑或。`{{ a || b }}` 里也有竖线，但它不是过滤器。仓库测试里专门有一条「模板过滤器：|| 和字符串里的 | 不算」，确认 `{{ a || b }}` 和字符串里的 `|` 不会被当成过滤器。

## 同一元素上的 v-if 和 v-for

```html
<view v-for="item in list" v-if="item.show" :key="item.id">{{ item.name }}</view>
```

官方「避免在同一元素上同时使用 v-if 与 v-for」一节说：Vue3 中，v-if 总是优先于 v-for 生效，这种写法在 Vue3 中会与预期不符合。改法是把 `v-if` 挪到里层，外面包一个 `<template v-for>`：

```html
<template v-for="item in list" :key="item.id">
  <view v-if="item.show">{{ item.name }}</view>
</template>
```

或者先用计算属性把列表过滤好再循环。这条是 MIG010。

## 顺带一提：#ifdef VUE2 里的旧写法不用改

有的项目为了同时兼容两个版本，会把旧写法放进条件编译：

```html
<!-- #ifdef VUE2 -->
<text>{{ legacy | oldFilter }}</text>
<!-- #endif -->
```

这段不会编进 Vue 3，所以不算迁移待办。工具会识别 `#ifdef VUE2` 和 `#ifndef VUE3` 两种区块并跳过里面的内容，注释掉的代码也不算。

## 跑一下样例

仓库自带一个 Vue 3 样例项目 `test/fixtures/bad-app`，里面故意留了这些写法。我在本地（Node v24.22.1）跑 `node bin/cli.js test/fixtures/bad-app`，报告开头判定为「Vue 版本：Vue 3（发现的 Vue 2 写法记为错误），依据：manifest.json vueVersion=3」，模板部分报出的是：

```text
✖ 错误 MIG005 过滤器（模板 {{ x | f }} 或 filters 选项）
   pages/index/index.vue:3
✖ 错误 MIG006 旧插槽写法 slot=xxx
   pages/index/index.vue:6
✖ 错误 MIG007 .native 事件修饰符
   pages/index/index.vue:8
✖ 错误 MIG010 同一元素上同时使用 v-if 与 v-for
   pages/index/index.vue:9
```

第 4 行的 `{{ a || b }}`、第 10 行注释里的 `slot="commented"`、第 12 行 `#ifdef VUE2` 里的过滤器、第 14 行的 `<slot name="footer">` 都没有出现在报告里。本地 `npm test` 17 个测试全部通过；这个提交的 GitHub Actions 在 Node 18、20、22 都通过（run 48618139296）。

工具只做静态文本检查，README 里也写了，检查通过不等于升级后一定能编译或运行成功；`uni_modules` 里的插件默认不扫。我也没有拿真实项目在 HBuilderX 或微信开发者工具里逐条升级验证，上面的判断依据是官方迁移文档、仓库代码和这些测试结果。版本号 0.1.0 只写在 package.json 里，没有打 git tag，也没有发 Release。

仓库：https://github.com/MsNan/uniapp-vue3-migrate-check

</div>
