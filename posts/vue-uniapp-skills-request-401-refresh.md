---
title: 'uni.request 封装 401 自动刷新 Token 的 3 个坑：并发重复刷新、重试死循环、连跳多次登录页'
date: 2026-12-23
category: 前端
tags: [uni-app, 微信小程序, 前端, TypeScript]
description: '基于 vue-uniapp-skills uniapp-request 的 TypeScript 封装拆解并发 401 刷新锁、retried 防死循环、toLogin 互斥跳登录页及小程序端注意事项。'
---

<div v-pre>

做 uni-app 项目时，接口层封装 `uni.request` 看起来是个很常规的活，但真到线上跑起来，401 自动刷新 Token 这块几乎每个项目都踩过坑。

最常见的场景是：用户隔了两天重新打开小程序，首页 `onLoad` 一口气并发发出 4 个接口（用户信息、轮播图、未读消息、订单角标），此时 accessToken 刚好过期，后端同时返回 4 个 401。

如果请求封装里只是简单写个「遇到 401 就调 `/auth/refresh`，成功后再重发，失败就 `uni.navigateTo` 去登录页」，线上马上会出三个问题：

1. **并发 401 触发多次刷新**：4 个请求各调一次 `/auth/refresh`。如果后端做了 Refresh Token 轮换（用一次旧的就作废），第一个请求刷新成功，后面三个拿着旧 Refresh Token 全被拒，结果把刚登录好的状态又踢回登录页。
2. **重试死循环**：刷新接口返回了 200，但新 Token 因为权限、签名或后端时钟问题依然拿了 401，没有重试标记的话，就会无限递归 `request -> 401 -> refresh -> request`。
3. **连跳多次登录页**：Refresh Token 真过期时，4 个失败请求各执行一次 `uni.navigateTo('/pages/login/login')`，小程序页面栈里直接叠了三四个登录页，用户点返回怎么退都退不出去。

下面把我在项目里一直用的 TypeScript 封装拆开讲一遍，核心就是三个状态锁。

## 1. 共享一个 refreshing Promise，并发 401 只刷一次

不要在每次遇到 401 时各自 new 一个刷新请求，而是把正在进行的刷新 Promise 缓存到模块级变量 `refreshing` 里：

```ts
import { useUserStore } from '@/stores/user'

const BASE_URL = import.meta.env.VITE_API_BASE

let refreshing: Promise<boolean> | null = null

async function refreshToken(): Promise<boolean> {
  const user = useUserStore()
  if (!user.refreshToken) return false

  refreshing ||= new Promise<boolean>((resolve) => {
    uni.request({
      url: BASE_URL + '/auth/refresh',
      method: 'POST',
      data: { refreshToken: user.refreshToken },
      success: (r: any) => {
        if (r.statusCode === 200 && r.data.code === 0) {
          user.setToken(r.data.data)
          resolve(true)
        } else {
          resolve(false)
        }
      },
      fail: () => resolve(false),
    })
  }).finally(() => {
    refreshing = null
  })

  return refreshing
}
```

这里的逻辑很直接：第一个 401 进来时 `refreshing` 为 `null`，创建请求并赋值；紧跟着进来的第 2、3、4 个 401 调用 `refreshToken()` 时，拿到的是同一个 `Promise<boolean>`，全部挂起等那一次请求结束。

不管成功还是失败，`.finally(() => { refreshing = null })` 都会把锁清掉，不影响下一轮过期刷新。

## 2. 给单次请求加 retried 标记，杜绝无限重试

拿到 `refreshToken()` 返回 `true` 后，重发原请求时一定要带上 `retried: true`，并且请求头里的 `Authorization` 不能提前写死在 `opt.header` 里，要让重发的那次 `request()` 重新从 `useUserStore().token` 读最新值：

```ts
interface Res<T> {
  code: number
  data: T
  msg: string
}

interface Opt extends Omit<UniApp.RequestOptions, 'success' | 'fail'> {
  loading?: boolean
  retried?: boolean
}
```

在 `success` 回调里判断：

```ts
if (res.statusCode === 401) {
  if (!opt.retried && (await refreshToken())) {
    return resolve(request<T>({ ...opt, retried: true }))
  }
  gotoLogin()
  return reject(new Error('未登录'))
}
```

这样即使极端情况下刷新后的新 Token 依然 401，第二次进来因为 `opt.retried === true`，会直接走 `gotoLogin()` 并 reject，不会把小程序卡死在死循环里。

## 3. 登录跳转加互斥锁，并记下当前页面路径

当 Refresh Token 确实失效时，等待同一个 `refreshing` 的 4 个请求会同时拿到 `false`，然后几乎在同一帧里调用 `gotoLogin()`。如果不加锁，`uni.navigateTo` 会连续触发多次：

```ts
let toLogin = false

function gotoLogin() {
  if (toLogin) return
  toLogin = true
  useUserStore().logout()
  const pages = getCurrentPages()
  const cur = pages[pages.length - 1]
  uni.navigateTo({
    url: '/pages/login/login?redirect=' + encodeURIComponent('/' + (cur?.route ?? '')),
    complete: () => {
      toLogin = false
    },
  })
}
```

几个细节顺带提一下：
- 必须在 `complete` 回调里把 `toLogin` 复原成 `false`，不要写在 `success` 里，否则万一跳转失败（比如页面栈满 10 层），后面就永远跳不动登录页了。
- 如果项目里登录页回跳的目标可能是 tabBar 页，登录页接收 `redirect` 时要区分 `uni.switchTab` 和 `uni.redirectTo`，不然小程序端会报错。

## 4. 完整封装与小程序端两个容易漏的点

合在一起的 `utils/request.ts` 很短，不到 60 行：

```ts
export function request<T = unknown>(opt: Opt): Promise<T> {
  const user = useUserStore()
  if (opt.loading) uni.showLoading({ title: '加载中', mask: true })

  return new Promise<T>((resolve, reject) => {
    uni.request({
      timeout: 15000,
      ...opt,
      url: /^https?:/.test(opt.url) ? opt.url : BASE_URL + opt.url,
      header: {
        'Content-Type': 'application/json',
        ...(user.token ? { Authorization: `Bearer ${user.token}` } : {}),
        ...opt.header,
      },
      success: async (res) => {
        const body = res.data as Res<T>
        if (res.statusCode === 401) {
          if (!opt.retried && (await refreshToken())) {
            return resolve(request<T>({ ...opt, retried: true }))
          }
          gotoLogin()
          return reject(new Error('未登录'))
        }
        if (res.statusCode >= 200 && res.statusCode < 300 && body.code === 0) {
          return resolve(body.data)
        }
        uni.showToast({ title: body?.msg || `请求失败(${res.statusCode})`, icon: 'none' })
        reject(body)
      },
      fail: (err) => {
        uni.showToast({ title: '网络异常，请稍后重试', icon: 'none' })
        reject(err)
      },
      complete: () => opt.loading && uni.hideLoading(),
    })
  })
}

export const http = {
  get: <T>(url: string, data?: object, o?: Partial<Opt>) =>
    request<T>({ url, data, method: 'GET', ...o }),
  post: <T>(url: string, data?: object, o?: Partial<Opt>) =>
    request<T>({ url, data, method: 'POST', ...o }),
}
```

实际落地到微信小程序还有两处容易踩坑：
- **不要直接引 axios**：小程序环境里没有浏览器 `XMLHttpRequest`，直接装 `axios` 在 H5 跑得好好的，一编微信小程序就报错（除非额外配小程序 adapter，但没必要为了封装多背一层包体积）。
- **上传文件单独封装**：`uni.request` 不处理 `multipart/form-data`，头像/图片上传要单独封装 `uni.uploadFile`，并在请求头里同样带上 `Authorization`；另外小程序正式环境记得在微信公众平台后台把 `BASE_URL` 配进 request 合法域名（必须 HTTPS）。

这份请求封装连同其他 uni-app 常用规范我都整理在开源仓库里，平时开新项目直接复用：https://github.com/MsNan/vue-uniapp-skills

</div>
