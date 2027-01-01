---
title: 'Python + Windows UI Automation 读微信 4.1 群消息：用一次截图判气泡颜色、用最长公共后缀做新消息对齐'
date: 2027-01-01
category: Python
tags: [Python, Windows, UIAutomation, 桌面自动化, 微信机器人]
description: '记录 wechat-group-bot 适配微信 4.1.8 UIA 树的两个核心设计：整屏单次截图按气泡 RGB 判发送者，以及用最长公共后缀对齐新消息并避免 is_self 漂移导致整屏重报。'
---

<div v-pre>

在 Windows 上用 Python + `uiautomation` 写本地微信群机器人时，最核心也最容易写崩的模块并不是「怎么发消息」，而是**怎么稳定读出当前消息列表，并且准确判断「哪条是自己发的」以及「哪些是本轮新增的」**。

前阵子在适配微信 4.1.8（`4.1.8.107`）时，踩了两个非常隐蔽的坑：一个是 UIA 树里根本读不到发送者头像和昵称，另一个是滚动列表导致同一条消息属性漂移、引发整屏 12 条消息重复上报。下面把这两个问题的排查过程和可运行代码整理出来。

---

## 一、微信 4.1.8 的 UIA 树结构：为什么点不了头像，也读不到昵称？

用 Inspect.exe 观察微信 4.1.8 的聊天窗口，消息列表容器的类名是 `mmui::RecyclerListView`，里面的子项主要有两类：

- `mmui::ChatTextItemView`：文本消息项
- `mmui::ChatItemView`：时间戳、系统提示等

坑就在 `mmui::ChatTextItemView` 上：**它是一个叶子节点**，`Name` 就是消息正文，底下没有任何子节点，切到 Raw 视图也一样。消息左侧/右侧的头像压根不是 UIA 控件，而是直接画在画布上的。

如果为了判断「是不是自己发的消息」去模拟点击头像弹资料卡，不仅慢、会抢焦点，还会频繁弹出小窗。

### 解法：一轮轮询只截一次图，按气泡 RGB 颜色判定

实测微信 4.1.8 默认主题下：
- 自己发的消息气泡是绿色：`(157, 242, 159)`
- 别人发的消息气泡是灰白色：`(238, 238, 240)`

注意不要对每条消息各截一次图，那样一屏 15 条消息就会触发 15 次位图拷贝。正确做法是在每轮 `read_visible` 里，**对整个 `msg_list` 控件只截一次图**，然后所有消息项共用这张位图取像素点：

```python
import uiautomation as uia

MSG_LIST_CLASS = "mmui::RecyclerListView"
TEXT_ITEM_CLASS = "mmui::ChatTextItemView"
PLAIN_ITEM_CLASS = "mmui::ChatItemView"

SELF_BUBBLE_RGB = (157, 242, 159)
PEER_BUBBLE_RGB = (238, 238, 240)
COLOR_TOLERANCE = 40


def _rgb_close(a, b, tol=COLOR_TOLERANCE):
    return all(abs(a[i] - b[i]) <= tol for i in range(3))


class _Shot(object):
    """消息区的一次截图，一轮 poll 只截一次，所有消息共用。"""

    def __init__(self, control):
        self.bmp = None
        self.left = 0
        self.top = 0
        try:
            r = control.BoundingRectangle
            self.left, self.top = r.left, r.top
            self.bmp = uia.Bitmap.FromControl(control)
        except Exception:
            self.bmp = None

    def pixel(self, x, y):
        """传入屏幕坐标，返回 (R, G, B)；失败返回 None。"""
        if self.bmp is None:
            return None
        try:
            argb = self.bmp.GetPixelColor(int(x - self.left), int(y - self.top))
            if argb is None:
                return None
            return ((argb >> 16) & 0xFF, (argb >> 8) & 0xFF, argb & 0xFF)
        except Exception:
            return None
```

扫描每条消息矩形区域内的水平色块，找出最宽的一段连续相近色（宽度至少 30px，过滤掉文字笔画和边框干扰），再和 `SELF_BUBBLE_RGB` / `PEER_BUBBLE_RGB` 做容差比对：

```python
if best is None or best[0] < 30:
    return None
color = best[1]
if _rgb_close(color, SELF_BUBBLE_RGB):
    return True
if _rgb_close(color, PEER_BUBBLE_RGB):
    return False
return None
```

这样整屏判定零点击、不抢焦点、不弹窗，耗时也极低。

---

## 二、新消息判定：为什么不能用 Set / 内容指纹去重？

很多人写轮询机器人时，习惯维护一个 `seen = set()` 存消息文本的 hash，新读到的文本不在 `seen` 里就当成新消息。这在群聊里会立刻出两个问题：

1. **同一个人连发两条一样的话**（比如连续发两个「收到」或「1」），第二条会被指纹直接吞掉。
2. **向上滚看历史消息再滚回来**，如果缓存上限淘汰了旧指纹，历史消息会重新触发回复。

### 解法：保留完整可见序列，用「最长公共后缀」对齐

把上一轮可见消息列表 `previous` 和本轮 `current` 当成两个序列，找最大的 `k` 使得 `previous[-k:] == current[:k]`，那么 `current[k:]` 就是本轮真正新增的消息：

```python
def diff_new(previous, current):
    """
    用最长公共后缀对齐：
        previous:  A B C D
        current:      C D E F   -> 新增 E F
    previous 为 None 表示首轮建基线，返回空列表。
    """
    if previous is None or not current:
        return []

    prev_keys = [m.key() for m in previous]
    cur_keys = [m.key() for m in current]

    max_k = min(len(prev_keys), len(cur_keys))
    for k in range(max_k, 0, -1):
        if prev_keys[-k:] == cur_keys[:k]:
            return current[k:]
    # 完全对不上（如切换了会话或列表被整体刷新），返回 None 让上层重建基线
    return None
```

这种做法有三个明显好处：
- **重复内容不会丢**：`[A, B, D]` 变成 `[B, D, D]`，`k = 2`，新增精确落到最后一个 `D`。
- **虚拟化裁剪不受影响**：`RecyclerListView` 顶部旧消息滚出视口时，尾部依然能对齐。
- **切错窗口不会刷屏**：完全对不上时返回 `None`，由上层记录 warning 并重建基线，而不是把整屏旧消息当新消息群发回复。

---

## 三、一个真实踩过的隐蔽大坑：对齐键里绝不能放 `is_self`

写完上面两套逻辑后，实测中遇到过一次诡异事故：**群里只是正常滚了一条新消息，机器人突然把整屏 12 条旧消息全部重新上报了一遍**。

排查日志发现，当时最上面那条消息正好滚到了视口边缘，气泡被裁剪了一半，导致 `_detect_is_self` 上一轮返回 `True`，这一轮因为可见色块宽度不足 30px 返回了 `None`。

最初我们把 `is_self` 也写进了比较键 `(kind, is_self, content)`，结果同一条消息两轮的 key 不相等，最长公共后缀直接断掉！

修正后，`Message.key()` **只保留 `(self.kind, self.content)`**，绝不包含 `is_self` 或动态时间戳：

```python
class Message(object):
    __slots__ = ("content", "is_self", "kind", "sender", "rect", "id")

    def __init__(self, content, is_self, kind="text", sender=None, rect=None):
        self.content = content
        self.is_self = is_self
        self.kind = kind      # "text" / "system"
        self.sender = sender
        self.rect = rect
        self.id = None

    def key(self):
        # 绝不能包含 is_self：气泡滚到视口边缘被裁剪时会变成 None，
        # 键一变对齐就断，整屏会被当成新消息重报。
        return (self.kind, self.content)
```

另外还有一个细节：`mmui::ChatItemView`（比如「10:15」这种时间戳或系统提示）虽然机器人一律不回复，但**读取时必须保留在可见序列里**。如果把它过滤掉，当两条相同文本之间新插入一个时间戳时，序列结构会错位；把它以 `kind="system"` 留在序列中参与对齐，消费阶段再跳过 `system` 类型，稳定性会高很多。

---

## 四、小结

Windows 桌面端 UIA 自动化没有官方事件推送，稳定性的关键就在于「少交互（只读不点）、可退化（截不到图返回 None）、对齐键严格稳定（不含易漂移属性）」。

这套消息读取与对齐模块已整理在开源项目 `wechat-group-bot` 的 `wxui/messages.py` 中，完全免费开源，有需要做 Windows 本地微信自动化的同学可以直接参考：
https://github.com/MsNan/wechat-group-bot

—— 涛哥

</div>
