---
title: '页面跳转打不开，先查路径有没有注册，再看 navigator 有没有多写 .vue'
date: 2026-12-13
category: 前端
tags: [JavaScript, uni-app]
description: 'uniapp-route-check 0.2.0（提交 94db1d3）的 RTE006 / RTE007：跳转目标必须是 pages.json / app.json 里注册的页面（分包要带 root），navigator 的 url 不能加 .vue / .nvue 后缀。附样例副本上的本地运行结果。未在开发者工具里逐个验证。'
---

<div v-pre>

前几天写 uniapp-route-check 的时候，我主要说的是 tabBar 相关的跳转，还有用路由 API 去打开 https 网页、参数没编码这几类。这个仓库一共 9 条规则，里面有两条当时只是顺带提了一句，今天把它们单独拿出来看看：RTE006 查跳转目标有没有在 `pages.json` / `app.json` 里注册，RTE007 查 `navigator` 的 url 有没有多写 `.vue` 后缀。

**路径写错一个字母**

新建页面的时候，如果忘了在 `pages.json` 里注册，或者路径手滑拼错，跳转就会失败。uni-app 路由文档里写的是：路由API的目标页面必须是在pages.json里注册的vue页面。navigator 文档也写了：该组件类似HTML中的 a 组件，但只能跳转本地页面，目标页面必须在pages.json中注册。

我拿仓库的 `clean-app` 复制了一份，在 `pages/about/about.vue` 里加了几行故意写错的跳转：

```html
<navigator url="/pages/order/list">订单</navigator>
```

```js
uni.navigateTo({ url: '/pages/detial/detail' });
uni.redirectTo({ url: '/pages/order/list' });
uni.reLaunch({ url: '/pages/order/list' });
```

这个样例的 `pages.json` 里注册了 `pages/index/index`、`pages/user/user`、`pages/detail/detail`、`pages/about/about`，分包里还有 `pages-sub/list/list`，没有 `pages/order/list`，`detial` 则是 `detail` 拼错了。本地（Node v24.22.3）跑出来：

```text
✖ 错误 RTE006 跳转目标不是 pages.json / app.json 里注册的页面
   pages/about/about.vue:3
✖ 错误 RTE006 跳转目标不是 pages.json / app.json 里注册的页面
   pages/about/about.vue:12
✖ 错误 RTE006 跳转目标不是 pages.json / app.json 里注册的页面
   pages/about/about.vue:15
✖ 错误 RTE006 跳转目标不是 pages.json / app.json 里注册的页面
   pages/about/about.vue:16
```

有两点是我试的时候才注意到的。

第一，分包页面要带上分包的 root。同一个文件里我还写了 `uni.navigateTo({ url: '/pages-sub/list/list' })`，没有报；但如果只写 `'/pages-sub/list'`，就会报 RTE006，提示目标 `pages-sub/list` 不在注册表里。工具读分包时，会把 `root` 和分包里的页面路径拼起来再比对。

第二，`switchTab` 跳到一个没注册的页面，报的不是 RTE006，而是 RTE003「switchTab 只能跳转到 tabBar 页面」。我写的 `uni.switchTab({ url: '/pages/order/list' })` 就是这种情况。因为 switchTab 本来就只能打开 tabBar 页，目标不是 tabBar 就已经不合法了，所以这里只给了 RTE003。

**navigator 的 url 多写了 .vue**

另一条是后缀。navigator 文档在 url 属性的说明里写着：值为相对路径或绝对路径，如 "../first/first"，"/pages/first/first"，注意不能加 .vue 后缀。

从文件路径的角度看，页面确实是一个 `.vue` 文件，所以很容易顺手把后缀也写上：

```html
<navigator url="/pages/detail/detail.vue">带 vue 后缀</navigator>
```

仓库自带的 `bad-app` 样例第 9 行就是这一句，报的是：

```text
✖ 错误 RTE007 navigator 的 url 不能加 .vue / .nvue 后缀
   pages/index/index.vue:9
   <navigator> 的 url 写了「/pages/detail/detail.vue」，官方要求不要加 .vue / .nvue 后缀。
```

RTE007 只看 `navigator` 的 url，`.vue`、`.nvue`、`.uvue` 三种后缀都算。在我复制的那份里，`/pages-sub/list/list.vue` 和相对路径 `../detail/detail.nvue` 也都报了 RTE007。

有个细节：如果 `navigator` 的 url 既带了后缀，路径本身又没注册，比如 `/pages/detial/detail.vue`，工具只报 RTE007，不会再报一次「未注册」。代码里的注释写的是，后缀已经用 RTE007 说明了，避免同一处再报未注册。所以改完后缀之后，最好再跑一遍，确认路径本身是注册过的。

另外我试了在 `uni.navigateTo` 的 url 里写 `/pages/detail/detail.vue`，没有报错。工具在比对路径之前，会先把末尾的 `.vue`、`.nvue`、`.uvue`，还有 `.js`、`.ts` 去掉。README 里 RTE007 的检查对象也只写了 navigator，所以这不代表路由 API 里加后缀就是推荐写法，只是这条规则不管它。

**哪些路径会被跳过**

和之前几条规则一样，工具只看字面量路径。`url: p` 这种变量，或者 `'/pages/' + name + '/index'` 这种路径中间拼接的写法会跳过，免得误报。相对路径会按当前文件所在目录去解析，比如 `./order/list` 写在 `pages/about/about.vue` 里，解析出来是 `pages/about/order/list`。查询参数里带着 `https://` 的已注册页面，也不会被当成未注册。

本地 `npm test` 22 个测试全部通过。这个仓库最新提交还是 94db1d3（v0.2.0），这次没有新改动。

**边界**

工具只做静态检查，不改代码。README 也写了，检查通过不等于运行时一定不会失败，比如页面栈超过 10 层，要到运行时才能知道。我没有在微信开发者工具里对着真实项目逐个点这些跳转，上面的依据是官方路由和 navigator 文档、仓库代码，以及本地在样例副本上跑出来的结果。

仓库：https://github.com/MsNan/uniapp-route-check

</div>
