---
title: 'uni-app Vue 3 小程序页面卡顿排查实录：从 setData 瘦身、shallowRef 到长列表分页优化'
date: 2026-12-31
category: 前端
tags: [uni-app, Vue 3, 微信小程序, 性能优化]
description: '结合 uni-app Vue 3 小程序项目实践，按排查顺序梳理 setData 体积瘦身、shallowRef/markRaw、长列表分页与虚拟列表、图片与首屏分层及内存清理要点。'
---

<div v-pre>

做 uni-app 小程序项目久了，大概率都会遇到同一类反馈：「测试机上点进列表页白屏一两秒」「商品滑到第三页就开始掉帧」「切几个 Tab 回来手机明显发烫」。

前段时间把手里几个 Vue 3 + uni-app 老项目的性能问题集中过了一遍，也把排查清单沉淀进了平时自己用的规范里。复盘下来，**小程序卡顿八成不是 Vue 3 本身慢，而是渲染层通信数据太大、响应式追踪过重，外加滚动和定时器没管住**。这篇文章把实际项目里最常见、收益也最明显的几个优化点按排查顺序拆开写一下。

---

## 一、先量后改：别靠体感猜哪里慢

在动代码之前，先用工具看一眼真实瓶颈，能省掉大量无用功：

- **微信小程序**：直接开微信开发者工具的 **Audits（体验评分）** 和 **Performance** 面板。重点看三项：`setData` 单次数据大小（超过 256KB 会有明显警告）、`setData` 调用频率（每秒几十次基本必掉帧）、首屏渲染耗时。
- **H5 端**：用 Chrome Lighthouse 跑一遍，看 LCP、长任务和图片体积。

很多时候打开控制台一看，问题根本不在复杂动画，而是接口一次吐回 50 条嵌套对象，被整包塞进了响应式数组里。

---

## 二、给 setData 瘦身：只留模板真正在用的字段

小程序是逻辑层和渲染层双线程通信，uni-app 底层每次状态更新都要把 diff 后的数据通过 `setData` 传给视图层。后端列表接口经常一条记录带三四十个字段（富文本、扩展 JSON、审计时间、各种冗余嵌套对象），模板里其实只渲染了标题、封面、价格和状态四五个字段。

### 1. 进响应式之前先做字段裁剪

别把 `res.data.list` 原样 `push` 进 `ref([])`，先映射成视图模型：

```ts
interface OrderCardItem {
  id: string
  title: string
  cover: string
  amountText: string
  statusLabel: string
}

function toOrderCard(raw: any): OrderCardItem {
  return {
    id: String(raw.id),
    title: raw.title ?? '',
    cover: raw.coverUrl ?? '',
    amountText: (Number(raw.amountCent || 0) / 100).toFixed(2),
    statusLabel: raw.statusName ?? ''
  }
}
```

顺手把金额格式化、状态文案这种计算也在映射阶段算好，模板里就不用写 `{{ formatPrice(item.amount) }}` 了——**模板里调用方法，每次重新渲染都会把整页所有行重新算一遍**，换成预先算好的字段或 `computed` 干净得多。

### 2. 纯展示的大数组用 `shallowRef` 或 `markRaw`

比如省市区树、商品规格表、只读历史明细，根本不会去改里面某一层的单个属性。如果用普通 `ref`，Vue 3 会递归给每个对象包一层 `Proxy`，既占内存又拖慢初始化。

```ts
import { shallowRef, markRaw } from 'vue'

// 整组替换时触发更新，不对内部每个对象做深层响应式代理
const list = shallowRef<OrderCardItem[]>([])

function appendPage(rows: any[]) {
  const next = rows.map(raw => markRaw(toOrderCard(raw)))
  list.value = [...list.value, ...next]
}
```

这一改下来，几百条数据的列表在低端安卓机上初始化耗时能直接砍掉一大半。

---

## 三、长列表别硬扛：分页 + 二维分组或虚拟列表

列表页做到几百条以后，哪怕每条字段已经很瘦，`list.value = [...list.value, ...next]` 依然有个隐藏坑：**整个大数组作为一次更新推给视图层，节点数越滚越大**。

实际项目里我一般按数据规模分两档处理：

1. **一两百条以内**：正常分页 + `onReachBottom`，每页 15～20 条，`v-for` 的 `:key` 必须用稳定的业务 `id`（绝对不要用 `index`）。另外可以把列表按页存成二维数组 `pages[pageIndex]`，新来一页只更新 `pages[pageIndex]`，避免每次把前面已经渲染好的几十条再 diff 一遍。
2. **明确会翻到几百上千条**（如订单流水、聊天记录、商品瀑布流）：直接上成熟虚拟列表方案（例如 `z-paging` 的虚拟列表模式），只挂载可视区附近节点，滚动帧率会稳很多。

---

## 四、图片与首屏：消掉白屏和抖动

列表掉帧之外，用户感知最强的就是「点进来先白一下，图片出来又把下面内容顶跳一下」。

### 1. 图片三件套

- **开 `lazy-load`**：长列表 `<image>` 务必加上 `lazy-load`，避免一进页面把首屏外几十张图同时发起请求。
- **加 CDN 裁剪和 webp 参数**：一个 160rpx × 160rpx 的缩略图，别把 2MB 的原图拉下来再靠 CSS 缩，带上 OSS/COS 的宽度缩放和 webp 参数，体积通常能省 80% 以上。
- **固定宽高或 `aspect-ratio`**：给图片容器定死尺寸，图片没回来之前占位稳定，加载完不会触发布局重排抖动。

### 2. 首屏请求分层

很多页面 `onLoad` 里串行 `await` 三四个接口（用户信息 → 字典配置 → 推荐位 → 主列表），把首屏拖到两三秒。

更稳的做法是分两层：
- **首屏必须的接口**放 `Promise.all` 并行发，配合轻量骨架屏先撑住视觉结构；
- **非首屏模块**（比如弹窗公告、埋点配置、底部猜你喜欢）延后到 `onReady` 之后再发，不跟主内容抢带宽和主线程。
- 业务模块多的时候尽早拆 **分包 + `preloadRule` 预下载**，主包越瘦，冷启动越快。

---

## 五、高频事件与内存泄漏：用久了发烫的元凶

有两个细节开发阶段在模拟器上完全看不出来，到了真机长时间操作才会暴露：

### 1. 少用 `onPageScroll`，优先 `IntersectionObserver`

`onPageScroll` 在小程序里属于高频跨线程回调，只要页面里声明了它，哪怕函数体只有两行，滚动时都会不停在视图层和逻辑层之间发消息。

如果你的需求只是「吸顶导航」「元素曝光埋点」「判断某个区域滚出视口」，直接换 `uni.createIntersectionObserver`，只在交叉状态变化时触发一次，几乎零开销。确实要用 `scroll` 或 `input` 的场景，务必套上节流或防抖。

### 2. `v-show` 和 `v-if` 按切换频率选

频繁切换的 Tab 面板或筛选条用 `v-show`（避免反复销毁重建组件树）；很少打开的重型弹窗、复杂表单用 `v-if`（平时根本不挂载，减少初始节点数）。

### 3. 页面卸载一定清干净副作用

小程序页面栈反复进出，如果忘记清理下面四类资源，内存会一路涨到闪退：

```ts
import { onUnload } from '@dcloudio/uni-app'

let timer: ReturnType<typeof setInterval> | null = null
const onRefresh = () => { /* ... */ }

uni.$on('order:refresh', onRefresh)

onUnload(() => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  uni.$off('order:refresh', onRefresh)
  // 若页面内持有 WebSocket 或音视频上下文，也在这里一并 close / stop
})
```

如果是 App 端遇到特别复杂的手势动画或高频图表，逻辑层 JS 线程扛不住，就考虑把对应模块切到 `nvue` 或 `renderjs`，另外启动页接口千万别阻塞首屏跳转。

---

## 小结

回过头看，uni-app 性能优化其实没有太多玄学，按这个顺序查基本都能定位到八九不离十：

1. 先用开发者工具 Audits / Performance 看 `setData` 体积和频率；
2. 列表数据先裁剪字段，纯展示大数组上 `shallowRef` / `markRaw`；
3. 图片配齐 `lazy-load` + CDN 压缩 + 固定宽高，首屏接口并行化；
4. 用 `IntersectionObserver` 替代能省掉的 `onPageScroll`，`onUnload` 清空定时器和 `uni.$off`。

这份排查清单和其它几条 uni-app / Vue 3 工程经验（目录结构、请求封装、分包、发布前自检等）我都整理在自己的开源仓库里了，有需要可以直接翻：https://github.com/MsNan/vue-uniapp-skills

</div>
