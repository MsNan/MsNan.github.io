---
title: '纯前端把长篇 Markdown 切成 3:4 图文卡片：字重估算、不拆代码块分页、溢出检测与富文本剪贴板降级'
date: 2027-01-02
category: 前端工程化
tags: [JavaScript, Vue, Markdown, 前端, 剪贴板]
description: '拆解 md-multi-format 在浏览器本地将长 Markdown 切分为 3:4 图文卡片、DOM 溢出检测、1080px 高清 PNG 导出与富文本剪贴板降级实现。'
---

<div v-pre>

做多平台内容排版工具的时候，公众号和知乎的 Markdown 转富文本其实还好处理，真正让我返工最多的，反而是把同一篇长 Markdown 在纯浏览器里切成 3:4 的图文卡片并导出高清 PNG，顺带还要支持一键复制富文本到各大编辑器。

一开始图省事，我按固定字数（比如每 300 字）切一页，结果第一篇技术文章一跑就全乱了：围栏代码块从中间被腰斩，上半截在第一张卡片、下半截掉到第二张；三级标题孤零零挂在卡片最底行；带图或者带表格的段落直接把卡片撑爆，底部页码盖住正文。

后来把这套逻辑重构成 `src/core/cards.js`、`src/components/XhsCards.vue` 和 `src/clipboard.js` 三个小模块，纯前端离线跑，没有后端渲染服务，实际用下来稳定很多。下面把几个关键实现和踩过的坑拆开记录一下。

---

## 一、先按“块”拆 Markdown，而不是按字符切

按字符或按行硬切，最大的问题是不懂 Markdown 的结构边界。代码块一旦被拆开，后面的 ``` 围栏就会把整篇后续内容都吞成代码。

在 `cards.js` 里，第一步先用一个极简状态机把原文拆成原子块（`blocks`），规则只有四条：

1. 遇到 ``` 或 ~~~ 切换 `inCode` 状态，代码块内部无论有多少空行都不切分，直到闭合围栏才 `flush`；
2. 识别手动分页符 `<!-- card -->` 或单独一行 `===`，插入一个特殊哨兵 `\u0000BREAK`；
3. 普通空行触发 `flush`，把连续文本聚成一段；
4. `#` 到 `######` 标题行独立成块，避免和上一段粘在一起。

```js
export const CARD_BREAK = /^\s*(<!--\s*card\s*-->|===)\s*$/

function blocks(md) {
  const lines = md.replace(/\r\n?/g, '\n').split('\n')
  const out = []; let cur = []; let inCode = false
  const flush = () => { if (cur.join('').trim()) out.push(cur.join('\n')); cur = [] }
  for (const l of lines) {
    if (/^\s*(```|~~~)/.test(l)) {
      inCode = !inCode
      cur.push(l)
      if (!inCode) flush()
      continue
    }
    if (inCode) { cur.push(l); continue }
    if (CARD_BREAK.test(l)) { flush(); out.push('\u0000BREAK'); continue }
    if (l.trim() === '') { flush(); continue }
    if (/^#{1,6}\s/.test(l)) { flush(); out.push(l); continue }
    cur.push(l)
  }
  flush()
  return out
}
```

这里有个容易忽略的小细节：先 `replace(/\r\n?/g, '\n')` 统一换行符，再在入口处把 YAML Frontmatter（`^---\n[\s\S]*?\n---\n?`）剥掉，否则很多博客原文带 `title / date` 头部，第一张卡片会直接变成配置文本。

---

## 二、用“视觉字重”估算分页，比纯字数靠谱得多

拆出原子块之后，下一个问题是一张 3:4 卡片到底能装多少块。

技术文章里，10 行代码可能只有 180 个字符，但在卡片里占的高度比 260 字的纯文本还高；一张插图 Markdown 源码只有 30 个字符，渲染出来却占掉大半张卡片。

所以我给每个块算一个 `weight(b)`（视觉重量），用它和单页预算 `maxWeight = 260` 做装箱：

```js
/** 估算一个块的“重量”（以字数计；代码、图片、标题更占空间） */
export function weight(b) {
  if (/^\s*(```|~~~)/.test(b)) return b.split('\n').length * 22
  if (/!\[[^\]]*\]\([^)]+\)/.test(b)) return 220
  if (/^#{1,2}\s/.test(b)) return 40
  return b.replace(/\s/g, '').length + b.split('\n').length * 8
}
```

分页函数 `splitCards` 里同时兼容了自动分页和手动分页两种模式：

- 如果原文里出现了任意 `<!-- card -->` 或 `===`，直接切到**手动模式**（`manual = true`），完全尊重作者的分页点，不再自动插页；
- 否则走**自动模式**：
  - 第一个一级标题 `#` 自动抽出来当封面页（`cover`），不占用正文卡片；
  - 遇到二级标题 `##` 且当前卡片已有内容时，主动换新页，避免小节标题挂在上一页末尾；
  - 当前累计重量 `w + bw > maxWeight` 时换页，但单个超大块不会被强行截断。

```js
export function splitCards(markdown, { maxWeight = 260, coverFromH1 = true } = {}) {
  const bs = blocks(markdown.replace(/^---\n[\s\S]*?\n---\n?/, ''))
  const manual = bs.includes('\u0000BREAK')
  const cards = []; let cur = []; let w = 0
  const push = () => { if (cur.length) cards.push(cur.join('\n\n')); cur = []; w = 0 }
  let cover = null
  for (const b of bs) {
    if (b === '\u0000BREAK') { push(); continue }
    if (coverFromH1 && !cover && !cards.length && !cur.length && /^#\s/.test(b)) {
      cover = b.replace(/^#\s+/, '')
      continue
    }
    if (!manual) {
      const bw = weight(b)
      if (/^##\s/.test(b) && cur.length) push()
      else if (cur.length && w + bw > maxWeight) push()
      w += bw
    }
    cur.push(b)
  }
  push()
  return { cover, cards }
}
```

---

## 三、估算总有误差：用真实 DOM 的 `scrollHeight` 做溢出兜底

纯字重估算不可能 100% 精准，比如一段英文 URL 触发折行、或者深色卡片主题下表格字体略宽，都可能让内容刚好超出 3:4 容器一点点。

与其在 JS 里把字重公式越写越复杂，不如直接让浏览器自己量。卡片容器用 CSS `aspect-ratio: 3 / 4` 锁定比例，内部 `.content` 设 `height: 100%; overflow: hidden;`，然后在 Vue 的 `watch([pages, S])` 里等 `nextTick()` 渲染完，逐张检查 `scrollHeight > clientHeight + 2`：

```js
const cardEls = ref([]), overflow = ref([])
watch([pages, S], async () => {
  await nextTick()
  overflow.value = cardEls.value.map((el) => {
    const ct = el.querySelector('.content')
    return ct ? ct.scrollHeight > ct.clientHeight + 2 : false
  })
}, { immediate: true })
```

只要某张卡片 `overflow[i]` 为 `true`，就在那张卡片下方亮一条轻提示：「内容超出，建议用 === 手动分页」。这个做法比硬截断体验好很多——90% 的卡片自动分得刚好，剩下 10% 肉眼一眼能定位，插一行 `===` 就解决。

---

## 四、按 1080px 宽度反算 `pixelRatio` 导出高清 PNG + 打包 ZIP

用 `html-to-image` 的 `toPng` 导出卡片时，如果直接传固定 `pixelRatio: 2`，在桌面端（卡片宽 360px）导出来是 720×960，到了窄屏手机（比如 320px 宽）导出来就只剩 640×853，发出去会发糊。

更稳的办法是按目标宽度 1080px 动态反算倍率：

```js
async function render(i) {
  const el = cardEls.value[i]
  return toPng(el, { pixelRatio: 1080 / el.offsetWidth, cacheBust: true })
}
```

无论预览窗口缩到多窄，导出来的 PNG 稳定是 **1080×1440**。多张卡片一键打包下载则用 `JSZip` 把每张 DataURL 去掉 `data:image/png;base64,` 前缀后以 `base64: true` 塞进压缩包，生成 Blob URL 触发下载并在 5 秒后 `URL.revokeObjectURL` 释放内存。

另外两个实战坑：
1. **外链图片跨域**：如果 Markdown 里引用了不带 `Access-Control-Allow-Origin` 的图床，`toPng` 画到 Canvas 会被浏览器安全策略拦掉，必须 `try/catch` 给出明确提示；
2. **暗色卡片主题覆盖内联文字颜色**：如果 `renderInline` 输出的 HTML 已经写了 `color:#2c3e50` 这类内联样式，切到暗夜主题时文字会黑底黑字，需要把那几个默认深灰内联色替换成当前卡片主题的 `S.value.text`。

---

## 五、富文本剪贴板：`ClipboardItem` 优先，选区 `execCommand` 降级

除了导出图片，排版工具最高频的动作是“一键复制富文本”，把带内联样式的 HTML 直接粘贴进公众号或富文本编辑器。

现代浏览器在 HTTPS 或 `localhost` 下支持 `navigator.clipboard.write`，可以同时写入 `text/html` 和 `text/plain` 两个 MIME 类型（粘贴到富文本编辑器走 HTML，粘贴到记事本自动退化为纯文本）。但一旦部署在内网 HTTP、或者被某些浏览器的权限策略拦截，`clipboard.write` 会直接抛异常。

所以在 `src/clipboard.js` 里做了两层兜底：

```js
export async function copyRich(html, plain) {
  try {
    if (window.ClipboardItem && navigator.clipboard?.write) {
      await navigator.clipboard.write([
        new ClipboardItem({
          'text/html': new Blob([html], { type: 'text/html' }),
          'text/plain': new Blob([plain], { type: 'text/plain' }),
        }),
      ])
      return true
    }
  } catch { /* 继续走降级方案 */ }

  const div = document.createElement('div')
  div.innerHTML = html
  Object.assign(div.style, { position: 'fixed', left: '-9999px', top: '0' })
  document.body.appendChild(div)
  const range = document.createRange()
  range.selectNodeContents(div)
  const sel = getSelection()
  sel.removeAllRanges()
  sel.addRange(range)
  let ok = false
  try { ok = document.execCommand('copy') } catch {}
  sel.removeAllRanges()
  div.remove()
  return ok
}
```

注意降级方案里不要给临时 `div` 设 `display: none` 或 `visibility: hidden`，否则部分浏览器里 `execCommand('copy')` 会复制出空内容；用 `position: fixed; left: -9999px` 移出视口、复制完立刻 `removeAllRanges()` 和 `div.remove()` 才不会闪烁也不会污染页面选区。

---

## 小结

把长文切卡、导出高清图和富文本复制全放在浏览器本地跑，其实不需要什么重型框架：一个 50 行的块级状态机加字重估算解决 90% 的分页，`scrollHeight` 溢出检测兜住剩下 10%，`1080 / offsetWidth` 锁死导出分辨率，`ClipboardItem + Range` 兜住剪贴板兼容性。

完整代码整理在开源仓库里，有需要的可以直接拿去改或本地跑：https://github.com/MsNan/md-multi-format

</div>
