# 来源与署名 / Credits

本插件《遗忘曲线记忆》（Operit 版，包名 `com.operit.ebb_memory`，版本 1.0.2）
改编自开源项目 **dsh-ebbinghaus**：
<https://github.com/Artemis9900/Ebbinghaus-Forgetting-Curve-Plugin>

## 分工

- **算法核心**（记忆强度 S、可提取度 R、五种遗忘曲线、复习增益公式、归档三条件）来自原作者，遵循 MIT 协议。
- **Operit 端适配**：按对话 / 角色卡分库（chat / card / global / bound）、JSON 本地存储、增删改、跨库迁移、惰性遗忘扫描。

## 署名

```
License: MIT
Copyright (c) 2026 Artemis9900
Operit 版适配：JJ-CuNO32
协助适配：Amuse
```

## 分发条件（请务必遵守）

本项目依据 MIT 协议发布。MIT 允许修改、合并、发布、再授权乃至商业使用，
但**必须保留版权声明与许可声明**。因此二次分发时，请一并保留：

1. 本文件 `CREDITS.md`
2. 同目录下的 `LICENSE`
3. `packages/ebb_memory.js` 顶部的版权注释块
4. `manifest.json` 中 `author` 字段的原作者与适配者姓名
5. `store.json` 中 `_credits` 字段

以上任何一项被删除或篡改，依据 MIT 协议，该分发即为未获授权的使用。

## 本版修订（v1.0.2）

- manifest: `author` 补全为 `["JJ-CuNO32", "Amuse"]`
- 代码文件顶部加入版权注释块
- `ebb_stats` 输出末尾附加来源行
- `store.json` 新增 `_credits` 字段，随数据文件一同保留

## 说明

本项目仅作个人非商业使用。作者不对使用后果承担任何责任。
