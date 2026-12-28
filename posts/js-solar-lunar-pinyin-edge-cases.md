---
title: '前端做公历农历互转和汉字转拼音，用 lunar-javascript 和 pinyin-pro 最容易忽略的几个边界坑'
date: 2026-12-28
category: 前端
tags: [JavaScript, TypeScript, 农历, 拼音, 前端]
description: '总结封装 lunar-javascript 公历农历互转与 pinyin-pro 汉字转拼音工具时的常见边界坑：公历假日期拦截、农历闰月与小月三十校验、中英混排 nonZh 配置。'
---

<div v-pre>

做国内业务系统时，经常会遇到两个看似很小、但一到边界数据就容易翻车的需求：**公历农历互转**（比如生日提醒、排班日历、节气展示）和**汉字转拼音**（比如通讯录首字母索引、客户名称模糊搜索）。

大多数前端项目都会直接引成熟库，比如 `lunar-javascript` 和 `pinyin-pro`。库本身很稳，但真要把它们封装成给业务页面或工具服务复用的函数，直接透传参数往往会埋几个挺隐蔽的坑。结合之前封装工具库时实际踩过的问题，整理几个最容易忽略的边界处理。

## 1. `lunar-javascript` 对公历非法日期不会全部报错

很多人以为把 `YYYY-MM-DD` 拆成年月日丢给 `Solar.fromYmd(y, mo, d)`，遇到不合法日期库就会抛异常。实际测一下就会发现，`lunar-javascript` 内部只校验了「日」在 `1–31` 之间，像 `2026-02-30`、`2026-04-31` 这种日期传进去并不会报错，而是直接算出一个错位的结果。

稳妥的做法是先用正则校验格式、限制支持的年份范围（`1900–2100`），再调用库自带的 `SolarUtil.getDaysOfMonth(y, mo)` 按当月真实天数卡一道门：

```ts
import lunarPkg from 'lunar-javascript'
const { Solar, SolarUtil } = lunarPkg as any

export function solarToLunar(date: string) {
  const m = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(date.trim())
  if (!m) throw new Error('日期格式应为 YYYY-MM-DD')

  const [y, mo, d] = [+m[1], +m[2], +m[3]]
  if (y < 1900 || y > 2100) throw new Error('支持 1900–2100 年')

  // 按当月实际天数校验，挡住 2 月 30 日、4 月 31 日这类非法日期
  if (mo < 1 || mo > 12 || d < 1 || d > SolarUtil.getDaysOfMonth(y, mo)) {
    throw new Error('无效日期')
  }

  const s = Solar.fromYmd(y, mo, d)
  return s.getLunar()
}
```

另外要注意一个 TypeScript 小细节：`lunar-javascript` 本身没有内置完整的类型声明，在严格模式的 TS 工程里直接 import 会报类型错误，封装层统一做一次轻量类型包装，业务侧就不用到处写 `as any` 了。

## 2. 农历转公历：闰月用负数，小月三十要提前拦截

农历转公历比公历转农历更容易出 bug，主要有两点：

1. **闰月参数容易传错**：`Lunar.fromYmd` 里，闰月是用**负数月份**表示的（例如闰六月传 `-6`）。如果调用方传了 `isLeapMonth = true`，但这一年根本没有闰月、或者闰的不是这个月，直接往下调很容易得到莫名其妙的报错。应该先查 `LunarYear.fromYear(year).getLeapMonth()` 核对。
2. **小月没有三十**：农历大月 30 天、小月 29 天。如果用户选了小月三十，底层库会直接抛出英文异常信息，直接吐给前端表单体验很差。先用 `LunarMonth.fromYm(year, monthArg).getDayCount()` 查出该月真实天数，提前给出清晰的中文错误提示：

```ts
const { Lunar, LunarMonth, LunarYear } = lunarPkg as any

export function lunarToSolar(
  year: number,
  month: number,
  day: number,
  isLeapMonth = false
) {
  if (year < 1900 || year > 2100) throw new Error('支持 1900–2100 年')

  if (isLeapMonth) {
    const leap = LunarYear.fromYear(year).getLeapMonth()
    if (leap !== month) {
      throw new Error(leap ? `${year} 年闰月为闰${leap}月` : `${year} 年没有闰月`)
    }
  }

  const monthArg = isLeapMonth ? -month : month
  const days = LunarMonth.fromYm(year, monthArg).getDayCount()
  if (day > days) {
    throw new Error(`农历 ${year} 年${isLeapMonth ? '闰' : ''}${month}月只有 ${days} 天`)
  }

  return Lunar.fromYmd(year, monthArg, day)
}
```

返回结构里把 `solar`（补零后的 `YYYY-MM-DD`）、`weekday`、`lunar`（含 `isLeapMonth` 标记）、`ganzhi`、`zodiac`、`jieqi` 和合并后的 `festivals` 一次性组装好，调用方就不需要再去翻底层库五花八门的 getter 方法名了。

## 3. `pinyin-pro` 遇到中英混排时，记得配 `nonZh: 'consecutive'`

做搜索索引或首字母检索时，业务数据几乎不可能全是纯汉字，常见的是 `Vue3组件`、`iPhone16手机壳`、`顺丰SF速运` 这种中英数字混排。

如果直接用默认配置转数组再拼接，连续的英文单词和数字容易被按单字符打散，变成 `i P h o n e 1 6 shou ji ke`，既难看又影响分词搜索。加上 `nonZh: 'consecutive'` 后，连续的非汉字字符会作为一个整体保留：

```ts
import { pinyin } from 'pinyin-pro'

export function toPinyin(
  text: string,
  tone: 'symbol' | 'num' | 'none' = 'symbol',
  mode: 'full' | 'initial' = 'full'
) {
  if (text.length > 5000) throw new Error('文本过长（上限 5000 字）')

  if (mode === 'initial') {
    const initials = pinyin(text, {
      pattern: 'first',
      toneType: 'none',
      type: 'array',
      nonZh: 'consecutive',
    }).join('')
    return { text, initials }
  }

  const arr = pinyin(text, {
    toneType: tone,
    type: 'array',
    nonZh: 'consecutive',
  })
  return { text, pinyin: arr.join(' '), array: arr }
}
```

顺手加一个长度上限（比如 5000 字），如果是对外暴露接口或做成工具服务，能避免偶发传入整段富文本把单次计算拖慢。

## 小结

工具类函数平时写起来很快，真正拉开发布后返工差距的，往往就是这几行不起眼的边界校验：

- 公历校验别只靠正则，用 `SolarUtil.getDaysOfMonth` 拦住 2 月 30 日这类假日期；
- 农历转公历先核对当年闰月和当月大小月天数，错误提示转成可读中文；
- 汉字转拼音面对中英混排时显式指定 `nonZh: 'consecutive'`，并限制输入长度。

上面这几段代码也整理在了我平时维护的中国开发常用工具集里，有需要可以直接参考源码：https://github.com/MsNan/cn-dev-mcp

—— 涛哥

</div>
