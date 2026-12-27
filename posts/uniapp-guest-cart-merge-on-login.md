---
title: 'uni-app 电商项目做「游客购物车登录后自动合并」，Pinia + 后端接口怎么设计最省心'
date: 2026-12-27
category: 前端
tags: [uni-app, Pinia, Vue3, 电商, 前端]
description: '介绍 uni-app + Pinia 电商项目中 guestCart 与 serverCart 双数据源拆分、productId|spec 复合键以及登录后批量合并接口的前后端实现细节。'
---

<div v-pre>

做电商类 uni-app 项目，有一个看似很小、但几乎每个项目都会返工的需求：**用户还没登录时就能把商品加进购物车，等他点击「去结算」完成登录后，之前选好的商品不能丢，还要和账号原本云端购物车里的商品自动合并。**

如果一开始没想清楚数据结构，写出来的代码往往会变成：页面里到处写 `if (loggedIn) ... else ...`，登录成功后再手动遍历本地数组一条条调 `addCart` 接口，网络一抖就会漏单、重复加数量，甚至退出登录后还能看到上一个账号的购物车。

结合自己写 uni-app（Vue 3 + Pinia）+ Node.js/Express 多端电商项目的实践，分享一套比较干净的「双数据源 + 登录一次合并」实现方案。

## 1. 先把状态拆清楚：`guestCart` 和 `serverCart` 分开存，对外只暴露一个 `cart`

很多人习惯只维护一个 `cart` 数组，未登录时读写本地缓存，登录后覆盖成接口数据。这样写最大的麻烦是：**退出登录、token 过期、多账号切换时，本地状态和服务端状态容易串掉。**

更清晰的办法是在 Pinia 里拆成两份状态，用 getter 统一收口，业务页面完全不需要关心当前到底读的是本地还是服务端：

```js
import { defineStore } from 'pinia'
import { api } from '../api/request'

const getStorage = (key, fallback) => {
  try {
    const val = uni.getStorageSync(key)
    return val === '' || val === undefined ? fallback : val
  } catch {
    return fallback
  }
}

export const useShopStore = defineStore('shop', {
  state: () => ({
    token: getStorage('token', ''),
    user: getStorage('user', null),
    guestCart: getStorage('guestCart', []), // 游客购物车
    serverCart: [],                          // 服务端购物车
  }),
  getters: {
    loggedIn: (s) => !!s.token,
    cart(s) {
      return s.token ? s.serverCart : s.guestCart
    },
    cartCount() {
      return this.cart.reduce((sum, item) => sum + item.qty, 0)
    },
    checkedItems() {
      return this.cart.filter((item) => item.checked)
    },
    checkedTotal() {
      return this.checkedItems.reduce(
        (total, item) => total + item.product.price * item.qty,
        0
      )
    },
  },
})
```

这么拆完之后，购物车页面、底部 tabBar 角标、商品详情页只需要读 `store.cart` 和 `store.cartCount`，完全无感切换。

## 2. 购物车项的唯一键：用 `productId + '|' + spec`

电商购物车里同一个商品选了不同规格（比如「黑色 / L 码」和「白色 / M 码」）必须是两条独立记录，而选了相同商品 + 相同规格时要累加数量。

前后端约定好同一个复合键 `key = productId + '|' + spec`（如果有独立 `skuId` 用 `skuId` 更好），加购逻辑就会非常对称：

```js
async addToCart(product, spec, qty = 1) {
  if (this.token) {
    this.serverCart = await api.cartAdd({
      productId: product.id,
      spec,
      qty,
    })
    return
  }
  const key = product.id + '|' + spec
  const existed = this.guestCart.find((i) => i.key === key)
  if (existed) {
    existed.qty += qty
  } else {
    this.guestCart.push({
      key,
      productId: product.id,
      spec,
      qty,
      checked: true,
      product,
    })
  }
  uni.setStorageSync('guestCart', this.guestCart)
}
```

## 3. 登录合并的 3 个关键细节

登录动作里最容易踩坑的地方有三处：

1. **不要在前端循环调单条加购接口**：用户游客态加了 8 件商品，发 8 个并发请求既慢又容易触发限流。后端单独提供一个 `POST /api/cart/merge` 批量合并接口，一次请求搞定，并直接返回合并后的最新完整购物车视图。
2. **只传最小必要字段，绝不信任前端的价格和商品信息**：前端只传 `{ productId, spec, qty, checked }`，商品是否下架、最新单价、库存和数量上限一律由后端重算。
3. **合并接口成功返回后再清空 `guestCart`**：如果登录成功了，但弱网下 `cartMerge` 刚好超时失败，先别急着把 `guestCart` 清空，否则用户辛辛苦苦选的商品就凭空消失了。

前端 `login` action 写起来大概是这样：

```js
async login(phone, code) {
  const r = await api.login(phone, code)
  this.token = r.token
  this.user = r.user
  uni.setStorageSync('token', r.token)
  uni.setStorageSync('user', r.user)

  if (this.guestCart.length) {
    const payload = this.guestCart.map(({ productId, spec, qty, checked }) => ({
      productId,
      spec,
      qty,
      checked,
    }))
    this.serverCart = await api.cartMerge(payload)
    // 确认服务端合并成功后再清空本地游客购物车
    this.guestCart = []
    uni.setStorageSync('guestCart', this.guestCart)
  } else {
    await this.loadCart()
  }
}
```

## 4. 后端合并接口怎么写才不容易出脏数据

服务端这边其实非常简洁，复用单条加购的校验函数就行，重点是做好**数量上限截断**和**已下架商品静默跳过**（不能因为游客购物车里混了一件已下架商品，导致整批合并 400 报错）：

```js
function addItem(uid, { productId, spec, qty, checked = true }) {
  const product = findActiveProduct(productId)
  const n = toValidQty(qty)
  if (!product || !n) return false

  const cart = cartOf(uid)
  const key = productId + '|' + spec
  const existed = cart.find((i) => i.key === key)
  if (existed) {
    existed.qty = Math.min(999, existed.qty + n)
    if (checked) existed.checked = true
  } else {
    cart.push({
      key,
      productId: Number(productId),
      spec,
      qty: Math.min(999, n),
      checked: !!checked,
    })
  }
  return true
}

app.post('/api/cart/merge', auth, async (req, res) => {
  const items = Array.isArray(req.body.items) ? req.body.items : []
  items.forEach((item) => addItem(req.uid, item))
  await db.write()
  ok(res, cartView(req.uid))
})
```

这里有两个顺手照顾到体验的小细节：
- `cartView(req.uid)` 在返回给前端时再按最新的商品表关联出 `product.price`、`title`、`cover`，保证价格永远是最新的；
- 合并相同 SKU 时，如果游客态勾选了该商品，合并后保持 `checked = true`，符合用户「我刚选好去登录结账」的直觉。

## 5. 退出登录别忘了清干净

退出登录时把 `token`、`user` 和内存里的 `serverCart` 一起清掉即可，不需要动 `guestCart`（此时已经是空数组了），页面会自动切回干净的游客态，不会把上一个账号的购物车残留在界面上：

```js
logout() {
  this.token = ''
  this.user = null
  this.serverCart = []
  uni.removeStorageSync('token')
  uni.removeStorageSync('user')
}
```

这套前后端完整代码（包含 uni-app 前端 Pinia store 和 Node.js/Express 演示后端）放在我的多端电商练手项目里，有兴趣可以直接翻 `src/store/index.js` 和 `server/index.js`：

https://github.com/MsNan/taohaowu-shop

</div>
