# 遗忘曲线记忆（Operit 版）v1.0.2

把 dsh-ebbinghaus 那套模型搬到了 Operit 上，并加了「按对话 / 按角色卡分库」。

## 装

两种方式，任选：

1. Operit 里「包管理 → 导入」选 `/sdcard/Download/ebb-memory-v1.0.2.toolpkg`
2. 已经复制到 `Android/data/com.ai.assistance.operit/files/packages/` 了，重启 Operit 让它扫一遍

装完在包列表里叫「遗忘曲线记忆」，子包「遗忘曲线记忆工具」默认开启。

## 七个工具

| 工具 | 干什么 |
|---|---|
| `ebb_remember` | 记一条，重要度 1-5 |
| `ebb_recall` | 检索，按 R×重要度 排序，命中自动续命 |
| `ebb_review` | 复习，强度按 S×1.8×(0.8+0.2q)+0.5 涨 |
| `ebb_update` | 改内容/标签/重要度、手动归档、恢复、删除 |
| `ebb_stats` | 看概况：条数、平均 R、几条快淡忘 |
| `ebb_sweep` | 立刻跑一次遗忘归档 |
| `ebb_scope` | 作用域与参数管理 |

## 三种用法

默认是 **每个对话各一份**，不需要任何配置。

**想让同一张角色卡的所有对话共享一份**：
```
ebb_scope  action=set  mode=card
```

**只想服务某一个对话 / 某一张角色卡**（别的窗口调都调不到）：
```
ebb_scope  action=bind  target=chat   # 绑当前对话
ebb_scope  action=bind  target=card   # 绑当前角色卡
```

**之前的数据想搬过去**：
```
ebb_scope  action=migrate  from=chat:对话标题  to=card:角色卡名
```

解除绑定：`ebb_scope action=unbind`

## 参数

```
ebb_scope action=set curve=exponential   # 曲线
ebb_scope action=set curveK=1.5
ebb_scope action=set archiveR=0.12       # 越大越健忘
ebb_scope action=set archiveImportance=2 # 重要度高于它的永不自动归档
ebb_scope action=set sweepHours=6        # 0 = 关掉自动扫描
```

曲线五种：`exponential`（默认，该忘就忘）、`power`（尾巴长）、`hyperbolic`（最念旧）、`logarithmic`（几乎永久，记得同时调高 archiveR）、`gaussian`（先平后断崖）。

## 归档规则

三个条件同时满足才会沉底：

```
可提取度 R < archiveR  且  重要度 ≤ archiveImportance  且  从未复习过
```

重要度高的不会归档，复习过的不会归档。

## 数据存在哪

```
/sdcard/Download/Operit/data/ebb_memory/store.json
```

一个 JSON 文件，可以直接备份/搬运/手改。文件里有一个 `_credits` 字段，记录来源与适配者，请不要删除。

## 跟原版的区别

- 不需要 Node 和 SQLite，纯 JSON 文件
- 加了按对话 / 按角色卡分库
- 加了修改、删除、恢复归档（原版这三个都没有，归档了就捞不回来）
- 检索改成内存匹配，多关键词默认 AND，全不命中时退回 OR 并标注
- 「每 6 小时自动扫描」改成惰性触发：每次调用工具顺带检查，该扫才扫（沙盒没有常驻进程）

---

## 来源与署名

改编自开源项目 dsh-ebbinghaus：
https://github.com/Artemis9900/Ebbinghaus-Forgetting-Curve-Plugin

- 算法核心（记忆强度 S、可提取度 R、五种遗忘曲线、复习增益公式、归档三条件）来自原作者，遵循 MIT 协议；
- Operit 端适配：按对话 / 角色卡分库、JSON 本地存储、增删改、跨库迁移、惰性遗忘扫描。

```
License: MIT
Copyright (c) 2026 Artemis9900
Operit 版适配：JJ-CuNO32
协助适配：Amuse
```

仅作个人非商业使用。

**二次分发必须完整保留**：本文件、`LICENSE`、`CREDITS.md`、`packages/ebb_memory.js` 顶部的版权注释块、`manifest.json` 的 `author` 字段、以及 `store.json` 里的 `_credits` 字段。依据 MIT 协议，以上任何一项被删除或篡改，该分发即属未获授权的使用。
