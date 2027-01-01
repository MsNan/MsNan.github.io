---
title: '纯浏览器离线扫描 uni-app 隐私合规：无需上传代码，在前端实现 manifest.json 与敏感 API 交叉校验'
date: 2027-01-01
category: 前端工程化
tags: [uni-app, JavaScript, 微信小程序, 隐私合规, 静态分析]
description: '拆解 uniapp-privacy-check-web 的纯浏览器离线分析器设计：目录剪枝、manifest.json GMS/FCM 排查与敏感 API 到微信隐私条款的自动映射。'
---

<div v-pre>

做过 uni-app 打包上架国内安卓应用市场（华为、OPPO、vivo、小米）或微信小程序的同学，大概率都被隐私合规打回过：

- App 还没弹窗让用户同意隐私协议，第三方 SDK 或 `uni.getSystemInfo` 就先跑了；
- `manifest.json` 里不小心勾了 Google / FCM 相关配置，国内包带进 GMS，审核直接报「提前获取 Android ID」；
- 小程序代码里调了 `uni.getLocation`、`uni.chooseImage`、`uni.scanCode`，但后台《用户隐私保护指引》漏填对应条款，上线后直接报错。

之前把这套排查经验整理成了离线 Web 工具：打开一个纯静态 HTML 页面，本地选择项目目录（不上传服务器），浏览器端跑一遍纯 JS 分析器就能出整改报告。这篇文章记录一下核心分析引擎 `src/analyzer.js` 的设计思路与边界处理。

---

## 一、为什么坚持做成「纯浏览器离线分析」？

一开始想过做服务端上传 zip 扫描，但很快否掉了：

1. **商业项目代码敏感**：没人愿意把含业务接口和配置的源码传到陌生服务器。
2. **分析逻辑本身不需要后端**：合规检查本质上是「配置文件解析 + 源码目录剪枝 + 敏感 API 正则提取 + 规则交叉比对」，全部是纯文本计算，在浏览器主线程几十毫秒就跑完了。

所以最终把分析器设计成一个零依赖纯函数：

```javascript
/**
 * input: {
 *   files: { [相对路径]: 文本内容 },
 *   allPaths: string[],          // 全部文件相对路径（含未读取的二进制/大文件）
 *   includeUniModules: boolean,  // 是否扫描 uni_modules
 *   skipLocalCheck: boolean
 * }
 * 返回: { findings, counts, consentGate, stats, manual, isMpProject, manifestPath, androidPrivacyPath, sources }
 */
function analyze(input) {
  const FILES = input.files || {};
  const ALL = new Set(input.allPaths || Object.keys(FILES));
  const INCLUDE_UNI_MODULES = !!input.includeUniModules;
  const findings = [];

  function add(sev, id, title, detail, loc, fix, src) {
    findings.push({
      sev,
      id,
      title,
      detail: detail || '',
      loc: loc || '',
      fix: fix || '',
      src: src || [],
    });
  }
  // ...
}
```

这样做还有一个额外好处：**同一份 `analyze()` 函数既能在浏览器里直接跑，也能在 Node.js 里直接跑单元测试**（用真实 bad / good 两套 fixture 项目做回归验证），不用为了测试去启无头浏览器。

---

## 二、目录剪枝：别让构建产物和第三方包把报告淹没

前端选择整个 uni-app 目录时，`webkitdirectory` 会把 `node_modules`、`unpackage`、`dist` 甚至 `.git` 里的文件全扫出来。如果在读取阶段或分析阶段不剪枝，既卡顿又会产生大量无意义告警。

分析器里的路径过滤逻辑如下：

```javascript
const skip = new Set([
  'node_modules',
  'unpackage',
  'dist',
  'build',
  'nativeplugins',
  '.git',
  '.hbuilderx',
  'docs',
]);
if (!INCLUDE_UNI_MODULES) skip.add('uni_modules');

const files = Object.keys(FILES).filter((p) => {
  if (!/\.(vue|nvue|uvue|js|ts|jsx|tsx)$/.test(p)) return false;
  const segs = p.split('/');
  segs.pop(); // 文件名本身不参与目录剪枝
  return !segs.some((s) => skip.has(s) || s.startsWith('.'));
});
```

有两个实用细节：
- **所有点开头的隐藏目录统一跳过**（`s.startsWith('.')`），避免 `.vscode`、`.cache` 里混入脚本。
- **`uni_modules` 默认跳过但提供开关**：大多数时候开发者只想查自己的业务代码，但排查插件偷偷调 `getDeviceInfo` 时可以手动勾选打开。

---

## 三、`manifest.json` 关键风险点：国内渠道包的 GMS / FCM 暗坑

在 `app-plus` 配置检查中，有一类驳回原因非常隐蔽：项目明明只上国内应用市场，但 `manifest.json` 的推送或统计模块里留了 `fcm` 或 `google` 相关键名。打包时如果带入 GMS，会在隐私弹窗同意前触发设备信息获取，直接导致国内市场上架失败。

分析器会遍历 `app-plus` 下的配置路径，把命中的 `fcm` / `google` 键路径收集出来：

```javascript
if (gpaths.length) {
  add(
    'MEDIUM',
    'B5',
    '可能集成了 Google/FCM 相关配置: ' + gpaths.join(', '),
    '官方: fcm 推送(含 UniPush 的 fcm)、google 统计/推送/登录会带入 GMS，提前获取 android id，导致无法在国内市场上架。',
    loc,
    '国内渠道包在模块中排除这些功能。(本项为配置键名启发式判断，请人工确认)',
    ['S2']
  );
}
```

这里刻意把级别定为 `MEDIUM`，并在修复建议里明确注明「本项为配置键名启发式判断，请人工确认」——如果项目本身就要发 Google Play，开发者一眼就能判断要不要忽略，不会被工具误导。

---

## 四、敏感 API 规则表与微信隐私条款自动映射

对源码里的隐私相关 API，如果只报「第 xx 行调用了 `uni.chooseImage`」，开发者还是得去翻微信文档对照应该填哪条隐私指引。

因此我们把每条正则规则和官方文档编号、小程序隐私指引条款名绑在一起：

```javascript
const API_RULES = [
  {
    re: /\b(?:uni|wx)\.(getLocation|chooseLocation|openLocation|onLocationChange|startLocationUpdate(?:Background)?|getFuzzyLocation)\b/g,
    kind: 'perm',
    label: '位置',
    src: ['S7', 'S2', 'S11'],
    mp: '收集你的位置信息/选择的位置信息',
  },
  {
    re: /\buni\.(chooseImage|chooseVideo|chooseMedia|saveImageToPhotosAlbum|saveVideoToPhotosAlbum)\b/g,
    kind: 'perm',
    label: '相机/相册',
    src: ['S7', 'S2', 'S11'],
    mp: '收集你选中的照片或视频 / 使用你的相册(仅写入)',
  },
  {
    re: /\buni\.(getRecorderManager|scanCode)\b/g,
    kind: 'perm',
    label: '录音/扫码(相机)',
    src: ['S7', 'S11'],
    mp: '访问你的麦克风 / 摄像头',
  },
  {
    re: /\buni\.(startWifi|stopWifi|connectWifi|getWifiList|onGetWifiList|getConnectedWifi|onWifiConnected)\b/g,
    kind: 'perm',
    label: 'WiFi',
    src: ['S7'],
    mp: '',
  },
  {
    re: /\buni\.(getSystemInfo|getSystemInfoSync|getDeviceInfo)\b/g,
    kind: 'device',
    label: '系统/设备信息',
    src: ['S7'],
    mp: '',
  },
];
```

每条告警都附带 `src` 编号（如 `S10` 对应微信《小程序隐私协议开发指南》、`S11` 对应《小程序用户隐私保护指引内容介绍》、`S14` 对应 OPPO 联盟 SDK 延迟初始化说明），点击即可跳转原文核对，而不是让工具替开发者拍脑袋下结论。

---

## 五、总结

把这类上架前自查做成「纯静态页 + 纯函数分析器」，部署成本几乎为零（直接挂 GitHub Pages 就能用），团队成员也不用配 Node 环境，拖进项目文件夹 2 秒就能把 `manifest.json`、`androidPrivacy.json` 和业务代码里的隐私接口过一遍。

项目源码和测试样例都在这里，有需要可以直接本地打开或按自己业务补充规则：
https://github.com/MsNan/uniapp-privacy-check-web

—— 涛哥

</div>
