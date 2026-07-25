---
tags: [达芬奇, Edit, 界面]
status: learning
platform: mac
created: 2026-07-25
---

# 本节目标

认识 Edit 页面的分区与工作流，能说出每个区域干什么、彼此如何配合。

# 界面位置

底部页面导航点开 **Edit**。这是日常剪辑的主战场。

# 核心概念

Edit 页可拆成六块：

1. **素材管理区** — 找素材、特效、标题、转场
2. **预览区** — 源监视器 + 时间线监视器
3. **时间线控制区** — 选择 / 修剪 / 刀片 / 磁吸等工具
4. **时间线编辑区** — 真正摆片段的地方
5. **属性与辅助面板** — Inspector、Mixer、Metadata
6. **页面导航区** — 在 Media / Cut / Edit / … 之间切换

# Mermaid结构图

## Edit 页面分区

```mermaid
flowchart TB
    A[Edit 页面] --> B[素材管理区]
    A --> C[预览区]
    A --> D[时间线控制区]
    A --> E[时间线编辑区]
    A --> F[属性与辅助面板]
    A --> G[页面导航区]

    B --> B1[媒体池 Media Pool]
    B --> B2[特效库 Effects]
    B --> B3[标题 Titles]
    B --> B4[转场 Transitions]

    C --> C1[源监视器 Source Viewer]
    C --> C2[时间线监视器 Timeline Viewer]
    C --> C3[播放控制]

    D --> D1[选择工具 A]
    D --> D2[修剪工具 T]
    D --> D3[刀片工具 B]
    D --> D4[磁吸 N]
    D --> D5[链接选择]

    E --> E1[视频轨 V1 V2 V3]
    E --> E2[音频轨 A1 A2 A3]
    E --> E3[播放头]
    E --> E4[片段 Clip]

    F --> F1[检查器 Inspector]
    F --> F2[混音器 Mixer]
    F --> F3[元数据 Metadata]

    G --> G1[Media]
    G --> G2[Cut]
    G --> G3[Edit]
    G --> G4[Fusion]
    G --> G5[Color]
    G --> G6[Fairlight]
    G --> G7[Deliver]
```

## Edit 页面工作流

```mermaid
flowchart LR
    A[导入原始素材] --> B[媒体池整理]
    B --> C[拖入时间线]
    C --> D[粗剪]
    D --> E[精剪]
    E --> F[调整画面]
    F --> G[添加字幕和转场]
    G --> H[调整音频]
    H --> I[检查成片]
    I --> J[交付导出]
```

## 四个核心区域如何配合

```mermaid
sequenceDiagram
    participant M as 媒体池
    participant T as 时间线
    participant V as Viewer
    participant I as Inspector

    M->>T: 将素材拖入时间线
    T->>V: 显示播放头位置的画面
    T->>I: 选中一个片段
    I->>T: 修改缩放、位置、旋转等属性
    T->>V: 实时显示修改结果
```

## 最常用快捷键关系图

```mermaid
flowchart TD
    A[基础剪辑快捷键] --> B[播放控制]
    A --> C[工具切换]
    A --> D[编辑操作]
    A --> E[时间线辅助]

    B --> B1[Space 播放或暂停]
    B --> B2[J 倒放]
    B --> B3[K 停止]
    B --> B4[L 正放]
    B --> B5[左右方向键 逐帧移动]

    C --> C1[A 选择工具]
    C --> C2[T 修剪编辑模式]
    C --> C3[B 刀片工具]

    D --> D1[Command Z 撤销]
    D --> D2[Delete 删除]
    D --> D3[Command X 剪切]
    D --> D4[Command C 复制]
    D --> D5[Command V 粘贴]

    E --> E1[N 磁吸开关]
    E --> E2[Shift Z 适配整个时间线]
```

# 操作步骤

1. 打开达芬奇，新建或打开练习项目
2. 底部点到 **Edit**
3. 对照上方分区图，依次点开：媒体池、Effects、Inspector
4. 在时间线空白处点一下，确认预览区出现时间线监视器
5. 用 `A` / `T` / `B` / `N` 切换工具，观察工具栏高亮变化

# 快捷键

| 功能 | Mac |
|------|-----|
| 选择工具 | `A` |
| 修剪编辑模式 | `T` |
| 刀片工具 | `B` |
| 磁吸开关 | `N` |
| 播放 / 暂停 | `Space` |
| 倒放 / 停止 / 正放 | `J` / `K` / `L` |
| 逐帧移动 | `←` / `→` |
| 撤销 | `Command + Z` |
| 剪切 / 复制 / 粘贴 | `Command + X` / `C` / `V` |
| 适配整个时间线 | `Shift + Z` |

# 常见错误

- 在 Cut 页操作却以为在 Edit 页（底部导航看一眼）
- 源监视器与时间线监视器搞混：前者看素材，后者看成片时间线
- 工具停在刀片 `B` 却想拖动片段 → 先按 `A` 回选择工具

# 实操练习

- [ ] 指出媒体池、源监视器、时间线监视器、Inspector 各在哪
- [ ] 依次切换 `A` `T` `B` `N`，说出每个工具的用途
- [ ] 用自己的话复述「媒体池 → 时间线 → Viewer → Inspector」的配合关系

# 一句话总结

Edit 页就是：左边选料、中间预览、下面剪时间线、右边改属性。
