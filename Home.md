<!-- nav:top -->
<div align="right">

🌐 **简体中文** · [English](Home-en) · 📖 [README](https://github.com/obsidianplusplus/PandaGPT/blob/HEAD/README.md)

</div>
<!-- /nav:top -->

<div align="center">

# 🐼 PandaGPT Wiki

**零命令的 Minecraft AI Agent：能看、能记、会查、会提醒，玩家只需要说话。**

Paper 26.3 · Java 25 · 15 家模型服务商 · 11 个插件集成 · 34 个技能 · 12 种语言

</div>

---

## 🧭 从这里开始

| 我是… | 推荐阅读 |
|---|---|
| 🆕 **第一次安装的服主** | [安装与升级](Installation) → [模型服务商](Model-Providers) → [配置参考](Configuration) |
| 🎮 **想知道玩家能做什么** | [和 Panda 对话](Talking-to-Panda) → [创意功能](Creative-Features) |
| 🧠 **想定制 Agent 行为** | [Agent 与工具](Agent-and-Tools) → [技能与提示词](Skills-and-Prompts) |
| 🔌 **服务器装了很多插件** | [插件集成](Plugin-Integrations) |
| 🛡️ **关心安全、隐私与性能** | [命令提案](Command-Proposals) · [安全与隐私](Privacy-and-Security) · [性能](Performance) |
| 🛠️ **想参与开发** | [开发指南](Development) |

## 📚 全部页面

### 入门
- 📦 [安装与升级](Installation)：放入 JAR、填写密钥、自动下载官方纹理，三分钟上手
- 🤖 [模型服务商](Model-Providers)：OpenAI、Gemini、Claude、DeepSeek、通义千问、Kimi、智谱、豆包等 15 家
- 💬 [和 Panda 对话](Talking-to-Panda)：零命令的交互方式与大量对话示例

### 核心机制
- 🧠 [Agent 与工具](Agent-and-Tools)：多步工具调用循环与 60 个工具一览
- 📜 [技能与提示词](Skills-and-Prompts)：渐进式披露的技能系统，以及如何编写自己的技能
- 🔔 [主动式助手](Proactive-Assistant)：Panda 什么时候会主动开口，又为什么常常保持安静
- 👁️ [视觉与感知](Vision-and-Perception)：射线重建第一人称画面、对象编号、空间与实体观察、地点记忆

### 玩法与生态
- ✨ [创意功能](Creative-Features)：幽灵建筑预览、粒子导航、提醒、死亡回溯、笔记等
- 🔌 [插件集成](Plugin-Integrations)：Vault、PlaceholderAPI、LuckPerms、WorldGuard、Towny 等
- ⚡ [命令提案](Command-Proposals)：Agent 如何在玩家确认后代为执行命令

### 运维
- ⚙️ [配置参考](Configuration)：`config.yml` 每一项的含义
- 🌍 [多语言](Languages)：12 种内置语言与自定义翻译
- 🔑 [权限与管理命令](Permissions-and-Admin)
- 🚀 [性能](Performance)：每 tick 预算、负载退让与调优
- 🛡️ [安全与隐私](Privacy-and-Security)
- ❓ [常见问题](FAQ)
- 🛠️ [开发指南](Development)

## 🏗️ 一图看懂

```mermaid
flowchart LR
    P["🎮 玩家<br/>panda 帮我看看这是什么"] --> A["🧠 Agent<br/>系统提示 + 技能目录"]
    A -->|load_skill| S["📜 技能"]
    A -->|调用工具| T["🛠️ 60 个工具<br/>主线程执行"]
    T --> W["🌍 世界 / 背包 / 记忆"]
    T --> I["🔌 外部插件 API"]
    T --> V["👁️ 视觉重建"]
    T -->|结果与图片| A
    A --> R["💬 一两句回答<br/>+ 可点击的确认按钮"]
```

<!-- nav:bottom -->
---

<div align="center">

[📚 目录](Home) &nbsp;·&nbsp; [📦 安装与升级](Installation) ➡️

</div>
<!-- /nav:bottom -->
