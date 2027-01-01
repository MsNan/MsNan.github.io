---
title: '用零依赖 Node.js 写一个 uni-app 安全自查工具：去注释保行号、JSONC 解析与密钥/明文 HTTP 分级扫描'
date: 2027-01-01
category: 前端工程化
tags: [uni-app, Node.js, 微信小程序, 前端安全, 静态分析]
description: '拆解 uniapp-sec-check 的零依赖 Node.js 实现：去注释保行号、JSONC 解析 manifest.json、占位符过滤与明文 HTTP 分级扫描。'
---

<div v-pre>

每次 uni-app 项目临近发版，最容易出事故的往往不是业务代码本身，而是联调阶段留下的「边角料」：忘删的测试 `AppSecret`、顺手提交进仓库的 `.pem` 商户私钥、`request.js` 里残存的 `http://` 地址、或者 `manifest.json` 里关掉的 `urlCheck: false`。

靠人工肉眼 review 很容易漏，拉一套重型 SAST 工具又太重。前阵子我用零依赖纯 Node.js 写了一个面向 uni-app / 微信小程序的本地静态自查工具，踩了不少误报和解析的坑。这篇文章把核心实现拆开讲一遍，代码都可以直接拿去跑。

---

## 一、为什么直接拿正则扫源码会疯狂误报？

最开始写扫描器时，直接 `fs.readFileSync` 读完就上正则，跑两个真实项目就发现根本没法看：

1. **注释里的示例写法全被当成线上风险**：比如注释里写了 `// appSecret: 'xxxxxxxxxxxxxxxx'` 或者 `<!-- http://example.com -->`。
2. **直接把注释删掉会导致行号全错**：如果用 `src.replace(/\/\/.*$/gm, '')` 删掉多行注释里的换行，后面算出来的 `line` 跟编辑器里对不上，排查起来很痛苦。
3. **uni-app 的 `manifest.json` 和 `pages.json` 不是标准 JSON**：HBuilderX 生成的配置允许 `//` 注释、`/* */` 注释，甚至对象末尾多一个逗号，直接 `JSON.parse` 会直接报错。
4. **明文 `http://` 不能一刀切报 error**：SVG 里的 `http://www.w3.org/2000/svg` 是命名空间不是请求；`http://127.0.0.1:3000`、`http://192.168.1.10` 和真正写在 `uni.request` 里的线上 `http://api.xxx.com` 风险级别完全不同。

解决这四个问题，整个扫描器才算真正可用。

---

## 二、去注释保行号：把注释替换成等长空格

核心思路很简单：**不要删除注释字符，而是把注释里除 `\n` 之外的字符全部替换成空格**。这样处理后，原文和去注释后文本的字符总长度、每个 token 的字符索引、每一行的行号都 100% 一致。

同时，字符串字面量（`''`、`""`、`` `` ``）内部如果出现 `http://`，其中的 `//` 绝不能被当成单行注释截断。下面是完整的轻量状态机实现（来自 `lib/strip.js`）：

```javascript
'use strict';

function blank(s) {
  return s.replace(/[^\n]/g, ' ');
}

function stripJsComments(src) {
  let out = '';
  let i = 0;
  const n = src.length;
  while (i < n) {
    const c = src[i];
    const d = src[i + 1];
    if (c === '/' && d === '/') {
      let j = src.indexOf('\n', i);
      if (j === -1) j = n;
      out += blank(src.slice(i, j));
      i = j;
    } else if (c === '/' && d === '*') {
      let j = src.indexOf('*/', i + 2);
      j = j === -1 ? n : j + 2;
      out += blank(src.slice(i, j));
      i = j;
    } else if (c === '"' || c === "'" || c === '`') {
      let j = i + 1;
      while (j < n && src[j] !== c) {
        if (src[j] === '\\') j++;
        else if (src[j] === '\n' && c !== '`') break;
        j++;
      }
      out += src.slice(i, j + 1);
      i = j + 1;
    } else {
      out += c;
      i++;
    }
  }
  return out;
}

function stripHtmlComments(src) {
  return src.replace(/<!--[\s\S]*?-->/g, blank);
}

// .vue / .nvue：<script> 内按 JS 去注释，其余区域只去 HTML 注释
function stripVueComments(src) {
  const re = /(<script\b[^>]*>)([\s\S]*?)(<\/script>)/gi;
  let out = '';
  let last = 0;
  let m;
  while ((m = re.exec(src))) {
    out += stripHtmlComments(src.slice(last, m.index));
    out += m[1] + stripJsComments(m[2]) + m[3];
    last = m.index + m[0].length;
  }
  out += stripHtmlComments(src.slice(last));
  return out;
}
```

对于 `.vue` / `.nvue` 文件，不能整篇跑 `stripJsComments`，因为模板区的文本里可能出现单引号（比如英文缩写 `don't`），直接当 JS 字符串扫会把半个模板吞掉。分段只对 `<script>` 块走 JS 去注释，其余区域只处理 `<!-- ... -->`，稳得多。

---

## 三、零依赖解析 JSONC：应对 `manifest.json` 的注释与尾逗号

uni-app 的 `manifest.json` 和 `pages.json` 往往带 UTF-8 BOM、注释以及尾逗号。借助上面的 `stripJsComments`，再补一个「跳过字符串内容、移除 `}` 或 `]` 前多余逗号」的循环，几十行就能搞定 JSONC 解析：

```javascript
function parseJsonc(text) {
  let s = text.replace(/^\uFEFF/, '');
  s = stripJsComments(s);
  let out = '';
  let inStr = false;
  for (let i = 0; i < s.length; i++) {
    const c = s[i];
    if (inStr) {
      out += c;
      if (c === '\\') { out += s[i + 1] || ''; i++; }
      else if (c === '"') inStr = false;
      continue;
    }
    if (c === '"') { inStr = true; out += c; continue; }
    if (c === ',') {
      let j = i + 1;
      while (j < s.length && /\s/.test(s[j])) j++;
      if (s[j] === '}' || s[j] === ']') continue;
    }
    out += c;
  }
  return JSON.parse(out);
}
```

有了它，就可以直接对 `manifest.json` 的 `mp-weixin` 节点做确定性校验：

- `mp-weixin.setting.urlCheck === false`：报 warn，提醒开发者工具关闭域名校验时本地正常，手机关调试后会请求失败。
- `mp-weixin.permission[scope].desc`：缺失报 error；超过 30 个字符（用 `[...desc].length` 按 Unicode 码点计数，避免 emoji 算错）报 warn。
- `mp-weixin.requiredPrivateInfos`：和全项目扫描出来的 `uni.getLocation` / `wx.chooseLocation` 等接口调用记录做交叉比对，声明了不支持的值或者漏声明都能直接定位。

---

## 四、目录剪枝、占位符过滤与明文 HTTP 分级

扫源码时还有三个工程细节非常影响体验：

### 1. 默认跳过构建产物与第三方目录
`node_modules`、`unpackage`、`dist`、`.git`、`.hbuilderx`、`uni_modules` 默认剪枝（`uni_modules` 提供 `--include-uni-modules` 按需开启），单文件超过 1MB 直接跳过，防止压缩包或超大字典文件拖慢扫描。

### 2. 密钥扫描要过滤占位符并脱敏输出
很多项目的 `.env.example` 或配置模板会写 `APP_SECRET=your_app_secret_here`。扫描命中后先过一遍 `isPlaceholder`，确认是真值再报警，并且报告里只打印前 4 位加长度，避免 CI 日志反手把密钥泄露出去：

```javascript
function mask(v) {
  if (v.length <= 6) return '***';
  return v.slice(0, 4) + '***' + `（${v.length} 位）`;
}

function isPlaceholder(v) {
  const s = v.trim();
  return (
    /^(x+|\*+|0+|-+|\.+)$/i.test(s) ||
    /^(your|you_|<|\$\{|\{\{|process\.env|import\.meta)/i.test(s) ||
    /^(changeme|placeholder|todo|null|undefined|none|填写|请填写|你的)/i.test(s)
  );
}
```

同时支持逐行豁免：在当前行或上一行注释里写上 `sec-check-ignore`，`ignoredLines(raw)` 会把 `i + 1` 和 `i + 2` 两行记进 Set，方便处理合法的特殊情况。

### 3. 明文 `http://` / `ws://` 按宿主与上下文分级
在 `NET001` 规则里，命中 `http://` 或 `ws://` 后按 host 分类：

```javascript
if (kind === 'xmlns') continue; // 忽略 w3.org 等 XML 命名空间
if (kind === 'loopback') {
  add('NET001', 'warn', rel, line, `${m[0]} 是本机地址：小程序服务器域名不能用 localhost / 本机 IP`);
} else if (kind === 'lan') {
  add('NET001', 'info', rel, line, `${m[0]} 是局域网地址：只适合联调，正式版请换成 ${want}`);
} else {
  const sev = REQUEST_CONTEXT.test(lineText) ? 'error' : 'warn';
  add('NET001', sev, rel, line, `${m[0]}：小程序网络请求只支持 https / wss`);
}
```

把 `uni.request` / `baseURL` / `url:` 这类明显处于请求上下文里的外网 `http://` 判为 `error`，把普通展示文本里的链接降级为 `warn`，噪声一下就降下来了。

---

## 五、小结

写这种发版前自查脚本，核心不是把规则堆到几百条，而是把**高频真问题**（`AppSecret`、支付私钥、`.pem` 证书、明文 HTTP、`setEnableDebug({ enableDebug: true })`、`vConsole`、`manifest.json` 配置）扫准，同时把**误报率压到足够低**，团队才愿意把它放进发版前必跑的命令里。

完整代码与测试用例放在开源仓库里，感兴趣可以直接看源码或按自己团队规范加规则：
https://github.com/MsNan/uniapp-sec-check

—— 涛哥

</div>
