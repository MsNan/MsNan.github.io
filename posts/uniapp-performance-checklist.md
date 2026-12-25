---
title: 'uni-app 微信小程序页面卡顿、列表掉帧怎么查？从 setData 体积、shallowRef 到 IntersectionObserver 的实操排查清单'
date: 2026-12-25
category: 前端
tags: [uni-app, 微信小程序, 前端, Vue, 性能优化]
description: '基于 vue-uniapp-skills uniapp-performance 整理 uni-app 微信小程序常见卡顿排查清单：数据裁剪与 shallowRef、长列表虚拟滚动、图片懒加载与 CDN 裁图、首屏并行请求、IntersectionObserver 与卸载清理。'
---

<div v-pre>

做 uni-app 微信小程序项目，很多页面在开发工具里看着挺顺，一上真机尤其是中低端安卓机，马上开始掉帧、滑动发粘、点一下列表半秒没反应。

我自己接手老项目做性能排查时，发现八成卡顿都不是“框架不行”，而是渲染层通信数据太大、长列表没控住节点数、或者滚动监听写得太重。下面按排查优先级，整理一套平时做 uni-app / Vue 3 小程序性能优化时直接照着查的清单。

## 1. 先查数据量：别把接口原始大对象全塞进响应式

小程序是逻辑层和视图层分离的架构，页面响应式数据一变，底层就要做 diff 并通过 `setData` 跨线程传给视图层。一次传几百 KB 的 JSON，主线程序列化加反序列化就能直接把帧率打穿。

最常见的问题有两个：

- 列表接口每条返回二三十个字段（详情富文本、日志数组、嵌套配置全在里面），结果模板里只渲染了 `id`、`title`、`cover`、`price` 四个字段，却直接把整包 `res.data.list` 赋给了 `ref([])`。
- 纯展示型的大数组、地图点位、静态配置表也用 `ref` 或 `reactive` 做深度代理，既占内存又拖慢 diff。

改动很直接：接口回来先做字段裁剪，纯展示大数组改用 `shallowRef` 或 `markRaw`：

```ts
import { shallowRef, markRaw } from 'vue'

interface GoodsCard {
  id: number
  title: string
  cover: string
  price: string
}

const list = shallowRef<GoodsCard[]>([])

function onLoaded(rawList: any[]) {
  const slim = rawList.map((item) =>
    markRaw({
      id: item.id,
      title: item.title,
      cover: item.cover,
      price: item.price,
    })
  )
  // shallowRef 需要整体替换引用触发更新
  list.value = [...list.value, ...slim]
}
```

只保留模板真正用到的字段，很多列表页光这一步就能把单次通信体积压掉一半以上。

## 2. 长列表：分页打底，超过几百条上虚拟列表

列表页千万别图省事一次拉几百条全渲染出来。基础做法是分页加 `onReachBottom`，每页 10~20 条，并且 `:key` 必须用稳定的业务 `id`，不要用 `index`（否则头部插入或删条目时会导致整列节点错位复用）。

如果业务确实需要在一个页面里一直往下刷几百甚至上千条数据，普通分页累积到后面依然会因为 DOM / WXML 节点过多而卡死，这时就要换思路：

- 直接用成熟方案（比如 `z-paging` 的虚拟列表模式），只渲染可视区附近的一屏多数据；
- 或者按页做二维数组分组渲染，避免每次 `push` 都把整条几百项的大数组重新传一遍。

## 3. 图片：lazy-load + 明确宽高 + CDN 裁图

商品流、资讯流卡顿和页面抖动，图片占了很大一块。三件事尽量一起配齐：

1. `<image>` 开启 `lazy-load`，没滚到视口附近的图先不解码；
2. 明确写死宽高（或者固定宽高比容器），避免图片加载完把下面的布局撑开引起重排；
3. 列表缩略图走 CDN 压缩参数，按实际展示宽度裁图并转 `webp`。一张 300px 宽的卡片硬加载 2000px 原图，解码内存直接翻几十倍，安卓低端机甚至会闪退。

## 4. 首屏优化：并行请求，非关键内容往后放

用户体感上的“白屏久”，通常不是代码执行慢，而是请求串行了。

- 首屏必须展示的几个独立接口（比如 banner、分类、推荐列表），用 `Promise.all` 并行发，不要在 `onLoad` 里写一串 `await` 一个等一个；
- 弹窗广告、角标统计、埋点初始化这类不影响首屏渲染的逻辑，挪到 `onReady` 之后再跑；
- 配合骨架屏先顶住布局，再结合 `subPackages` 分包与 `preloadRule` 预下载，把主包启动耗时压下来。

## 5. 频繁事件：少写重逻辑的 onPageScroll，优先用 IntersectionObserver

很多人做“滚动吸顶”或“卡片曝光统计”时，习惯在 `onPageScroll` 里频繁调 `createSelectorQuery` 量节点位置。滚动一秒触发几十次，跨线程查询直接把滑动拖成 PPT。

- `scroll`、`input` 这类高频事件，业务允许的话一定做节流或防抖；
- 只需要知道某个元素“是不是进入/离开视口”时，优先用 `uni.createIntersectionObserver(this)`，由视图层直接通知，开销小得多：

```ts
const observer = uni.createIntersectionObserver(instance?.proxy)
observer.relativeToViewport({ bottom: 50 }).observe('.sticky-anchor', (res) => {
  isSticky.value = res.intersectionRatio === 0
})
```

页面卸载记得调 `observer.disconnect()`。

## 6. 模板计算与显隐切换

- 不要在模板里直接调用函数做过滤或格式化（例如 `{{ formatList(items) }}`），页面任何无关状态变化都会重新跑一遍函数；改用 `computed` 利用缓存；
- 频繁切换显隐的筛选面板、Tab 内容区用 `v-show`，避免反复销毁重建组件树；很少打开的复杂弹窗用 `v-if`，减少初始节点数。

## 7. 内存泄漏：离开页面把订阅和定时器清干净

单页用久了越来越卡，或者切换几次页面后事件被触发两三遍，大多是卸载清理漏了：

- `setInterval` / `setTimeout` 在 `onUnload` 里清理；
- `uni.$on` 注册的全局事件，必须配对写 `uni.$off`；
- WebSocket 连接、音视频播放器和前面提到的 `IntersectionObserver`，离开页面时按需关闭或断开。

如果是 App 端遇到复杂动画或高频图表，普通 WebView 渲染吃力时，可以考虑用 `nvue` 或 `renderjs` 把计算放到视图层处理，同时别让启动页接口阻塞进首页。

## 8. 怎么量化验证，别靠“感觉变快了”

改完之后一定要看数据：

- 微信小程序端直接用微信开发者工具的 **Audits（体验评分）** 和 **Performance** 面板，重点看单次 `setData` 数据量、耗时以及首屏渲染时间；
- H5 端直接跑 **Lighthouse**，对比 LCP、CLS 和脚本执行时间。

上面这套排查项我也整理进了自己维护的 `vue-uniapp-skills` 里的 `uniapp-performance` 规则，平时写代码或让 AI 帮忙查卡顿时可以直接对照着过一遍：

https://github.com/MsNan/vue-uniapp-skills

</div>
