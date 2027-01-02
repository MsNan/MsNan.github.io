---
title: '零依赖 Node.js 写一个自托管 IP 纯净度检测服务：IPv4/IPv6 CIDR 位运算、多源众数仲裁与证据链打分'
date: 2027-01-02
category: 后端与网络
tags: [Node.js, 网络安全, CIDR, IPv6, 后端]
description: '拆解零依赖 Node.js 自托管 IP 查询与纯净度检测服务 ipcheck：IPv4/IPv6 CIDR 位运算、云厂商官方段与 Tor 列表、多源众数投票与可解释证据链打分。'
---

<div v-pre>

平时排查代理节点、风控误杀或者服务器出口归属时，经常要查一个 IP 的归属地、ASN、是不是云厂商机房段、有没有进 Tor 出口列表。在线站虽然不少，但要么限频严重，要么只告诉你一个“黑盒风险分”，不说明依据，批量查几十个 IP 更是动不动弹验证码。

干脆自己用 **Node.js (>=18) 零第三方依赖** 写了一个可自托管的 IP 查询与纯净度检测服务（`ipcheck`），只用内置的 `http`、`dns.promises`、`net` 和全局 `fetch`。写下来发现，真正容易踩坑的并不是调接口，而是 **CIDR 位运算边界、多数据源冲突仲裁，以及把“黑盒打分”变成可解释的证据链**。

---

## 一、零依赖实现 IPv4 / IPv6 CIDR 匹配：小心 JS 的 `<< 32` 陷阱

要判断一个 IP 是不是私有/保留地址，或者有没有命中 AWS、Google Cloud、Oracle 官方公布的云厂商 IP 段，核心是 `inCidr(ip, cidr)`。

IPv4 可以转成 32 位无符号整数做掩码比对，但 JavaScript 里有个非常经典的坑：**位移操作符 `<<` 只取右侧操作数的低 5 位（模 32）**。也就是说，当掩码长度 `b === 0` 时，`~0 << (32 - 0)` 实际算的是 `~0 << 0`，结果是 `-1`（全 1）而不是 `0`，会把 `0.0.0.0/0` 判错。所以必须单独对 `b === 0` 短路返回 `true`，并且用 `>>> 0` 强制转无符号整数。

IPv6 是 128 位，直接用 `BigInt` 处理最省心，但别忘了两种缩写形式：
1. `::` 连续零段压缩（可能出现在开头、中间或末尾）；
2. IPv4 映射地址，例如 `::ffff:192.0.2.128`，末尾一段带点分十进制，需要先拆成两个 16 位十六进制段再拼回 8 段。

```js
const net = require('net')

function ip4n(ip) {
  return ip.split('.').reduce((a, b) => a * 256 + +b, 0)
}

function ip6big(ip) {
  const [h, t] = ip.split('::')
  const a = h ? h.split(':') : []
  const b = t !== undefined ? (t ? t.split(':') : []) : []
  // 兼容 ::ffff:192.0.2.128 这类末尾带 IPv4 的写法
  if (b.length && b[b.length - 1].includes('.')) {
    const v = ip4n(b.pop())
    b.push((v >>> 16).toString(16), (v & 0xffff).toString(16))
  }
  const fill = t !== undefined ? Array(8 - a.length - b.length).fill('0') : []
  return [...a, ...fill, ...b].reduce(
    (x, y) => (x << 16n) + BigInt(parseInt(y || '0', 16)),
    0n
  )
}

function inCidr(ip, cidr) {
  const [base, bits] = cidr.split('/')
  const b = +bits
  if (net.isIPv4(ip) && net.isIPv4(base)) {
    if (b === 0) return true
    const m = (~0 << (32 - b)) >>> 0
    return ((ip4n(ip) & m) >>> 0) === ((ip4n(base) & m) >>> 0)
  }
  if (net.isIPv6(ip) && net.isIPv6(base)) {
    const m = ((1n << BigInt(b)) - 1n) << BigInt(128 - b)
    return (ip6big(ip) & m) === (ip6big(base) & m)
  }
  return false
}
```

有了 `inCidr`，第一步就可以在查任何外部 API 之前，先把私有与保留段短路掉——除了常见的 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`，还把运营商级 NAT（`100.64.0.0/10`）、链路本地（`169.254.0.0/16`）、基准测试段（`198.18.0.0/15`，很多代理软件的 Fake-IP 就在这里）以及 IPv6 的 `fc00::/7`、`fe80::/10` 都加了进去：

```js
function isPrivate(ip) {
  if (net.isIPv4(ip)) {
    return [
      '10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16', '127.0.0.0/8',
      '100.64.0.0/10', '169.254.0.0/16', '0.0.0.0/8', '224.0.0.0/4',
      '240.0.0.0/4', '198.18.0.0/15',
    ].some((c) => inCidr(ip, c))
  }
  return ['fc00::/7', 'fe80::/10', '::1/128', '::/128', 'ff00::/8'].some((c) =>
    inCidr(ip, c)
  )
}
```

---

## 二、启动时拉取权威本地数据集：云厂商官方 IP 段 + Tor 出口

很多第三方 IP 库对“是不是机房 IP”判断滞后，但三大云厂商和 Tor 项目其实都公开了实时维护的官方清单：

- AWS：`https://ip-ranges.amazonaws.com/ip-ranges.json`（含 IPv4 `prefixes` 与 `ipv6_prefixes`）
- Google Cloud：`https://www.gstatic.com/ipranges/cloud.json`
- Oracle Cloud：官方 region JSON
- Tor Project：`https://check.torproject.org/torbulkexitlist`（纯文本，一行一个出口 IP，直接存进 `Set` 做 O(1) 查询）

服务启动时异步拉一次放内存 `DS.cloud` 和 `DS.tor`，每个请求用 `AbortSignal.timeout(15000)` 控制超时；即便某一个源在当前网络下拉取失败，也不影响服务启动和其他数据源工作。

---

## 三、多源并发查询 + 众数仲裁，解决单库 GeoIP 漂移

单一 GeoIP 库经常出现“广播段归属漂移”（比如一个欧洲注册的 ASN 广播到了美国机房，A 库报 DE，B/C/D 库报 US）。

在 `analyze(ip)` 里，把 `ipinfo`、`ipwhois`、`ipapiis`、`ipapi`、`RIPE Stat`（同时查 `network-info`、`rir-stats-country`、`whois`、`as-overview`）以及可选的 `proxycheck` / `AbuseIPDB` / `IPQS` 用 `Promise.all` 并发发出去，同时用 `dns.reverse(ip)` 查反向解析 PTR 记录。

每个源统一用 `j(url, { t })` 包装：超时或非 2xx 不抛异常，而是返回 `{ __err: ... }`；没配 Key 的收费源返回 `{ __skip: ... }`。这样单个源挂掉绝不会拖垮整次查询。

拿到结果后，国家、城市和 ASN 不盲信某一家，而是用众数函数 `mode()` 做投票仲裁，同时把一致率（`agree / total`）和各源原始值保留下来：

```js
const mode = (a) => {
  const c = {}
  a.filter(Boolean).forEach((x) => (c[x] = (c[x] || 0) + 1))
  const e = Object.entries(c).sort((a, b) => b[1] - a[1])
  return e.length
    ? { value: e[0][0], agree: e[0][1], total: a.filter(Boolean).length, all: c }
    : null
}
```

ASN 名称则优先取权威的 `RIPE Stat`（`as-overview` 的 `holder`），查不到再回退到 GeoIP 源里的 `org` 字段。

---

## 四、可解释的“证据链打分”：机房 vs 住宅，每条加分都说清楚

比起只吐一个“风险分 78”，排查问题时我更想知道**为什么**被判成机房或住宅。所以代码里把所有信号拆成带权重的证据条目 `ev[]`，分别累计机房分 `dc` 和住宅/运营商分 `res_`：

1. **硬证据（权重 60）**：命中 AWS / GCP / Oracle 官方 CIDR 清单，直接记录命中的具体网段和区域；
2. **ASN / 组织名特征（权重 30）**：用正则区分云厂商/IDC 关键词（`HOSTING_KW`）和电信/宽带运营商关键词（`ISP_KW`），注意只有“含机房关键词且不含运营商关键词”才加机房分，减少误伤；
3. **VPN / 代理商关键词（权重 40）**：组织名命中常见 VPN/代理服务商；
4. **反向解析 rDNS 特征（权重 15）**：PTR 域名里带 `ec2 / compute / vps / cloud / static` 偏机房，带 `dyn / dsl / dhcp / ppp / ftth / 1-2-3-4` 偏家庭宽带动态池；
5. **Tor 出口 Set 命中**：直接标明 Tor 出口节点。

每一条命中都会 `ev.push({ k, w, t })`，前端界面直接把证据链摊开展示，人眼一扫就能判断是不是误判。

---

## 五、10 行搞定有界 TTL 内存缓存

外部免费源普遍有 QPS 限制，批量查或者反复刷新很容易触发 429。用一个基于 `Map` 的简单 TTL 缓存，利用 JS `Map` 保持插入顺序的特性，超过 5000 条时顺手删掉最老的一条（FIFO 淘汰），10 行代码就能防内存无限增长：

```js
const cache = new Map()
function cget(k) {
  const v = cache.get(k)
  return v && v.exp > Date.now() ? v.val : null
}
function cset(k, val, ttl = 3600e3) {
  cache.set(k, { val, exp: Date.now() + ttl })
  if (cache.size > 5000) cache.delete(cache.keys().next().value)
}
```

---

## 小结

整套服务没有 `node_modules`，装完 Node 18+ 直接 `node server.js` 就能在本地或内网 VPS 跑起来，支持单 IP 查询、批量查询和环境变量按需接入 AbuseIPDB / IPQS。自己写一遍最大的收获是：IP 归属和纯净度本来就不是非黑即白的单一字段，把权威段、多源投票和证据链拆开展示，排查效率比看单一黑盒分数高得多。

源码已开源，欢迎按需自部署或补充更多数据源：https://github.com/MsNan/ipcheck

</div>
