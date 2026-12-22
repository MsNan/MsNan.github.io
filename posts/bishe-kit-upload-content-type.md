---
title: '后台图片上传接口实测：multer 只看 Content-Type，文本文件改个请求头也能存成 .html'
date: 2026-12-22
category: 前端
tags: [Node.js, Express, multer, 文件上传, Vue3]
description: 'bishe-kit /api/upload 实测：类型判断只看请求 Content-Type、扩展名沿用原文件名，以及字段名错误返回 500、5MB 边界、失败提示、头像地址校验等问题与改法。'
---

<div v-pre>

做毕设或者中小后台，图片上传一般就是这么一套：前端用 Element Plus 的 el-upload，后端用 multer 存到磁盘，再把路径写回数据库。这套流程本地传一张 jpg，列表里能显示出来，就算"做完了"。我最近把 bishe-kit 里的上传链路从头到尾打了一遍接口，发现能跑通和能放心用之间还隔着几处细节。下面的结果都是对着仓库当前代码（ff45e76）实际请求出来的。

## 先看这条链路是怎么接起来的

后端在 server/src/app.js 里注册上传接口，用的是 multer 2.4.0：

```js
const upload = multer({
  storage: multer.diskStorage({
    destination: config.uploadDir,
    filename: (_req, file, cb) => cb(null, `${Date.now()}-${crypto.randomBytes(4).toString('hex')}${path.extname(file.originalname).toLowerCase()}`),
  }),
  limits: { fileSize: config.maxUploadMB * 1024 * 1024 },
  fileFilter: (_req, file, cb) => (/^image\/(png|jpe?g|gif|webp)$/.test(file.mimetype) ? cb(null, true) : cb(new HttpError(400, '只支持 png/jpg/gif/webp 图片'))),
})
app.post('/api/upload', requireLogin, upload.single('file'), (req, res) => {
  if (!req.file) throw new HttpError(400, '请选择文件（字段名 file）')
  res.json({ code: 0, data: { url: `/uploads/${req.file.filename}`, name: req.file.originalname, size: req.file.size } })
})
```

上传目录通过 `app.use('/uploads', express.static(config.uploadDir, { maxAge: '7d' }))` 对外提供访问，大小上限在 server/src/config.js 里是 `maxUploadMB: 5`。

管理后台的上传组件是 admin/src/components/ImageUpload.vue：

```vue
<el-upload class="img-up" action="/api/upload" :headers="headers" :show-file-list="false" accept="image/*" :before-upload="check" :on-success="done" :on-error="fail">
```

```js
const headers = computed(() => ({ Authorization: `Bearer ${localStorage.getItem('admin_token')}` }))
const check = (f) => (f.size / 1024 / 1024 < 5) || (ElMessage.error('图片不能超过 5MB'), false)
const done = (res) => { model.value = res.data.url }
const fail = () => ElMessage.error('上传失败')
```

用户端 uni-app 换头像走的是 client/src/utils/request.js 里的 `upload(filePath)`，用 `uni.uploadFile`，字段名同样是 `file`。

## 实测：类型校验到底校验了什么

我在进程内起了应用（数据库用 `:memory:`，上传目录指向临时目录），用用户端账号 test 登录后逐个上传。结果如下：

| 上传内容 | 文件名 | 请求里的 Content-Type | 结果 | 访问返回的 Content-Type |
| --- | --- | --- | --- | --- |
| 正常 png | a.png | image/png | 200 | image/png |
| 一段 HTML 文本 | x.html | image/png | 200，存成了 .html | text/html; charset=utf-8 |
| 正常 png | a.txt | image/png | 200，存成了 .txt | text/plain; charset=utf-8 |
| 正常 png | avatar（无扩展名） | image/png | 200，存下来没有扩展名 | application/octet-stream |
| svg | a.svg | image/svg+xml | 400 只支持 png/jpg/gif/webp 图片 | - |
| 正常 png | A.PNG | image/png | 200，存成 .png | image/png |

问题出在两个地方叠在一起：

1. `fileFilter` 里的 `file.mimetype` 不是 multer 读文件内容判断出来的，而是上传请求里这一段文件自带的 Content-Type。客户端写什么就是什么，改一下就能通过。
2. 存盘的扩展名来自 `path.extname(file.originalname)`，也就是上传者给的文件名。类型按"声称的图片类型"放行，扩展名却按"原文件名"保留，两者没有对上。

第二行就是后果：内容是 HTML，只要把这一段的 Content-Type 写成 image/png，就能存进 `/uploads/`，而且静态服务会按 `.html` 返回 `text/html`，响应头里也没有 `X-Content-Type-Options: nosniff`。这样别人打开这个链接时，浏览器会把它当网页解析，而不是下载或当图片处理。上传接口要求登录，但普通用户端账号就能调，门槛并不高。

反过来，第三、四行说明正常图片也可能被存成奇怪的扩展名：内容是 png，文件名却是 .txt 或者没有扩展名，访问时就按 text/plain 或 application/octet-stream 返回，前端图片不一定能正常显示。

### 改法

比较稳的做法是不信任请求里的类型和文件名，按文件内容判断真实类型，再由服务端决定扩展名：

```js
// 按文件头判断真实类型，返回统一的扩展名
function detectImageExt(buf) {
  if (buf.length > 8 && buf.subarray(0, 8).equals(Buffer.from('89504e470d0a1a0a', 'hex'))) return '.png'
  if (buf.length > 3 && buf[0] === 0xff && buf[1] === 0xd8 && buf[2] === 0xff) return '.jpg'
  if (buf.length > 6 && ['GIF87a', 'GIF89a'].includes(buf.subarray(0, 6).toString('latin1'))) return '.gif'
  if (buf.length > 12 && buf.subarray(0, 4).toString('latin1') === 'RIFF' && buf.subarray(8, 12).toString('latin1') === 'WEBP') return '.webp'
  return null
}
```

要读到文件内容，存储方式可以换成 `multer.memoryStorage()`，在路由里检测完再 `fs.writeFile` 写入，文件名用"时间戳-随机串 + 检测出的扩展名"。另外给 `/uploads` 的静态服务加一个响应头 `X-Content-Type-Options: nosniff`，就算以后多了一种漏网的类型，浏览器也不会自己去猜。如果上传目录和站点在同一个域名下，更稳妥的是把上传文件放到单独的静态域名。

顺带一提，文件名最后调用了 `.toLowerCase()`，所以 `A.PNG` 会存成 `.png`，这一点是没问题的。

## 字段名写错，返回的是 500

接口约定字段名是 `file`，代码里也写了 `if (!req.file) throw new HttpError(400, '请选择文件（字段名 file）')`。但这句只在"请求里根本没有文件"时才有机会执行。如果前端把字段名写成了 `image`，multer 会直接抛 `MulterError: Unexpected file field`，错误码是 `LIMIT_UNEXPECTED_FILE`。

实测结果是：

```text
字段名不是 file: 500 {"code":500,"msg":"服务器错误"}
```

原因在统一错误处理里：

```js
const status = err.status || (err.code === 'LIMIT_FILE_SIZE' ? 400 : 500)
const msg = err.code === 'LIMIT_FILE_SIZE' ? `文件不能超过 ${config.maxUploadMB}MB` : status === 500 ? '服务器错误' : err.message
```

这里只把 `LIMIT_FILE_SIZE` 当成 400，其他 MulterError 都落到了 500。前端联调时看到"服务器错误"，很容易以为是后端挂了，其实只是字段名不对。可以改成：只要是 MulterError 就返回 400，`LIMIT_UNEXPECTED_FILE` 时提示"字段名应为 file"。

## 5MB 的边界，前后端差了一点

前端 `before-upload` 的判断是 `f.size / 1024 / 1024 < 5`，后端 multer 的 `limits.fileSize` 是超过才拒绝。实测：

- 正好 5MB（5242880 字节）：后端返回 200，上传成功；
- 5MB 加 1 字节：后端返回 400，提示"文件不能超过 5MB"；
- 前端对正好 5MB 的文件算出 5 < 5 为 false，直接提示"图片不能超过 5MB"。

也就是说正好 5MB 的图片，走后台页面传不上去，直接调接口却能成功。影响不大，但提示文案写的是"不能超过"，用户会觉得莫名其妙。前端改成小于等于 5 就一致了。

## 上传失败时，后端给的原因被吞了

`fail` 回调固定提示"上传失败"。可后端其实给了具体原因：类型不对是"只支持 png/jpg/gif/webp 图片"，超大小是"文件不能超过 5MB"，没登录是 401 "请先登录"。el-upload 的 `on-error` 回调能拿到错误对象，可以把响应里的 msg 取出来再提示；遇到 401 时也应该像 admin/src/api/http.js 的响应拦截器那样清掉 token 并跳登录页，否则用户只会反复看到"上传失败"。

## 头像地址是用户自己提交的

用户端换头像在 client/src/pages/mine/mine.vue 的 `changeAvatar` 里：先 `upload` 拿到 `url`，再 `http.put('/auth/me', { avatar: url })`。但后端 server/src/routes/auth.js 保存时没有检查这个值：

```js
const { nickname, avatar, phone } = req.body || {}
getDb().prepare('UPDATE users SET nickname = COALESCE(?, nickname), avatar = COALESCE(?, avatar), phone = COALESCE(?, phone) WHERE id = ?').run(nickname ?? null, avatar ?? null, phone ?? null, req.user.id)
```

实测直接 PUT 一个 `javascript:alert(1)`，返回 200，再查 `/api/auth/me`，avatar 已经变成了这个字符串；换成外部网址同样能存进去；传一个 20 万字符的字符串也返回 200。后台列表和用户端页面都会把 avatar 放进图片地址里，至少应该限制成"以 /uploads/ 开头、扩展名在允许范围内、长度有上限"。

## 部署时别忘了 uploads 目录

仓库里的 .gitignore 有一行 `server/uploads/`，上传的文件不会进 git。Dockerfile 里声明了 `VOLUME ["/app/server/data", "/app/server/uploads"]`，用 Docker 部署时要把这个目录挂出来，否则容器重建后图片就没了，数据库里却还留着 `/uploads/...` 的路径，页面上就是一片裂图。

## 回头检查一遍

- 类型判断看文件头，不看请求里的 Content-Type
- 扩展名由服务端按检测结果决定，不沿用原文件名
- /uploads 响应加 nosniff，必要时放到独立域名
- MulterError 统一按 400 返回，字段名错误要给出明确提示
- 前后端大小边界保持一致
- 上传失败时把后端的 msg 显示出来，401 要跳登录
- 保存头像、封面地址时校验来源和长度

这些都是接口层面能直接验证的问题，拿 Postman 或者一段脚本就能复现，比在页面上点几下更容易发现问题。

仓库地址：https://github.com/MsNan/bishe-kit

我是涛哥，平时主要写 Vue 和 Node，这里记的是对着代码实际跑出来的结果。

</div>
