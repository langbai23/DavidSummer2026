# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Echos — 2D 交互叙事 / 心理悬疑游戏。玩家调查朋友之死，逐渐揭露自己才是凶手的真相。5 章 + 3 结局，单次通关 30–45 分钟。完整设计见 [Docs/GAME_DESIGN.md](Docs/GAME_DESIGN.md)。

**Unity 2D · URP 17.4.0 · C# · New Input System**

## Unity 工作流

本项目无 CLI 构建命令，所有开发在 Unity Editor 内进行：

- **运行游戏**：在 Unity Editor 中点击 Play 按钮
- **运行测试**：Unity Editor → Window → General → Test Runner
- **构建**：File → Build Settings → Build
- **场景入口**：`Assets/Scenes/SampleScene.unity`（唯一已注册到 Build Settings 的场景）

编辑 `.cs` 文件后，Unity 会自动重新编译；无需手动触发。

## 架构概览

代码尚在 W1 阶段（仅有文件夹结构，无脚本），计划围绕以下系统构建：

### Scripts 分层

```
Assets/Scripts/
├── Core/        # GameManager、SceneLoader、全局事件总线
├── Managers/    # DialogueManager、ClueManager、AudioManager（单例）
├── Dialogue/    # 对话数据结构、对话流程驱动
├── Story/       # 章节流程、结局判定逻辑
├── UI/          # 对话框、线索板、信件界面控制器
├── Characters/  # NPC 数据与交互
├── Audio/       # BGM/SFX 播放封装
└── Utils/       # 工具类
```

### 数据层（ScriptableObject）

所有游戏数据存于 `Assets/Data/`，以 ScriptableObject 资产形式存在：

- `Data/Dialogues/Chapter0X/` — 每章对话树数据
- `Data/Characters/` — NPC 信息
- `Data/Story/` — 章节配置、结局条件
- `Data/Variables/` — 跨场景持久化的运行时变量（线索收集状态等）
- `Data/Items/` — 线索/物品数据

### 场景结构

- `Scenes/Chapters/` — 5 个章节场景（待创建）
- `Scenes/Menus/` — 主菜单、结局场景
- `Scenes/Test/` — 开发测试用隔离场景

## 关键约束

来自设计文档的硬性范围限制，写代码时不要扩展超出：

- 每章仅 1 个场景 + 1 个 NPC 对话
- 结局分支最多 3 个
- 不做复杂角色动画、不做音频混音系统、不做地图自由探索

## 已安装的关键包

| 包 | 用途 |
|---|---|
| `com.unity.ai.assistant 2.11.0-pre.1` | Unity AI 助手（1000 credits 可用） |
| `com.unity.inputsystem 1.19.0` | 新版输入系统（用此，不用旧 Input Manager） |
| `com.unity.ugui 2.0.0` | UI Toolkit / uGUI |
| `com.unity.timeline 1.8.12` | 用于过场/转场序列 |
| `com.unity.2d.animation 14.0.4` | 2D 骨骼动画 |

## Git

Remote：`git@github.com:langbai23/DavidSummer2026.git`（SSH 已配置）
