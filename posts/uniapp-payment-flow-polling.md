---
title: 'uni-app 微信小程序支付别只信 requestPayment 的 success：预支付签名、防重复点击与结果页轮询怎么写才稳'
date: 2026-12-26
category: 前端
tags: [uni-app, 微信小程序, 前端, 微信支付, Vue]
description: '整理 uni-app 微信小程序、App 与 H5 支付链路的前端落地细节：只传 orderId、以服务端订单状态为准做有限轮询、防重复点击与取消/失败区分。'
---

<div v-pre>

做 uni-app 电商、预约或会员类微信小程序，支付链路几乎是最容易出线上客诉的地方。

很多同学第一次接微信支付，习惯把流程写成三行：调下单接口拿预支付参数 -> `uni.requestPayment` -> `success` 里直接跳「支付成功页」。测试环境看着没问题，一到线上就会遇到各种奇怪问题：用户付完钱订单还是「待支付」、连点两次支付按钮生成了两笔预支付单、或者用户点取消支付也弹了个吓人的「支付失败」。

结合平时写 uni-app 支付模块的经验，整理一套比较稳的前端支付落地写法，覆盖微信小程序、App 和 H5 几个端上容易踩的坑。

## 1. 前端只传订单 ID，金额和签名绝不走前端

这是最基本的安全红线，但评审老项目时还是偶尔能看到前端把 `totalFee` 甚至商品单价直接传给预支付接口。

正确做法很简单：
- 下单阶段：前端传商品 ID、规格、数量、优惠券 ID，后端算总价、落库生成 `orderId`。
- 预支付阶段：前端只传 `orderId`，后端根据订单记录算出应付金额，在服务端调用微信统一下单接口并完成签名，把 `timeStamp`、`nonceStr`、`package`、`signType`、`paySign` 返回给前端。
- 商户密钥、APIv3 证书只存在服务端，小程序代码包里绝对不能出现。

## 2. 别把 requestPayment 的 success 当成「已到账」

`uni.requestPayment` 返回 `success`，只说明用户在微信收银台点完了确认、客户端侧流程走完了，**不代表微信支付的异步通知（notify）已经回调到你的业务后端，也不代表订单状态已经改成已支付**。

如果 `success` 里直接跳成功页，或者成功页直接读本地传过去的状态，就会出现：
- 微信回调慢了 1~2 秒，用户点「查看订单」看到的还是「待支付」；
- 极端情况下客户端弱网断连，钱扣了但前端没收到 `success` 回调。

稳妥的办法是：**以服务端订单状态为准，支付完成后做有限次数轮询**。比如每 2 秒查一次后端订单状态，最多查 5 次（10 秒）；查到 `PAID` 就进成功态，超过 5 次还没查到也不要直接报失败，而是提示「支付结果确认中，请稍后在订单列表查看」。

## 3. 微信小程序支付的完整前端写法

下面是一个可以直接复用的支付 + 轮询骨架，顺手把防重复点击和取消/失败区分开：

```ts
import { ref } from 'vue'

const paying = ref(false)

function sleep(ms: number) {
  return new Promise((resolve) => setTimeout(resolve, ms))
}

async function pollOrderStatus(orderId: string, maxRetries = 5, interval = 2000) {
  for (let i = 0; i < maxRetries; i++) {
    const res = await api.getOrderStatus({ orderId })
    if (res.status === 'PAID') return 'PAID'
    if (res.status === 'CLOSED' || res.status === 'FAILED') return res.status
    if (i < maxRetries - 1) await sleep(interval)
  }
  return 'PENDING'
}

export async function payWechatOrder(orderId: string) {
  if (paying.value) return
  paying.value = true

  try {
    // 1. 只传 orderId，由后端查单并生成预支付签名参数
    const prepay = await api.createPrepay({ orderId })

    // 2. 拉起微信收银台
    await new Promise<void>((resolve, reject) => {
      uni.requestPayment({
        provider: 'wxpay',
        timeStamp: prepay.timeStamp,
        nonceStr: prepay.nonceStr,
        package: prepay.package,
        signType: prepay.signType || 'RSA',
        paySign: prepay.paySign,
        success: () => resolve(),
        fail: (err) => reject(err),
      })
    })

    // 3. 收银台返回成功后，轮询后端确认最终状态
    uni.showLoading({ title: '确认支付结果...', mask: true })
    const finalStatus = await pollOrderStatus(orderId)
    uni.hideLoading()

    if (finalStatus === 'PAID') {
      uni.redirectTo({ url: `/pages/order/result?orderId=${orderId}&status=paid` })
    } else {
      uni.redirectTo({ url: `/pages/order/result?orderId=${orderId}&status=pending` })
    }
  } catch (err: any) {
    uni.hideLoading()
    const msg = String(err?.errMsg || '')
    // 区分用户主动取消与真实支付异常
    if (msg.includes('cancel')) {
      uni.showToast({ title: '已取消支付', icon: 'none' })
    } else {
      uni.showToast({ title: '支付未完成，请稍后重试', icon: 'none' })
    }
  } finally {
    paying.value = false
  }
}
```

几个细节值得留意：
- **按钮防连点 + 后端幂等**：前端用 `paying` 锁住按钮只是第一道防线，后端对同一个 `orderId` 在有效期内也应该复用预支付单或做幂等校验，防止弱网重试引发重复下单。
- **`uni.redirectTo` 而不是 `uni.navigateTo`**：支付完成后用 `redirectTo` 替换掉确认订单页，避免用户点返回键又退回下单页重复支付。
- **`timeStamp` 必须是字符串**：微信接口要求 `timeStamp` 为字符串类型，后端如果返回数字，在部分基础库版本里会直接报错，最好前后端都明确成 `String`。

## 4. App 端和 H5 端的几个差异

如果同一套 uni-app 代码还要打包 App 或 H5，支付这里不能直接共用小程序参数：

- **App 端**：要在 `manifest.json` 里勾选 Payment 模块，并配置好微信/支付宝开放平台参数。调用 `uni.requestPayment` 时传的是 `provider: 'wxpay' | 'alipay'` 和后端组装好的 `orderInfo`（微信是对象，支付宝是签名字符串）。
- **H5 端**：`uni.requestPayment` 在 H5 端不生效。微信内置浏览器里走公众号 JSAPI（`WeixinJSBridge.invoke('getBrandWCPayRequest', ...)`），外部手机浏览器走微信 H5 支付（跳后端返回的 `mweb_url`）或支付宝表单提交。用户从外部 App 切回浏览器时页面可能重新加载，所以 H5 更需要在回跳页面里主动查后端订单状态，并弹窗让用户点「已完成支付」触发查单。

## 5. 上线前自查清单

1. 小程序主体是否已完成微信认证、开通微信支付，并且和对应商户号完成绑定。
2. 支付结果页在「已支付」「确认中」「已取消」三种状态下是否有清晰引导，不会卡死在白屏。
3. 弱网时点完支付按钮是否处于 loading 禁用态，会不会发两次 `createPrepay`。
4. 取消支付时是否只是轻提示，而不是把错误堆栈直接吐给用户。

这套支付流程和其它 uni-app 开发规范我都顺手收在开源的技能仓库里，平时写新项目或让 AI 辅助写代码时可以直接当参考：https://github.com/MsNan/vue-uniapp-skills

</div>
