---
title: '用一套纯函数同时导出 Cursor rules、Claude skills 和 Codex/Trae 技能文件，顺手加上数据校验'
date: 2026-12-30
category: 前端
tags: [JavaScript, Node.js, Cursor, Claude, 前端工程化]
description: '用浏览器和 Node 共用的纯函数实现 Cursor rules、Claude skills、Codex 和 Trae 技能文件的统一路径映射导出、frontmatter 解析与 CI 数据校验。'
---

<div v-pre>

最近在整理一批前端和工程化的 AI 提示词与技能文件，很快遇到了一个现实问题：不同 AI 编程工具约定的目录和文件格式不太一样。

- Cursor 的规则文件放在 `.cursor/rules/<slug>.mdc`，头部 frontmatter 需要 `description` 以及 `globs` 或 `alwaysApply: true`
- Claude Code 的技能放在 `.claude/skills/<name>/SKILL.md`，frontmatter 需要小写连字符格式的 `name` 和 `description`
- Codex 认的是 `.agents/skills/<name>/SKILL.md`
- Trae 认的是 `.trae/skills/<name>/SKILL.md`

如果每种工具都手动维护一份文件，改一条规则要同步四个地方，很容易漏改或者写错 frontmatter。后来把数据源收敛成一份结构化 JS 数据，用两个轻量的纯 JS 模块解决了两件事：**多工具路径映射导出**和**提交前数据校验**，而且导出逻辑直接做成了浏览器端和 Node 脚本共用。

下面记录一下这套实现里比较实用的几个细节。

## 一、浏览器和 Node 共用的纯函数模块（`src/files.js`）

需求上有两个消费场景：

1. 前端网页详情页需要显示「下载为对应工具文件」「填充 `{{变量}}` 占位」「生成分享链接」
2. Node CLI 脚本（`scripts/export.js`、`scripts/check.js`）需要批量导出目录结构，并在 CI 里做全量校验

为了避免前后端各写一套解析逻辑，把文件映射、frontmatter 解析和变量替换都写成不依赖 `fs` 或 DOM 的纯函数。

### 1. 轻量 frontmatter 解析

这里不需要引入重型 YAML 解析器，规则和技能文件只用到单行 `key: value`，十几行正则就够用：

```js
export function parseFrontmatter(text) {
  const m = text.match(/^---\n([\s\S]*?)\n---\n/)
  if (!m) return null
  const data = {}
  for (const line of m[1].split('\n')) {
    const kv = line.match(/^([\w-]+):\s*(.*)$/)
    if (kv) data[kv[1]] = kv[2].replace(/^"(.*)"$/, '$1')
  }
  return data
}
```

### 2. 按工具映射导出路径

用 `fileFor(p, tool)` 统一决定某条记录在目标工具下应该落到哪个路径：

```js
export const EXPORT_TOOLS = ['rules', 'skills', 'codex', 'trae']

export function fileFor(p, tool) {
  if (p.cat === 'Cursor rules') {
    if (tool && tool !== 'rules') return null
    const slug = p.id.replace(/^rule-/, '')
    return { path: `.cursor/rules/${slug}.mdc`, filename: `${slug}.mdc` }
  }
  if (p.cat === 'Claude skills') {
    if (tool === 'rules') return null
    const name = parseFrontmatter(p.prompt)?.name
    if (!name) return null
    if (!tool || tool === 'skills') return { path: `.claude/skills/${name}/SKILL.md`, filename: 'SKILL.md' }
    if (tool === 'codex') return { path: `.agents/skills/${name}/SKILL.md`, filename: 'SKILL.md' }
    if (tool === 'trae') return { path: `.trae/skills/${name}/SKILL.md`, filename: 'SKILL.md' }
    return null
  }
  return null
}
```

这样不管是网页端点击下载单个技能，还是命令行按 `--tool codex` / `--tool trae` 批量生成目录，拿到的路径规则完全一致。

### 3. 模板变量替换与残留检查

带占位符的提示词用 `{{变量名}}` 标注，用户没填的变量保留原样，方便继续补充：

```js
export function fillVars(text, values = {}) {
  return text.replace(/{{(.+?)}}/g, (m, k) => (values[k]?.trim() ? values[k] : m))
}

export function leftVars(text) {
  return [...new Set([...text.matchAll(/{{(.+?)}}/g)].map((m) => m[1]))]
}
```

## 二、用 `scripts/check.js` 在 CI 里拦住脏数据

条目多了以后，最容易出现几类低级错误：复制粘贴导致标题或正文重复、`vars` 里声明了变量但正文里拼错了 `{{}}`、两个技能的 frontmatter `name` 撞车导致导出互相覆盖。

写了一个不依赖第三方校验库的 `validate()` 函数，直接跑在 `npm test` 和 GitHub Actions 里。其中有几个校验点挺好用：

### 1. 用 Unicode 属性正则做标题模糊去重

中文标题经常出现「Vue 3 组件」「vue3组件！」这种只差空格、大小写或中英文标点的重复条目。用 ES 的 Unicode 属性转义 `\p{P}`（标点）和 `\p{S}`（符号）配合 `u` 标志，一行就能归一化：

```js
export const normTitle = (s) =>
  s.trim().toLowerCase().replace(/[\s\p{P}\p{S}]/gu, '')

const normBody = (s) => s.trim().replace(/\s+/g, ' ')
```

### 2. 变量声明与正文占位双向核对

光检查「声明了没用」不够，还要反向检查「正文写了 `{{foo}}` 但 `vars` 没声明」：

```js
const vars = p.vars || []
const used = [...new Set([...(p.prompt || '').matchAll(/{{(.+?)}}/g)].map((m) => m[1]))]
const miss = vars.filter((v) => !used.includes(v))
const extra = used.filter((u) => !vars.includes(u))
if (miss.length) err.push('vars 未在 prompt 中使用：' + miss)
if (extra.length) err.push('prompt 中的变量未声明：' + extra)
```

### 3. 规则/技能的 frontmatter 与导出路径冲突检测

针对 `Cursor rules` 和 `Claude skills` 两类文件型条目，额外校验必需字段和最终导出路径是否撞车：

```js
if (p.cat === 'Cursor rules' || p.cat === 'Claude skills') {
  const fm = parseFrontmatter(p.prompt || '')
  if (!fm) err.push('缺少开头的 --- frontmatter ---')
  else {
    if (!fm.description) err.push('frontmatter 缺少 description')
    if (p.cat === 'Claude skills' && !/^[a-z0-9-]+$/.test(fm.name || '')) {
      err.push('skill 的 name 必须是小写字母、数字、-')
    }
    if (p.cat === 'Cursor rules' && !fm.globs && fm.alwaysApply !== 'true') {
      err.push('rule 需要 globs，或者 alwaysApply: true')
    }
  }
  if (p.cat === 'Cursor rules' && !p.id.startsWith('rule-')) {
    err.push('Cursor rules 的 id 需以 rule- 开头（决定导出的文件名）')
  }
  const f = fm && fileFor(p)
  if (f) {
    if (paths.has(f.path)) err.push('导出路径重复 ' + f.path)
    paths.add(f.path)
  }
}
```

脚本末尾用 `realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))` 判断是否是直接执行，这样 `validate()` 既可以被命令行调用返回非零退出码，也能被 `node --test` 直接 `import` 写单元测试。

## 三、顺手补一个剪贴板降级（`src/copy.js`）

在纯静态页里做「一键复制提示词」，`navigator.clipboard.writeText` 在非 HTTPS 本地预览或某些内置 WebView 下会抛错，加一个隐藏 `textarea` 的兜底最稳：

```js
export async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text)
    return true
  } catch {
    const ta = document.createElement('textarea')
    ta.value = text
    ta.style.position = 'fixed'
    ta.style.opacity = '0'
    document.body.appendChild(ta)
    ta.select()
    let ok = false
    try {
      ok = document.execCommand('copy')
    } catch {}
    ta.remove()
    return ok
  }
}
```

## 小结

把「数据规范」和「多工具导出路径」抽成纯函数后，后面再适配新的 AI 编程工具基本只要在 `fileFor()` 里多加两行映射，前端下载和 CLI 导出就一起生效了；CI 里加上双向变量核对和路径撞车检测，也能放心接受 PR。

完整代码和在线浏览地址放在这里，有类似多工具同步需求的可以参考：https://msnan.github.io/prompt-hub-cn/

</div>
