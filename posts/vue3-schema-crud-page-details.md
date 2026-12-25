---
title: 'Vue 3 + Element Plus 写一个 100 行的通用 Schema CRUD 页：动态表单、浅拷贝编辑与 CSV 导出的细节'
date: 2026-12-25
category: 前端
tags: [Vue, Element Plus, 前端, TypeScript]
description: '结合 bishe-kit 的 CrudPage.vue 拆解 Vue 3 + Element Plus 通用 Schema CRUD 组件的工程细节：字段元数据驱动表格与校验、开关与日期值类型对齐、浅拷贝与字段白名单提交、路由复用重置及 CSV 中文文件名导出。'
---

<div v-pre>

做中后台管理系统时，最让人头疼的活往往不是写某一个复杂业务页，而是产品一口气抛出十几个基础资料模块——商品、分类、公告、订单、预约记录……每个页面长得几乎一模一样：顶部搜索栏 + 新增/导出按钮 + 表格分页 + 弹窗表单增删改。

如果每个模块都复制粘贴一套 Vue 页面，前期爽五分钟，后面只要改一次表格样式或统一加个导出按钮，就得改十几份文件。

我自己做轻量后台模板时，把这类标准 CRUD 收敛成了一个单文件组件 `CrudPage.vue`（不到 120 行代码），所有模块共用路由 `/admin/:name`，靠后端或前端维护的一份实体 schema 驱动。下面结合真实代码，聊聊这种通用 CRUD 组件里几个最容易踩坑的细节。

## 1. 用一份实体配置驱动表格、搜索、表单和校验

核心思路是把“字段定义”和“页面渲染”拆开。每个实体（`entity`）里声明一组 `fields`，包含 `name`、`label`、`type`、`required`、`search`、`options` 等元信息。页面里通过 `route.params.name` 匹配当前实体：

```js
const route = useRoute()
const store = useUserStore()

const entity = computed(() =>
  store.entities.find((e) => e.name === route.params.name)
)
const canWrite = computed(
  () => entity.value && store.can(`${entity.value.name}:write`)
)
const listFields = computed(
  () => entity.value?.fields.filter((f) => f.type !== 'text') ?? []
)
const hasSearch = computed(
  () => entity.value?.fields.some((f) => f.search)
)
const searchLabels = computed(() =>
  entity.value?.fields
    .filter((f) => f.search)
    .map((f) => f.label)
    .join('/')
)
const rules = computed(() =>
  Object.fromEntries(
    (entity.value?.fields ?? [])
      .filter((f) => f.required)
      .map((f) => [f.name, [{ required: true, message: `请填写${f.label}` }]])
  )
)
```

这里有三个小处理很实用：

1. **长文本字段自动不进列表**：`listFields` 过滤掉了 `type === 'text'` 的字段，避免大段描述把表格撑爆，列表里只展示适合扫描的字段，点“编辑”再在 `textarea` 里看完整内容。
2. **搜索框占位符自动拼接**：哪些字段允许搜索，`placeholder` 就自动拼成“搜索标题/编号”，不用每个页面手写。
3. **必填校验规则自动生成**：`rules` 直接从 `f.required` 推导，表单字段一增一减，校验跟着走，不会出现改了字段忘了删校验规则的孤儿校验。

## 2. 动态表单控件的类型映射，注意值类型一致

弹窗表单里根据 `f.type` 分发不同控件：

```html
<el-form-item v-for="f in entity.fields" :key="f.name" :label="f.label" :prop="f.name">
  <ImageUpload v-if="f.type === 'image'" v-model="form[f.name]" />
  <el-input v-else-if="f.type === 'text'" v-model="form[f.name]" type="textarea" :rows="4" />
  <el-input-number
    v-else-if="f.type === 'number' || f.type === 'int'"
    v-model="form[f.name]"
    :precision="f.type === 'int' ? 0 : 2"
    :min="0"
  />
  <el-switch v-else-if="f.type === 'bool'" v-model="form[f.name]" :active-value="1" :inactive-value="0" />
  <el-date-picker v-else-if="f.type === 'date'" v-model="form[f.name]" type="date" value-format="YYYY-MM-DD" />
  <el-select v-else-if="f.type === 'select'" v-model="form[f.name]" clearable>
    <el-option v-for="o in f.options" :key="o" :label="o" :value="o" />
  </el-select>
  <el-input v-else v-model="form[f.name]" />
</el-form-item>
```

这里最容易出前后端联调 Bug 的两个点：

- **布尔值存 `0 / 1` 还是 `true / false`**：SQLite / MySQL 很多表用 `INTEGER` 存开关状态，`el-switch` 默认绑定布尔值，如果不写 `:active-value="1" :inactive-value="0"`，回显或提交时很容易对不上。
- **日期控件一定显式写 `value-format="YYYY-MM-DD"`**：不写的话 `el-date-picker` 绑出来是 JS `Date` 对象，序列化成 ISO UTC 字符串后，在中国时区经常出现“选了 25 号，存进库变成 24 号”的经典时差问题。

## 3. 编辑弹窗的两个细节：浅拷贝 + destroy-on-close + 字段白名单提交

很多通用表单写完之后，测试一点“编辑 -> 改两字 -> 点取消”，发现表格里那一行竟然跟着变了；或者上次校验报错的红字，关掉弹窗再点“新增”还挂在那里。

处理方式很干净：

```js
function openForm(row) {
  form.value = row ? { ...row } : {}
  visible.value = true
}

async function save() {
  await formRef.value.validate()
  saving.value = true
  try {
    const body = Object.fromEntries(
      entity.value.fields.map((f) => [f.name, form.value[f.name]])
    )
    if (form.value.id) {
      await http.put(`/admin/${entity.value.name}/${form.value.id}`, body)
    } else {
      await http.post(`/admin/${entity.value.name}`, body)
    }
    ElMessage.success('保存成功')
    visible.value = false
    load()
  } finally {
    saving.value = false
  }
}
```

- 打开编辑时用 `{ ...row }` 复制一份，不直接改表格行引用；
- `<el-dialog destroy-on-close>` 关掉即销毁内部表单和上传组件状态，避免跨条记录串味；
- 提交前按 `entity.value.fields` 做一次白名单裁剪，只提交声明过的可编辑字段，不把列表里带出来的 `id`、`created_at` 或冗余字段原样 PUT 回去。

## 4. 共用组件切路由时，别忘了状态复用问题

因为所有模块共用 `/admin/:name` 这一个组件，从 `/admin/books` 切到 `/admin/orders` 时，Vue Router 会复用组件实例，`onMounted` 不会重新执行。

所以必须监听路由参数变化来刷新数据：

```js
const query = reactive({ page: 1, size: 10, keyword: '' })
const reload = () => {
  query.page = 1
  load()
}
watch(() => route.params.name, reload, { immediate: true })
```

如果还希望切模块时顺手把搜索词清掉，可以在 `watch` 回调里把 `query.keyword = ''` 一并重置，否则上一个模块搜的关键字会带到下一个模块里，用户会误以为新模块“怎么一条数据都没有”。

## 5. 按搜索条件导出 CSV：解析中文文件名与释放 Blob URL

后台表格常见需求是“把当前筛选结果导出为 CSV”。用 Axios 拿二进制流时，除了 `responseType: 'blob'`，中文文件名解析和内存释放也值得一次写对：

```js
async function exportCsv() {
  exporting.value = true
  try {
    const res = await http.get(`/admin/${entity.value.name}/export`, {
      params: { keyword: query.keyword },
      responseType: 'blob',
      raw: true,
    })
    const m = /filename\*=UTF-8''([^;]+)/.exec(
      res.headers['content-disposition'] || ''
    )
    const a = document.createElement('a')
    a.href = URL.createObjectURL(res.data)
    a.download = m ? decodeURIComponent(m[1]) : `${entity.value.name}.csv`
    a.click()
    setTimeout(() => URL.revokeObjectURL(a.href), 1000)
  } finally {
    exporting.value = false
  }
}
```

这里用正则匹配 RFC 5987 的 `filename*=UTF-8''...`，可以稳定拿到服务端返回的中文文件名；`setTimeout` 延迟 1 秒再 `revokeObjectURL`，避免部分浏览器还没来得及触发下载就被提前回收。

## 6. 权限控制收在同一个计算属性里

写权限由 `canWrite` 统一控制：没有 `模块名:write` 权限时，“新增”按钮和表格最右侧整个“操作”列都直接不渲染，只保留查看、搜索和导出，避免留一个空白操作列占宽度。

## 什么时候适合用，什么时候别硬套

这种 Schema 驱动的通用 CRUD 页，非常适合中小型后台里 80% 的标准列表模块，或者需要快速搭出完整后台的原型/交付项目。如果某个页面本身有强定制交互（比如复杂审批流、多表联动编辑、可视化排班），就单独拆页面写，不要为了“万物皆配置”把通用组件改得谁都看不懂。

完整代码（含 Element Plus 前端、Express 后端和动态实体配置示例）放在这个开源模板仓库里，感兴趣可以直接对照 `admin/src/views/CrudPage.vue` 看：

https://github.com/MsNan/bishe-kit

</div>
