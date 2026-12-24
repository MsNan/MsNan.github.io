---
title: '前端校验身份证号和统一社会信用代码，别只写个 18 位正则就上线了'
date: 2026-12-24
category: 前端
tags: [JavaScript, TypeScript, 前端]
description: '基于 cn-dev-mcp validate.ts 拆解 18 位身份证号 Date.UTC 出生日期与模 11 校验位、以及统一社会信用代码 31 字符集和模 31 边界处理。'
---

<div v-pre>

做后台表单或实名/企业认证页时，身份证号和统一社会信用代码是最常见的两个校验字段。网上随手一搜，很多项目里直接贴了个 `/^\d{17}[\dX]$/` 或者 `/^[0-9A-Z]{18}$/` 就上线了。

结果测试一测就漏：输入 `110101199002301234`（2 月 30 号）能过、随便改最后一位校验码也能过、统一社会信用代码里敲了标准明确禁用的字母 `I`、`O`、`Z`、`S`、`V` 也能过。等请求打到后端甚至第三方实名接口才报错，白白多扣一次调用费。

前阵子在写自己的中国开发工具集时，把 GB 11643-1999（身份证号）和 GB 32100-2015（统一社会信用代码）的纯本地校验重新梳理了一遍。其实代码不长，关键是把几个容易忽略的边界堵死。

## 一、身份证号校验：别只算校验位，日期和地区码也要拦

18 位身份证的结构是：**6 位行政区划码 + 8 位出生日期 + 3 位顺序码 + 1 位校验位**。光用正则拦长度远远不够，至少要做三层检查：

### 1. 出生日期别直接信 `new Date()`

JavaScript 的 `Date` 构造器有个著名“好心办坏事”的行为：你传 `2026-02-30`，它不会报错，而是自动进位成 `2026-03-02`。所以必须用 UTC 构造后再把年月日反查一遍：

```ts
function checkBirth(y: number, m: number, d: number, errors: string[]) {
  const dt = new Date(Date.UTC(y, m - 1, d))
  if (dt.getUTCFullYear() !== y || dt.getUTCMonth() !== m - 1 || dt.getUTCDate() !== d) {
    errors.push('出生日期无效')
  } else if (dt.getTime() > Date.now()) {
    errors.push('出生日期晚于今天')
  } else if (y < 1900) {
    errors.push('出生年份早于 1900')
  }
}
```

用 `Date.UTC` 而不是本地时区，还能顺便避开某些历史年份夏令时导致的日期偏移。

### 2. 加权取模算第 18 位校验码

按照 GB 11643-1999，前 17 位分别乘以固定权重 `[7, 9, 10, 5, 8, 4, 2, 1, 6, 3, 7, 9, 10, 5, 8, 4, 2]`，求和后对 11 取模，再按余数 `0..10` 查表 `10X98765432`：

```ts
const ID_W = [7, 9, 10, 5, 8, 4, 2, 1, 6, 3, 7, 9, 10, 5, 8, 4, 2]
const ID_C = '10X98765432'

export function validateIdCard(input: string) {
  const s = input.trim().toUpperCase()
  const errors: string[] = []

  if (!/^\d{17}[\dX]$/.test(s)) {
    return { valid: false, errors: ['应为 18 位：17 位数字 + 1 位数字或 X'] }
  }

  // 省级代码（前两位）是否在有效清单内
  if (!regionName(s.slice(0, 2))) {
    errors.push('前两位不是有效的省级行政区划代码')
  }

  const y = +s.slice(6, 10)
  const m = +s.slice(10, 12)
  const d = +s.slice(12, 14)
  checkBirth(y, m, d, errors)

  const sum = ID_W.reduce((acc, w, i) => acc + w * +s[i], 0)
  const expect = ID_C[sum % 11]
  if (expect !== s[17]) {
    errors.push(`校验位错误，应为 ${expect}`)
  }

  return {
    valid: !errors.length,
    errors,
    birthday: `${y}-${s.slice(10, 12)}-${s.slice(12, 14)}`,
    gender: +s[16] % 2 ? '男' : '女',
  }
}
```

顺带提一句：行政区划码校验时，**只强校验前两位省级代码**，6 位县级代码做回退展示（`6 位 -> 4 位 -> 2 位`）即可。因为历史上撤县设区、区划调整很多，拿最新国标 6 位表去硬拦老身份证，容易把真实用户拦在门外。

## 二、统一社会信用代码（USCC）：字符集和模 31 的越界坑

企业开票、入驻审核经常要填 18 位统一社会信用代码（GB 32100-2015），它比身份证号更容易写错三个地方：

### 1. 字符集不是 36 个，而是 31 个

为了避免人工录入时把字母和数字看混，国标明确剔除了 **`I`、`O`、`Z`、`S`、`V`** 这 5 个字母（分别容易和 `1`、`0`、`2`、`5`、`U` 混淆），所以合法字符表固定是 31 位：

```ts
const USCC_CHARS = '0123456789ABCDEFGHJKLMNPQRTUWXY'
const USCC_W = [1, 3, 9, 27, 19, 26, 16, 17, 20, 29, 25, 13, 8, 24, 10, 30, 28]
```

如果用户输了带 `O` 或 `I` 的字符串，直接把具体非法字符指出来，比笼统提示「格式错误」友好得多。

### 2. 第 3–8 位必须是纯数字行政区划码

第 1 位是登记管理部门码（如 `9` 表示工商/市场监管），第 2 位是机构类别码（如 `91` 企业、`92` 个体工商户），第 3–8 位是 6 位数字区划码，第 9–17 位是主体标识码（组织机构代码），最后第 18 位是校验码。

### 3. 取模 31 时的经典 off-by-one

校验位公式是 `31 - (sum % 31)`。注意当 `sum % 31 === 0` 时，`31 - 0` 等于 `31`，直接拿去索引 `USCC_CHARS[31]` 会得到 `undefined`！正确的写法一定要在外面再套一层 `% 31`：

```ts
export function validateUscc(input: string) {
  const s = input.trim().toUpperCase()
  const errors: string[] = []

  if (s.length !== 18) {
    return { valid: false, errors: ['统一社会信用代码应为 18 位'] }
  }

  const bad = [...s].filter((c) => !USCC_CHARS.includes(c))
  if (bad.length) {
    return {
      valid: false,
      errors: [`包含非法字符：${[...new Set(bad)].join('')}（不使用 I、O、Z、S、V）`],
    }
  }

  if (!/^\d{6}$/.test(s.slice(2, 8))) {
    errors.push('第 3–8 位应为数字行政区划码')
  }

  const sum = USCC_W.reduce((acc, w, i) => acc + w * USCC_CHARS.indexOf(s[i]), 0)
  const expect = USCC_CHARS[(31 - (sum % 31)) % 31]
  if (expect !== s[17]) {
    errors.push(`校验位错误，应为 ${expect}`)
  }

  return { valid: !errors.length, errors }
}
```

## 三、前端校验的边界要写清楚

不管是身份证号还是统一社会信用代码，本地校验只能保证**格式、日期、字符集和校验位符合国标**，并不能证明证件或企业真实存在。在业务提示和接口注释里把这层边界说清楚，前端挡掉手误和明显脏数据，真正的核验交给后端对接权威接口，才是比较稳妥的分工。

完整的 TypeScript 实现（还包含手机号号段、银行卡 Luhn 校验以及中国节假日/行政区划查询）放在这个小工具仓库里了：https://github.com/MsNan/cn-dev-mcp

</div>
