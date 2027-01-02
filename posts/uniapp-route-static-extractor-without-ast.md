---
title: '不引 Babel 和 AST，用纯 Node.js 静态提取 uni-app 与小程序的页面注册表和路由跳转'
date: 2027-01-02
category: 前端工程化
tags: [uni-app, 微信小程序, Node.js, 静态分析, JavaScript]
description: '拆解 uniapp-route-check 如何不依赖 Babel/AST，用纯 Node.js 解析 pages.json/app.json、按花括号深度提取顶层 url 并扫描模板 navigator 标签。'
---

<div v-pre>

做 uni-app 和微信小程序项目时，路由跳转写错是最让人头疼的低级 bug 之一：`uni.navigateTo` 跳到了 `tabBar` 页、`switchTab` 后面拼了 `?id=1`、或者 `<navigator url="/pages/detail/index.vue">` 顺手多写了 `.vue` 后缀。这些写法在 H5 往往能正常跳，直到编进微信小程序真机才静默失败。

后来我写了一个零依赖的静态自查 CLI（`uniapp-route-check`），想在提审前和 CI 里跑一遍，直接把这类路由问题拦下来。

写这个工具时我刻意没有引 `@babel/parser` 和 `@vue/compiler-sfc`：一方面零依赖启动快，几十毫秒扫完一个中型项目；另一方面项目里同时有 `uni-app`（`pages.json` + `.vue`）和原生小程序（`app.json` + `.wxml`），手写一套轻量词法扫描器其实比配一堆解析器更可控。

这篇文章记录一下**不靠 AST 解析器**，纯 Node.js 是怎么把页面注册表和路由跳转提取准确的，以及中途踩掉的几个正则陷阱。

---

## 一、解析页面注册表：兼容 JSONC、`subPackages` 大小写和路径归一化

第一步是读出项目里合法的页面集合 `pages` 和 `tabBar` 集合。在 `lib/pages.js` 里，先后探测四个常见路径：

```js
const CANDIDATES = [
  ['pages.json', 'uni-app'],
  [path.join('src', 'pages.json'), 'uni-app'],
  ['app.json', 'miniprogram'],
  [path.join('src', 'app.json'), 'miniprogram'],
]
```

这里有三个很容易被忽略的工程细节：

1. **`pages.json` 里经常带注释和尾逗号**，直接 `JSON.parse` 会报错，所以必须先过一遍 JSONC 解析（去单行/多行注释、去对象和数组尾逗号，同时保留字符串字面量里的 `//`）；
2. **分包字段大小写混用**：uni-app 文档里常写 `subPackages`，微信小程序 `app.json` 里则是全小写 `subpackages`，实际项目里两种写法甚至可能同时出现，直接合并读取最稳妥：
   ```js
   const packs = []
     .concat(Array.isArray(data.subPackages) ? data.subPackages : [])
     .concat(Array.isArray(data.subpackages) ? data.subpackages : [])
   for (const pack of packs) {
     if (!pack || typeof pack !== 'object') continue
     const root = normalizePagePath(pack.root || '')
     const packPages = Array.isArray(pack.pages) ? pack.pages : []
     for (const item of packPages) {
       const rel = normalizePagePath(pageEntryPath(item))
       if (!rel) continue
       pages.add(root ? `${root}/${rel}` : rel)
     }
   }
   ```
3. **路径归一化**：`pages.json` 里写的通常是 `pages/index/index`，而代码里跳的时候可能是 `/pages/index/index?from=home#top`，Windows 下还可能混进反斜杠。统一去掉 query、hash、前后斜杠、重复斜杠和扩展名，再放进 `Set` 里做精确比对：
   ```js
   function normalizePagePath(p) {
     if (p == null) return ''
     let s = String(p).trim().replace(/\\/g, '/')
     s = s.replace(/\?.*$/, '').replace(/#.*$/, '')
     s = s.replace(/\.(vue|nvue|uvue|js|ts)$/i, '')
     s = s.replace(/\/+/g, '/')
     if (s.startsWith('/')) s = s.slice(1)
     if (s.endsWith('/')) s = s.slice(0, -1)
     return s
   }
   ```

---

## 二、为什么不能直接用一段正则抽 `uni.navigateTo({ url: ... })`

第一版我确实图省事写了类似 ``/uni\.navigateTo\s*\(\{[\s\S]*?url\s*:\s*['"`]([^'"`]+)/`` 的正则，结果在真实业务代码里连着翻车三次：

1. **嵌套回调里也有 `url:`**：比如 `uni.navigateTo({ success() { uni.request({ url: 'https://...' }) }, url: '/pages/a/index' })`，非贪婪正则直接把 `uni.request` 里的接口地址当成了跳转页面；
2. **模板字符串里嵌了表达式**：比如 ``url: `/pages/detail/index?item=${encodeURIComponent(JSON.stringify(row))}` ``，正则碰到里面的引号或括号直接截断；
3. **字符串内部含 `}` 或 `)`**，或者 `url` 是一个拼接表达式 `'/pages/detail/index?id=' + id`。

所以在 `lib/extract.js` 里，我改成了**正则只负责定位入口，参数对象用带深度计数的字符扫描器来读**。

---

## 三、用 `depth === 1` 精确抓顶层 `url:`，跳过字符串字面量

定位到 `(?:uni|wx).(navigateTo|redirectTo|reLaunch|switchTab)(` 的左括号后，`parseObjectUrl` 从 `{` 开始逐字符往前扫：

- 遇到单引号、双引号或反引号，调用 `readQuoted` 一口气把整个字符串字面量（含转义字符 `\`）跳过去，字符串里的 `{`、`}` 绝不参与花括号计数；
- 遇到 `{` 让 `depth++`，遇到 `}` 让 `depth--`；
- **只在 `depth === 1`（也就是对象最外层）** 匹配 `^url\s*:`，并且确认前面不是标识符字符（避免误把 `base_url:` 认成 `url:`）。

```js
function parseObjectUrl(text, openParen) {
  let i = skipSpace(text, openParen + 1)
  if (text[i] !== '{') return { static: false, index: openParen }
  i++
  let depth = 1
  while (i < text.length && depth > 0) {
    const c = text[i]
    if (c === "'" || c === '"' || c === '`') {
      const lit = readQuoted(text, i)
      if (!lit) break
      i = lit.end
      continue
    }
    if (c === '{') { depth++; i++; continue }
    if (c === '}') { depth--; i++; continue }
    if (depth === 1) {
      const key = text.slice(i).match(/^url\s*:/)
      if (key) {
        const before = i === 0 ? '' : text[i - 1]
        if (!before || /[^A-Za-z0-9_$]/.test(before)) {
          return parseUrlValue(text, i + key[0].length)
        }
      }
    }
    i++
  }
  return { static: false, index: openParen }
}
```

这样做之后，哪怕 `success` / `fail` 回调里套了三层对象、里面全是 `url:`，扫描器也能稳稳只拿到跳转对象的顶层 `url`。

---

## 四、顺手把“未编码的 `JSON.stringify` 参数”也扫出来

微信小程序传对象参数时，不少人会直接写：

```js
uni.navigateTo({
  url: `/pages/order/detail?data=${JSON.stringify(order)}`
})
```

一旦 `order` 里有 `&`、`=`、`#` 或 `%`，目标页 `onLoad(options)` 收到的 JSON 就会被截断，`JSON.parse` 直接崩掉。

因为扫描器已经把 `query` 部分的表达式抽出来了，配合一个带字符串跳过逻辑的括号配对函数 `findMatchingParen`，只需要 20 行就能判断每个 `JSON.stringify(` 是不是被外层的 `encodeURIComponent(` 包住：

```js
function wrappedByFn(expr, idx, fn) {
  const re = new RegExp('\\b' + fn + '\\s*\\(', 'g')
  let m
  while ((m = re.exec(expr))) {
    const open = m.index + m[0].length - 1
    if (open >= idx) continue
    const close = findMatchingParen(expr, open)
    if (close !== -1 && idx < close) return true
  }
  return false
}

function hasUnencodedJsonStringify(expr) {
  if (!expr) return false
  const re = /\bJSON\.stringify\s*\(/g
  let m
  while ((m = re.exec(expr))) {
    if (!wrappedByFn(expr, m.index, 'encodeURIComponent')) return true
  }
  return false
}
```

如果 `JSON.stringify` 落在任意一对 `encodeURIComponent(...)` 区间之外，就直接报出来；同时还会检查静态 query 里是不是混进了未编码的空白字符。

---

## 五、模板里的 `<navigator>` 标签：别被属性值里的 `>` 截断

Vue 单文件组件里，先用 `vueSections` 切出 `<template>` 和 `<script>` 区间并记下各自在原文里的字符偏移 `offset`（这样报错行号依然精确对应原始 `.vue` 文件）。

扫描 `<template>` 里的 `<navigator ...>` 时，不能用 `/<navigator[^>]*>/`，因为动态绑定属性里经常有比较运算符，比如 `:open-type="count > 0 ? 'switchTab' : 'navigate'"`，普通正则碰到 `>` 就会提前闭合标签。

正确做法同样是复用 `readQuoted`：碰到引号就整段跳过，直到引号外遇到 `>` 才算标签结束；然后再解析属性，把静态 `url="..."` 和动态 `:url="..."` / `v-bind:url="..."`，以及 `open-type` / `openType` 都统一映射到和 JS API 一致的结构上：

```js
function parseTagAttrs(tag) {
  const attrs = {}
  const re =
    /(?:v-bind:|:)([A-Za-z0-9_-]+)\s*=\s*(["'])([\s\S]*?)\2|([A-Za-z0-9_-]+)\s*=\s*(["'])([\s\S]*?)\5/g
  let m
  while ((m = re.exec(tag))) {
    if (m[1]) attrs[m[1]] = { bound: true, raw: m[3] }
    else attrs[m[4]] = { bound: false, raw: m[6] }
  }
  return attrs
}
```

这样不管是 JS 里的 `uni.navigateTo`，还是模板里的 `<navigator url="/pages/detail/index.vue" open-type="navigate">`，到了规则层 `rules.js` 看到的都是同一份标准化的跳转记录，所有校验规则（未注册页面、tabBar 误用、多余 `.vue` 后缀、`https://` 外链误用）只需写一遍。

---

## 小结

很多时候我们写工程自查脚本，一上来就想引全家桶 AST 解析器，结果光处理 Vue 2/3、TS、JSX、小程序 WXML 各种语法变体就维护成本飙升。如果目标很聚焦（比如只关心页面注册和路由跳转），把**“正则找入口 + 有限深度词法扫描器跳过字符串和括号”**结合起来，几百行纯 JS 就能做到零依赖、低误报、行号精确。

这套提取器和规则库已经开源，有需要的可以直接拿去接进自己的 CI：https://github.com/MsNan/uniapp-route-check

</div>
