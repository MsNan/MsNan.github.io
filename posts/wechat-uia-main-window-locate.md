---
title: '用 UI Automation 找 Windows 微信主窗口的 3 个坑：类名会变、托盘小窗同名、重启后句柄不报错只返回空'
date: 2026-12-23
category: 后端
tags: [Python, Windows, UI Automation, 自动化]
description: 'Windows 微信 4.x 桌面端自动化中用 UI Automation 定位主窗口的三个实战坑：类名不固定、托盘/登录小窗同名、重启后旧句柄静默返回空，及 WM_GETOBJECT 探测与验活代码。'
---

<div v-pre>

在 Windows 上基于 UI Automation（`uiautomation`）做微信桌面端自动化时，最容易让人低估的其实是第一步：**找到微信主窗口，并确认它一直活着**。

写 Demo 时往往一行 `uia.WindowControl(ClassName='...', Name='微信')` 就能跑通，但挂在后台跑上几天，遇到微信重启、切号、最小化到托盘或者升级版本，就会接连遇到三个很隐蔽的问题。下面按我在 `wechat-group-bot` 里实际踩过的坑逐一拆开。

## 坑一：主窗口类名不止一种，写死一个重启就失联

最初我以为微信 4.x 的主窗口类名固定是 `mmui::MainWindow`，结果在同一台 Windows 机器上，不同启动和登录状态下，顶层窗口的 `ClassName` 实测出现过两种：

- `mmui::MainWindow`
- `Qt51514QWindowIcon`

如果代码里写死只认其中一种，平时跑得好好的，一旦微信重启或重新登录，程序就会一直报找不到窗口。

稳妥的做法是把已知主窗口类名放进元组，遍历桌面根节点（`uia.GetRootControl().GetChildren()`）按特征匹配，而不是靠单一类名硬找：

```python
MAIN_WINDOW_CLASSES = ("mmui::MainWindow", "Qt51514QWindowIcon")
```

## 坑二：登录窗、托盘小窗可能同类名且同名，必须加尺寸门槛

光看 `ClassName in MAIN_WINDOW_CLASSES` 且 `Name == "微信"` 还是不够。微信的登录确认窗、托盘弹出的小窗口，在系统眼里可能也是同一个类名、标题同样叫「微信」。

如果直接取遍历到的第一个匹配节点，很容易抓到一个宽高只有两三百像素的小窗，后面去找聊天列表节点全都是空的。

解决方式很简单：加一个最小尺寸门槛，并在所有命中的候选窗口里挑面积最大的那个：

```python
MIN_MAIN_WIDTH = 500
MIN_MAIN_HEIGHT = 400

def find_main_window(check_accessibility=True):
    root = uia.GetRootControl()
    best = None
    best_area = 0
    for child in root.GetChildren():
        try:
            cls = str(child.ClassName or "")
            name = str(child.Name or "")
            rect = child.BoundingRectangle
        except Exception:
            continue
        if cls not in MAIN_WINDOW_CLASSES:
            continue
        if name != "微信":
            continue
        w, h = rect.width(), rect.height()
        if w < MIN_MAIN_WIDTH or h < MIN_MAIN_HEIGHT:
            continue
        if w * h > best_area:
            best, best_area = child, w * h
```

注意遍历顶层窗口时一定要对单个 `child` 包 `try/except`：Windows 桌面随时有临时弹窗或 UWP 悬浮窗在销毁，读到一半属性失效很常见，不能让一个无关窗口把整轮查找炸掉。

## 坑三：把「窗口没找到」和「无障碍接口被关」混成一种错

找到主窗口后，不要直接开始扫控件树。微信 4.1.13 及以上版本有一个致命变化：主窗口句柄还在、标题还是「微信」、尺寸也正常，但窗口本身不再响应 `WM_GETOBJECT` 无障碍消息。

如果上层不做区分，只会看到「读不到聊天列表」，然后傻等重试。其实用 `ctypes` 发一条 `WM_GETOBJECT`（`0x003D`，`lParam = OBJID_CLIENT = 0xFFFFFFFC`）就能在几毫秒内区分开：

```python
import ctypes

_OBJID_CLIENT = 0xFFFFFFFC
_WM_GETOBJECT = 0x003D

def _has_accessibility(hwnd):
    try:
        return int(ctypes.windll.user32.SendMessageW(
            hwnd, _WM_GETOBJECT, 0, ctypes.c_long(_OBJID_CLIENT).value))
    except Exception:
        return 0
```

实测结果差异非常明确：
- 微信 4.1.8.107：返回值非 0（实测为 49275 / 49280），UIA 树可读。
- 微信 4.1.13.12：返回值为 0，说明窗口没有实现无障碍接口，换任何 UIA 库都读不到内容。

因此在 `find_main_window()` 里我专门拆成两种异常：
- 找不到符合条件的窗口 -> 抛 `WeChatNotRunning`，调用方可以退避等待（也许微信正在重启或刚最小化到托盘）。
- 找到窗口但 `_has_accessibility(hwnd) == 0` -> 抛 `AccessibilityUnavailable`，直接明确提示版本不支持，不再无意义重试。

## 顺手补一个：重启后的旧引用验活

还有一个常驻进程必踩的细节：微信退出再重新打开后，进程里原先缓存的那个 `Control` 引用就失效了。麻烦的是，访问失效的 UIA 元素并不总是立刻抛异常，很多时候它只是静默返回空列表，导致机器人看起来「还在跑，但再也收不到新消息」。

所以在每轮轮询前，主动做一次轻量验活，发现失效就立刻重新调用 `find_main_window()`：

```python
def is_alive(control):
    if control is None:
        return False
    try:
        return bool(control.Exists(0, 0)) and str(control.Name or "") == "微信"
    except Exception:
        return False
```

`Exists(0, 0)` 把超时和重试次数都设为 0，不会拖慢主循环；只要返回 `False`，就丢掉死引用重新定位窗口，把「窗口失联」和「真的没新消息」彻底分开。

这套窗口定位与健康检查逻辑完整代码在 `wxui/window.py` 里，项目完全免费开源：https://github.com/MsNan/wechat-group-bot

</div>
