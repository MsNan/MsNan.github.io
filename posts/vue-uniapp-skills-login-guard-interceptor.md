---
title: 'uni.addInterceptor 做登录拦截：switchTab 漏拦、H5 直接输网址能绕过、登录后回跳 tabBar 页失败'
date: 2026-12-22
category: 前端
tags: [uni-app, Vue.js, JavaScript, 前端]
description: '按 vue-uniapp-skills uniapp-login 的路由守卫写法在 uni-app Vue3 项目 H5 端实测：switchTab 漏拦、H5 直接打开页面绕过拦截器、回跳 tabBar 页 redirectTo 失败及改法。'
---

<div v-pre>

uni-app 没有 Vue Router 那种全局前置守卫，想做"没登录就先去登录页"，常用的办法是 `uni.addInterceptor` 拦截跳转 API。我整理的 vue-uniapp-skills 技能包里，`uniapp-login` 技能对登录守卫是这样写的：

```js
uni.addInterceptor('navigateTo', { invoke(args) { if (needLogin(args.url) && !token()) { uni.navigateTo({ url: '/pages/login/login?redirect=' + encodeURIComponent(args.url) }); return false } } })
```

后面还跟了一句：同时拦截 `redirectTo/reLaunch/switchTab`。

这段代码看着不长，但真正接进项目时，容易出问题的恰恰是这一句"同时拦截"，以及拦截之后的回跳。为了不凭印象下结论，我拿 bishe-kit 的 uni-app 用户端（Vue3，@C```dcloudio/uni-app` 版本 3.0.0-5020620260917001）复制了一份做测试：加了一个需要登录的普通页 `pages/mine/profile`，把守卫改成和技能里一样的判断逻辑，编译成 H5 后用无头 Chrome 逐项点了一遍。下面是实际结果。

## 先确认基础行为：invoke 返回 false 能拦住跳转

守卫的核心是 `invoke` 里 `return false`。官方拦截器文档没有专门写返回值，所以先验证这一点。未登录状态下，从首页分别用三种方式去 profile 页：

| 跳转方式 | 结果 |
| --- | --- |
| `uni.navigateTo` 到 profile | 被拦下，进入登录页 |
| `uni.redirectTo` 到 profile | 被拦下，进入登录页 |
| `uni.reLaunch` 到 profile | 被拦下，进入登录页 |
| `<navigator url="/pages/mine/profile?from=nav">` | 被拦下，进入登录页 |
| 已登录后再 `uni.navigateTo` 到 profile | 正常进入 profile |

返回 false 确实取消了原来的跳转，然后守卫自己再 `navigateTo` 到登录页。`navigator` 组件也会经过 `navigateTo` 的拦截器，这一点比较省心，不用单独处理。

顺带看到一个现象：登录页地址栏里是 `redirect=%252Fpages%252Fmine...`，看起来像被编码了两次。我在登录页 `onLoad` 里打印了一下，拿到的 `q.redirect` 是 `/pages/mine/profile?from=test`，已经是解码后的路径。所以 H5 地址栏里的样子不用管，登录页按现有写法 `decodeURIComponent(q.redirect)` 取到的值是对的。

## 坑一：漏掉 switchTab，tabBar 页等于没拦

很多项目的守卫是照着"拦截跳转"的思路写的，但只写了 `navigateTo`、`redirectTo`、`reLaunch`。bishe-kit 原本的 client/src/utils/guard.js 就是这样：

```js
for (const api of ['navigateTo', 'redirectTo', 'reLaunch']) {
  uni.addInterceptor(api, {
    invoke(args) {
      const path = args.url.split('?')[0]
      if (NEED_LOGIN.includes(path) && !uni.getStorageSync('token')) {
        uni.navigateTo({ url: '/pages/login/login?redirect=' + encodeURIComponent(args.url) })
        return false
      }
      return args
    },
  })
}
```

tabBar 页面只能用 `uni.switchTab` 进入，不在这个列表里就拦不到。我把"我的"页 `/pages/mine/mine` 加进需要登录的列表，未登录时测试：

| 守卫拦截的 API | `uni.switchTab` 去"我的" | 点击底部 tabBar 的"我的" |
| --- | --- | --- |
| 不含 switchTab | 直接进入"我的"页 | 直接进入"我的"页 |
| 加上 switchTab | 被拦下，进入登录页 | 被拦下，进入登录页（H5） |

所以技能里那句"同时拦截 switchTab"不是可有可无的补充。只要有 tabBar 页需要登录，就必须把它加进去。

还有一点要单独说：uni-app 官方拦截器文档里写着，拦截 `uni.switchTab` 本身没有问题，但在微信小程序端，点击 tabBar 的底层逻辑并不是触发 `uni.switchTab`，会误以为拦截无效，这种情况要在 tabBar 页面的 `onShow` 里处理。我这次只测了 H5，H5 上点 tabBar 能被 switchTab 拦截器拦到；小程序端点击 tabBar 的表现我没有实测，按官方文档的说法，需要在页面 `onShow` 里再兜一层。

## 坑二：H5 地址栏直接输网址，根本不经过拦截器

拦截器拦的是跳转 API。H5 上用户直接在地址栏输入页面地址，或者打开别人发来的链接，不会调用这些 API。实测未登录时直接打开 `#/pages/mine/profile`，页面直接显示出来了，控制台里没有任何守卫日志。

所以拦截器只能挡住"应用内跳转"这一条路。需要登录的页面，最好在自己的 `onLoad` 或 `onShow` 里再检查一次登录态，没登录就跳登录页。当然最终能不能看到数据，还是要靠后端接口校验 token，前端守卫只负责体验。

## 坑三：登录成功后，回跳 tabBar 页失败

拦截时守卫把原地址放进了 `redirect` 参数。bishe-kit 登录页登录成功后是这样回跳的：

```js
setTimeout(() => (redirect.value ? uni.redirectTo({ url: redirect.value }) : uni.switchTab({ url: '/pages/mine/mine' })), 400)
```

如果被拦截的是普通页，这样没问题。实测从 profile 被拦到登录页，登录成功后正常回到了 `/pages/mine/profile?from=test`。

但如果被拦截的是 tabBar 页，`redirect` 里存的就是 tabBar 页路径，而 `redirectTo` 不能跳 tabBar 页。实测从"我的"被拦到登录页，登录成功后页面提示"登录成功"，但停在登录页没动，控制台里是：

```text
redirectTo:fail can not redirectTo a tabbar page
```

token 已经存下了，用户却卡在登录页，很容易被当成登录失败。

改法是回跳前判断目标是不是 tabBar 页：

```js
const TAB_PAGES = ['/pages/index/index', '/pages/book/book', '/pages/mine/mine']
function goAfterLogin(redirect) {
  if (!redirect) return uni.switchTab({ url: '/pages/mine/mine' })
  const path = redirect.split('?')[0]
  if (TAB_PAGES.includes(path)) return uni.switchTab({ url: path })
  uni.redirectTo({ url: redirect })
}
```

`switchTab` 本身不支持带参数，所以 tabBar 页如果需要带回跳参数，只能放到全局状态或本地缓存里，登录后再读。

## 还有两处容易忽略的细节

**路径要统一格式。** 守卫里用 `args.url.split('?')[0]` 取路径，再和名单比较。名单里写的是以 `/` 开头的路径，如果业务代码里有人用了不带开头斜杠的相对路径，就匹配不上。登记名单和跳转时统一用绝对路径最省事。

**判断登录态要和请求层一致。** bishe-kit 的守卫读的是 `uni.getStorageSync('token')`，用户 store 初始化时也是从同一个 key 读，两边一致。如果守卫读 storage、请求层读 Pinia，退出登录时只清了一边，就会出现守卫认为已登录、接口却返回 401 的情况。

## 对照一下

- 拦截列表里加上 `switchTab`，否则 tabBar 页拦不住
- 小程序端点击 tabBar 不一定触发 `switchTab`，在 tabBar 页 `onShow` 里再检查一次
- H5 直接输网址不经过拦截器，需要登录的页面自己在 `onLoad`/`onShow` 里兜底
- 登录后回跳时，目标是 tabBar 页就用 `switchTab`，否则 `redirectTo` 会失败
- 前端守卫只管跳转体验，接口权限仍然要后端校验

仓库地址：https://github.com/MsNan/vue-uniapp-skills

</div>
