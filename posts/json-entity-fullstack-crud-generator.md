---
title: '用一份 JSON 实体描述自动打通全栈 CRUD：Node 生成器、SQLite 自动补列与 uni-app pages.json 首页保序'
date: 2026-12-29
category: 全栈
tags: [Node.js, SQLite, Express, uni-app, 代码生成]
description: '拆解用 JSON 实体描述驱动 Express + SQLite 自动建表、PRAGMA table_info 无损补列、RBAC 权限注入，以及自动生成 uni-app 列表详情页并保持 pages.json 首页顺位的实践。'
---

<div v-pre>

做后台管理系统、毕设或者中小外包项目时，最枯燥的环节就是重复写 CRUD：建一张表、写 5 个 Express 接口、加两条 RBAC 权限、给后台配菜单和表单页，要是还带个 uni-app 用户端，还得再手敲列表页、详情页和 `pages.json` 路由。

之前搭自己的全栈脚手架 `bishe-kit` 时，我干脆写了一个轻量级的 Node 生成器（`scripts/gen-crud.js`）配上一套运行时实体加载器（`server/src/entities.js`）：**用一条命令生成一份 JSON 实体描述文件，后端启动时自动建表/补列/注权限，前端按同一份元数据自动出后台菜单，顺带还能一键生成 uni-app 列表与详情页**。

代码加起来不到两百行，但实际写的时候有 4 个细节特别容易踩坑，这篇文章把完整思路和踩过的坑拆开聊聊。

## 一、为什么用「JSON 实体 + 运行时加载」而不是纯模板代码生成？

传统代码生成器喜欢把 Controller、Service、Router、Vue 页面全部吐成一堆文件。前期确实爽，但只要改一个字段名，或者加一个下拉选项，你就得在五六个文件里同步改，或者覆盖重生成把前面手写的逻辑冲掉。

我的做法是折中一下：

- **后台管理端 + 后端接口**：只生成一份结构化的 `server/src/entities/<name>.json`，后端启动时统一读取并同步数据库表结构、权限和路由，后台前端拉取实体元数据动态渲染表单和表格。
- **uni-app 用户端（可选 `--client`）**：因为 C 端页面样式高度定制，才真正落地成 `list.vue` 和 `detail.vue` 两个源码文件，方便后续直接改 UI。

命令行用起来大概长这样：

```bash
npm run gen -- product 商品 \
  name:string:名称:required:search \
  price:number:价格 \
  cover:image:图片 \
  category:select:分类:options=数码|服装 \
  --public --client
```

生成的实体 JSON 非常干净：

```json
{
  "name": "product",
  "label": "商品",
  "icon": "Document",
  "public": true,
  "fields": [
    { "name": "name", "label": "名称", "type": "string", "required": true, "search": true },
    { "name": "price", "label": "价格", "type": "number" },
    { "name": "cover", "label": "图片", "type": "image" },
    { "name": "category", "label": "分类", "type": "select", "options": ["数码", "服装"] }
  ]
}
```

---

## 二、坑点 1：动态拼接 SQL 表名和列名，必须先做严格白名单

SQLite 的参数绑定（`?`）只能绑定值，不能绑定表名和列名。一旦表名和字段名来自 JSON 文件，如果没有校验，哪怕是手误写个带连字符或空格的名字，建表语句都会直接炸掉，更别说潜在的注入风险。

所以在生成器（写入期）和实体加载器（启动期）两边我都放了同一套校验：

```js
const NAME_RE = /^[a-z][a-z0-9_]{1,30}$/
const RESERVED = [
  'users', 'roles', 'permissions', 'role_permissions',
  'auth', 'admin', 'upload', 'uploads', 'health', 'system', 'meta', 'stats'
]
const TYPES = {
  string: 'TEXT',
  text: 'TEXT',
  number: 'REAL',
  int: 'INTEGER',
  bool: 'INTEGER',
  date: 'TEXT',
  image: 'TEXT',
  select: 'TEXT'
}
```

这里有两层保护：

1. **格式白名单**：实体名和字段名必须匹配 `NAME_RE`，类型必须在 `TYPES` 映射表里，`select` 类型强制要求有非空 `options`。
2. **保留字冲突拦截**：实体名不能撞系统内置表和路由前缀（`users`、`auth`、`upload` 等），字段名不能覆盖系统公共列（`id`、`created_by`、`created_at`、`updated_at`）。

写入前检查一遍，服务端启动 `loadEntities()` 时再检查一遍，哪怕有人手动改坏了 JSON 文件，服务也会在启动阶段直接报错，不会带着坏表结构跑到线上。

---

## 三、坑点 2：改了 JSON 加字段，怎么在不删库的前提下自动补列？

开发阶段最常见的情况是：第一天建好了 `product` 表并录了测试数据，第二天想加个 `stock:int:库存`。如果只写 `CREATE TABLE IF NOT EXISTS`，老表根本不会多出新列。

在 SQLite 里其实用 `PRAGMA table_info` 就能做到无损自动补列：

```js
export function syncEntities(entities) {
  const db = getDb()
  const perm = db.prepare('INSERT OR IGNORE INTO permissions (code, name) VALUES (?, ?)')

  for (const e of entities) {
    const cols = e.fields.map((f) => `${f.name} ${TYPES[f.type]}`).join(', ')
    db.exec(`CREATE TABLE IF NOT EXISTS ${e.name} (
      id INTEGER PRIMARY KEY,
      ${cols},
      created_by INTEGER,
      created_at TEXT DEFAULT (datetime('now','localtime')),
      updated_at TEXT
    )`)

    const existing = new Set(
      db.prepare(`PRAGMA table_info(${e.name})`).all().map((c) => c.name)
    )
    for (const f of e.fields) {
      if (!existing.has(f.name)) {
        db.exec(`ALTER TABLE ${e.name} ADD COLUMN ${f.name} ${TYPES[f.type]}`)
      }
    }

    perm.run(`${e.name}:read`, `${e.label}-查看`)
    perm.run(`${e.name}:write`, `${e.label}-编辑`)
  }
}
```

这段逻辑把三件事绑在了一起：

- 表不存在就新建；
- 表已存在但 JSON 里新增了字段，比对 `PRAGMA table_info` 后自动 `ALTER TABLE ADD COLUMN`；
- 同时用 `INSERT OR IGNORE` 写入 `实体名:read` 和 `实体名:write` 两条权限记录，重启后直接能在后台「角色权限」里勾选分配，幂等且不会重复插入。

当然，SQLite 自动补列只适合「新增字段」；如果涉及删列、改字段类型，还是应该走显式迁移脚本，不要让启动代码自动删数据。

---

## 四、坑点 3：往 uni-app 的 `pages.json` 自动注册页面，差点把首页顶掉

带 `--client` 参数时，生成器会自动创建 `client/src/pages/<name>/list.vue`（带下拉刷新和上拉分页）和 `detail.vue`，然后自动把这两个页面注册进 `client/src/pages.json`。

一开始我直接用正则插到 `"pages": [` 后面，结果跑起来傻眼了——**uni-app 默认把 `pages` 数组的第一项当成启动首页**，新生成的商品列表页直接抢了 `pages/index/index` 的位置。

解决办法也很务实：插入之后再做一次保序，把 `pages/index/index` 换回第一位（并且写入前先判断字符串里是不是已经包含 `pages/<name>/list`，避免加 `--force` 重跑时重复注册）：

```js
const pj = path.join(ROOT, 'client', 'src', 'pages.json')
let s = fs.readFileSync(pj, 'utf8')
if (!s.includes(`pages/${name}/list`)) {
  s = s.replace(
    /("pages"\s*:\s*\[)/,
    `$1\n    { "path": "pages/${name}/list", "style": { "navigationBarTitleText": "${label}", "enablePullDownRefresh": true } },\n    { "path": "pages/${name}/detail", "style": { "navigationBarTitleText": "${label}详情" } },`
  )
  // 首页必须保持在第一位：把新页面移到 index 之后
  s = s.replace(
    /(\[\n)(\s*\{ "path": "pages\/[^"]+\/list"[^\n]*\n\s*\{ "path": "pages\/[^"]+\/detail"[^\n]*\n)(\s*\{ "path": "pages\/index\/index"[^\n]*\n)/,
    '$1$3$2'
  )
  fs.writeFileSync(pj, s)
}
```

之所以用文本替换而不用 `JSON.parse` + `JSON.stringify`，是因为 uni-app 的 `pages.json` 里经常会写注释或者条件编译块（`// #ifdef ...`），直接 `JSON.parse` 会报错。

---

## 五、防误覆盖的小习惯

生成实体 JSON 前默认检查文件是否已存在，如果已经存在直接退出并提示加 `--force` 才会覆盖。团队协作或自己二次迭代时，这个小保护能省掉不少误覆盖返工的麻烦。

这套脚本和实体加载器的完整实现都放在我的开源脚手架里，有类似轻量全栈需求的话可以直接翻源码参考：

- https://github.com/MsNan/bishe-kit

</div>
