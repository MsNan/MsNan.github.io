---
title: 'uni-app 用 Pinia 做状态管理，别再直接解构 store 了：setup store、storeToRefs 与 uni.storage 持久化踩坑笔记'
date: 2026-12-26
category: 前端
tags: [uni-app, Vue3, Pinia, JavaScript, 前端]
description: '总结 uni-app + Vue 3 + Pinia 实战中 4 个高频问题：storeToRefs 保响应式、Setup Store 自定义 reset/logout、uni.storage 按需持久化与拦截器中延迟调用 store。'
---

<div v-pre>

在 uni-app 的 Vue 3 项目里，Pinia 基本已经取代 Vuex 成了默认状态管理方案。不过实际写起来，不少人刚从 Vuex 转过来，还是会踩几个挺隐蔽的坑：页面数据不更新、退出登录后旧账号信息还在、或者在请求拦截器里调 store 直接报错。

这篇把平时在 uni-app + Vue 3 + Pinia 项目里高频遇到的 4 个问题和对应写法整理一下，都是真实业务里踩过的。

## 1. 直接解构 store，响应式就没了

最常见的写法错误是这样的：

```ts
// ❌ 错误写法：直接解构 state 和 computed，丢失响应式
const { token, isLogin } = useUserStore()
```

Pinia 的 store 本质上是一个 `reactive` 包裹的对象，直接解构出来的 `token` 和 `isLogin` 只是那一刻的普通值，后面登录态变了，模板里不会跟着刷新。

正确写法是用 `storeToRefs` 解构状态和计算属性，而 action 方法可以直接解构：

```ts
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
// state / computed 用 storeToRefs 保持响应式
const { token, info, isLogin } = storeToRefs(userStore)
// action 可以直接解构
const { setToken, logout } = userStore
```

## 2. Setup Store 没有自带的 `$reset()`

Pinia 支持 Options Store 和 Setup Store 两种写法。Vue 3 项目里更推荐 Setup Store，组合逻辑更顺手，类型推导也干净。

但有个容易忽略的点：**Setup Store 默认没有 `$reset()` 方法**，直接调用 `userStore.$reset()` 会在运行时抛错。

所以写 Setup Store 时，最好顺手显式导出一个 `logout()` 或 `reset()` 方法，把内存状态和本地缓存一起清干净：

```ts
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export interface UserInfo {
  id: string
  nickname: string
  avatar: string
}

function readStorage<T>(key: string, fallback: T): T {
  try {
    const raw = uni.getStorageSync(key)
    return raw ? (raw as T) : fallback
  } catch {
    return fallback
  }
}

export const useUserStore = defineStore('user', () => {
  const token = ref<string>(readStorage('token', ''))
  const refreshToken = ref<string>(readStorage('refreshToken', ''))
  const info = ref<UserInfo | null>(readStorage<UserInfo | null>('userInfo', null))

  const isLogin = computed(() => Boolean(token.value))

  function setToken(payload: { token: string; refreshToken?: string }) {
    token.value = payload.token
    uni.setStorageSync('token', payload.token)
    if (payload.refreshToken) {
      refreshToken.value = payload.refreshToken
      uni.setStorageSync('refreshToken', payload.refreshToken)
    }
  }

  function setInfo(user: UserInfo) {
    info.value = user
    uni.setStorageSync('userInfo', user)
  }

  function logout() {
    token.value = ''
    refreshToken.value = ''
    info.value = null
    uni.removeStorageSync('token')
    uni.removeStorageSync('refreshToken')
    uni.removeStorageSync('userInfo')
  }

  return { token, refreshToken, info, isLogin, setToken, setInfo, logout }
})
```

## 3. 持久化别用 localStorage，小程序端直接挂

很多 Web 端的 Pinia 持久化插件默认走 `localStorage`，在 H5 调试时完全正常，一编到微信小程序就报错或者读不到值，因为小程序根本没有 `window.localStorage`。

在 uni-app 里做持久化，记住两条：
- 统一走 `uni.getStorageSync` / `uni.setStorageSync` / `uni.removeStorageSync`；如果用 `pinia-plugin-persistedstate`，记得自定义 `storage` 适配到 `uni` 的同步存储 API。
- **按需持久化**，只存 `token`、`refreshToken`、轻量用户信息、主题/语言这类真正需要跨重启保留的字段；接口列表、弹窗开关、表单草稿不要全往 storage 里塞，小程序单个 key 和总容量都有上限，读写太频繁还会拖慢启动速度。

## 4. 在请求拦截器或模块顶层调 `useUserStore()` 报错

另一个高频报错是：

> `getActivePinia()` was called but there was no active Pinia.

通常发生在两个地方：
1. 在 `utils/request.ts` 的**模块顶层**直接写了 `const userStore = useUserStore()`。此时 `main.ts` 还没执行 `app.use(pinia)`，导入模块时就触发了调用。
2. 在 `App.vue` 的某些早期钩子或者独立工具函数里还没挂载 Pinia 就去读 store。

解决方式很直接：**把 `useUserStore()` 挪到函数内部延迟调用**，或者把 `pinia` 实例单独抽到一个文件里导出，在 `setup` 外显式传入：

```ts
// stores/index.ts
import { createPinia } from 'pinia'
export const pinia = createPinia()

// main.ts
import { createSSRApp } from 'vue'
import App from './App.vue'
import { pinia } from './stores'

export function createApp() {
  const app = createSSRApp(App)
  app.use(pinia)
  return { app }
}

// utils/request.ts
import { useUserStore } from '@/stores/user'

export function buildAuthHeader() {
  // 在真正发请求时再获取 store，不要写在文件顶层
  const userStore = useUserStore()
  return userStore.token ? { Authorization: `Bearer ${userStore.token}` } : {}
}
```

## 5. 模块划分尽量克制

小中型 uni-app 项目其实用不到十几个 store，按职责拆 3~4 个就够了：
- `stores/user.ts`：登录态、token、当前用户信息
- `stores/app.ts`：系统信息、安全区高度、网络状态、全局配置
- `stores/cart.ts` 或具体核心业务模块：确实需要跨多页面同步的数据

页面内部自己的筛选项、分页状态，直接留在页面 `ref` 或 composable 里就行，塞进 Pinia 反而容易造成切页后脏数据残留。

这套 Pinia 写法规范和其它 uni-app 日常避坑点我都整理在开源仓库里了，有需要的可以参考：https://github.com/MsNan/vue-uniapp-skills

</div>
