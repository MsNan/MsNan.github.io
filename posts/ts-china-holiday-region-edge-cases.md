---
title: 'TypeScript 写中国节假日与省市区查询工具踩过的 5 个边界坑：UTC 日期、调休优先级与直辖市全名拼接'
date: 2026-12-31
category: TypeScript
tags: [TypeScript, Node.js, 工具库, 节假日, 行政区划]
description: '拆解 cn-dev-mcp 中用 TypeScript 实现中国节假日/调休工作日计算与省市区行政区划查询时踩过的 5 个典型边界坑与对应写法。'
---

<div v-pre>

做国内业务系统时，有两个需求几乎隔三差五就会冒出来：一个是**算中国节假日和工作日**（比如「付款后 3 个工作日内发货」「统计本月应出勤天数」「判断某天是不是法定三倍工资日」），另一个是**省市区行政区划查询与码值反查**。

听起来都不复杂，真自己写进工具库里跑单元测试，才发现边界坑还挺密。之前写 `cn-dev-mcp` 的 `holiday.ts` 和 `region.ts` 模块时，前前后后踩了五个很典型的坑，这篇文章把问题和对应的 TypeScript 写法整理一下，给同样要写这类基础工具的同学做个参考。

---

## 坑一：用 `new Date('2026-02-30')` 解析日期，悄悄进位成 3 月 2 日

前端和 Node.js 里解析 `YYYY-MM-DD` 最容易随手写 `new Date(str)`，这里有两个隐患：

1. 不同运行环境和写法下，本地时区与 UTC 混用会导致 `getDay()` 或 `toISOString().slice(0, 10)` 差出一天；
2. JS 的 `Date` 构造器对非法日期非常「宽容」，`new Date(Date.UTC(2026, 1, 30))` 不会报错，而是默默进位成 `2026-03-02`。

稳妥的做法是正则拆成年月日，全部统一在 **UTC** 下构造，再反校验一次月和日是否发生进位：

```ts
export function parseDate(s: string): Date {
  const m = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(s.trim())
  if (!m) throw new Error(`日期格式应为 YYYY-MM-DD：${s}`)
  const d = new Date(Date.UTC(+m[1], +m[2] - 1, +m[3]))
  if (d.getUTCMonth() !== +m[2] - 1 || d.getUTCDate() !== +m[3]) {
    throw new Error(`无效日期：${s}`)
  }
  return d
}

export const fmt = (d: Date) => d.toISOString().slice(0, 10)
```

后续加减天数直接 `new Date(d.getTime() + step * 864e5)`，星期几用 `d.getUTCDay()`，彻底避开夏令时和服务器时区漂移。

---

## 坑二：只分「工作日 / 节假日」不够，调休和法定节假日优先级容易搞反

中国的放假安排其实有 **5 种状态**，而不是简单的布尔值：

- `法定节假日`：国务院《全国年节及纪念日放假办法》规定的那几天（关系到法定三倍薪资等口径）；
- `放假调休`：放假区间里其余的日子（含连休周末或倒休出来的假期）；
- `调休上班`：原本是周六或周日，但因为调休要补班；
- `周末` / `工作日`：普通双休日与工作日。

如果先判断 `isWeekend` 再查放假表，就会把**调休补班的周六/周日**误判成休息日。正确做法是启动时先把假期区间、法定节假日、调休补班日各自拍平进 `Map` / `Set`，查询时严格按优先级短路：

```ts
export type DayType = '法定节假日' | '放假调休' | '调休上班' | '周末' | '工作日'

export function dayInfo(date: string) {
  const d = parseDate(date)
  const key = fmt(d)
  const year = d.getUTCFullYear()
  const wd = d.getUTCDay()
  const weekend = wd === 0 || wd === 6

  const base = {
    date: key,
    weekday: WEEK[wd],
    statutory: statutorySet.has(key),
    dataAvailable: !!HOLIDAYS[year],
    note: yearNote(year),
  }

  // 1. 先命中放假区间（再区分法定 vs 调休）
  if (index.has(key)) {
    return { ...base, type: base.statutory ? '法定节假日' : '放假调休', isWorkday: false, holiday: index.get(key) }
  }
  // 2. 再命中调休补班（覆盖周末）
  if (workSet.has(key)) {
    return { ...base, type: '调休上班', isWorkday: true }
  }
  // 3. 最后才回退到自然周末 / 工作日
  return weekend
    ? { ...base, type: '周末', isWorkday: false }
    : { ...base, type: '工作日', isWorkday: true }
}
```

把日期范围在模块加载时一次性展开为 `YYYY-MM-DD -> 节日名` 的 `Map`，每次查询都是 O(1)，哪怕统计十年工作日也不费时间。

---

## 坑三：跨年区间推算工作日，碰到「尚未公布放假安排」的年份怎么办？

国务院办公厅一般年底才发下一年的放假通知。如果调用方在 10 月份调用 `addWorkdays('2026-12-28', 10)` 或 `countWorkdays('2026-12-20', '2027-01-15')`，直接抛错往往太粗暴，但静默按周末算又可能误导业务方。

我后来采用了**降级计算 + 显式提示透传**的方案：

1. 区分 `HOLIDAYS`（已内置官方通知数据）和 `PENDING_YEARS`（国务院尚未公布的临近年份）；
2. 单日 `dayInfo` 返回 `dataAvailable: boolean` 和可选 `note`；
3. 在 `countWorkdays` 和 `addWorkdays` 循环推进日期时，用一个 `Set<string>` 收集区间内触碰到的所有 `note`，随结果一起返回。同时给输入加硬上限（比如区间不超过 10 年、偏移量绝对值不超过 2000），防止异常入参把进程拖进死循环。

```ts
export function countWorkdays(start: string, end: string) {
  let a = parseDate(start), b = parseDate(end)
  if (a > b) [a, b] = [b, a]
  if ((b.getTime() - a.getTime()) / 864e5 > 3660) {
    throw new Error('区间不能超过 10 年')
  }
  let work = 0, total = 0
  const notes = new Set<string>()
  for (let d = a; d <= b; d = new Date(d.getTime() + 864e5)) {
    const info = dayInfo(fmt(d))
    total++
    if (info.isWorkday) work++
    if (info.note) notes.add(info.note)
  }
  return { start: fmt(a), end: fmt(b), totalDays: total, workdays: work, restDays: total - work, notes: [...notes] }
}
```

这样调用方既能拿到估算值，又能一眼看到「某年放假安排尚未公布，仅按周末计算」，不会埋暗雷。

---

## 坑四：省市区拼全名时，直辖市出现「北京市市辖区朝阳区」

再看行政区划。国家统计局 / 民政部的标准树形数据（比如常用的 `pca-code.json`）里，直辖市的二级节点名字往往叫 `市辖区` 或 `县`，或者与省级同名。如果傻傻地把三层 `name` 直接 `join('')`，就会拼出 `北京市市辖区朝阳区`、`天津市县宁河县` 这种看着很别扭的结果。

在建索引遍历树时，加一行去重和占位名过滤就顺眼多了：

```ts
function walk(nodes: Node[], level: number, parent?: Region) {
  const lv = (['省', '市', '县区'] as const)[level]
  for (const n of nodes) {
    const full = parent
      ? (parent.name === n.name
          ? parent.fullName
          : `${parent.fullName}${['市辖区', '县'].includes(n.name) ? '' : n.name}`)
      : n.name
    const r: Region = { code: n.code, name: n.name, level: lv, fullName: full, parentCode: parent?.code }
    MAP.set(n.code, r)
    if (n.children) walk(n.children, level + 1, r)
  }
}
```

扁平化进 `Map<code, Region>` 后，顺便把 `parentCode` 也记下来，后面查「某个省下面有哪些市」「某个市下面有哪些区县」都不用再递归翻树。

---

## 坑五：传进来 12 位统计码或历史撤并区县码，精确查直接返回空

实际业务里，上游传过来的行政区划代码并不总是规整的 6 位：
- 统计局口径经常带 12 位（后 6 位是乡镇/街道和居委会）；
- 老订单或身份证前 6 位可能碰到已经撤并、改码的历史区县。

所以查码的时候做两步兜底会实用很多：

1. 如果入参是纯数字且长度为 12 位，先截前 6 位；
2. 先查完整码，查不到且长度为 6 位时，依次回退查前 4 位（地级市）和前 2 位（省级），至少能定位到上级归属，而不是直接丢给前端一个 `null`。

```ts
export function regionLookup(query: string, limit = 20) {
  const q = query.trim()
  if (/^\d+$/.test(q)) {
    let code = q.length === 12 ? q.slice(0, 6) : q
    const exact =
      MAP.get(code) ??
      (code.length === 6 ? MAP.get(code.slice(0, 4)) ?? MAP.get(code.slice(0, 2)) : undefined)
    const children = [...MAP.values()].filter(r => r.parentCode === code).slice(0, 100)
    return { query: q, match: exact ?? null, children: children.map(({ code, name }) => ({ code, name })) }
  }
  // 中文模糊查询：按名称长度升序，让精确或短匹配排在前面
  const results = [...MAP.values()]
    .filter(r => r.name.includes(q) || r.fullName.includes(q))
    .sort((a, b) => a.name.length - b.name.length)
    .slice(0, limit)
  return { query: q, results }
}
```

中文检索时按 `name.length` 升序排个序也很关键：搜「朝阳」时，`朝阳区` / `朝阳市` 会自然排在长名称前面，不会淹没在各种带「朝阳」的无关长串里。

---

## 小结

日期和区划看起来是最基础的工具函数，但只要涉及国内真实业务口径（调休补班、法定假日、跨年待公布年份、直辖市占位节点、12 位统计码），随便哪一处偷懒都会在上线后变成难复现的脏数据。

上面这两套实现（连同身份证/手机号/统一社会信用代码校验、中文文本处理等工具）我都打包放在自己的小仓库里了，代码很轻量且配了单测，感兴趣可以直接看源码：https://github.com/MsNan/cn-dev-mcp

</div>
