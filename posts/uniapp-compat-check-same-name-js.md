---
title: "Vue3 页面目录里不要放同名 js：小程序会编译冲突"
date: 2026-12-03
category: 前端
tags: [JavaScript, uni-app, Vue]
description: "uniapp-compat-check 0.5.0 的 FILE001：Vue3 页面或组件目录下不要放与 vue/nvue 同名的 js/ts，否则小程序编译会冲突。Vue2、工具文件和 .d.ts 不报。依据官方注意页和 CI。"
---

<div v-pre>

给 uni-app 项目加检查时，有些问题不在某一行代码里，而在文件怎么摆。

官方「注意」页写明：Vue3 项目的页面或组件目录下，不能使用与 vue、nvue 同名的 js、ts 文件。原因是小程序端会把 vue 编成同名的 js、json、wxml、wxss，如果旁边已经有一份同名 js 或 ts，就会冲突。

比如目录里同时有 `pages/list/list.vue` 和 `pages/list/list.js`，或 `components/foo/foo.nvue` 和 `components/foo/foo.ts`，就属于这种情况。改名，或把这份 js/ts 移出该目录即可。同目录下的工具文件 `list-utils.js` 不是同名，不会报。`list.d.ts` 的主文件名是 `list.d`，跟 `list.vue` 也不是同名。匹配时大小写不敏感，`List.vue` 和 `list.ts` 仍算冲突。

我把这条做成了 uniapp-compat-check 0.5.0（提交 d957171）的 FILE001。它只在能判定为 Vue3 的项目上报：先看 `manifest.json` 的 `vueVersion`，再看 `package.json` 里 `vue` 的主版本，或是否依赖 `@dcloudio/vite-plugin-uni`。manifest 写成 Vue2 时，即使 package 里是 Vue 3，也按 Vue2 处理、不报。无法判定版本时也不报。官方原文点名的是 vue 和 nvue，没有写 uvue，规则也就不把 uvue 算进去。

同一份提交还加了 VUE002（属性里的微信小程序式插值）。测试在 `test/filename.test.js`。GitHub Actions 的 Node 18、20、22 全部通过（run 46942398985）。规则从 11 条加到 13 条，测试从 46 条加到 56 条。package.json 版本是 0.5.0，未打 tag、未发 Release。我没有在微信开发者工具里对着真实项目复现这次编译冲突，依据是官方文档和仓库测试。

仓库：https://github.com/MsNan/uniapp-compat-check

</div>
