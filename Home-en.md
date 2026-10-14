<!-- nav:top -->
<div align="right">

🌐 [简体中文](Home) · **English** · 📖 [README](https://github.com/obsidianplusplus/PandaGPT/blob/HEAD/README.en.md)

</div>
<!-- /nav:top -->

<div align="center">

# 🐼 PandaGPT Wiki

**A zero-command Minecraft AI agent that sees, remembers, looks things up and reminds you. Players just talk.**

Paper 26.3 · Java 25 · 15 model providers · 11 plugin integrations · 34 skills · 12 languages

</div>

---

## 🧭 Start here

| I am… | Read |
|---|---|
| 🆕 **A server owner installing it for the first time** | [Installation](Installation-en) → [Model Providers](Model-Providers-en) → [Configuration](Configuration-en) |
| 🎮 **Curious what players can do** | [Talking to Panda](Talking-to-Panda-en) → [Creative Features](Creative-Features-en) |
| 🧠 **Customising the agent** | [Agent & Tools](Agent-and-Tools-en) → [Skills & Prompts](Skills-and-Prompts-en) |
| 🔌 **Running lots of plugins** | [Plugin Integrations](Plugin-Integrations-en) |
| 🛡️ **Focused on safety, privacy and performance** | [Command Proposals](Command-Proposals-en) · [Privacy & Security](Privacy-and-Security-en) · [Performance](Performance-en) |
| 🛠️ **Contributing code** | [Development](Development-en) |

## 📚 All pages

### Getting started
- 📦 [Installation & Upgrading](Installation-en): drop in the JAR, add a key, official textures download themselves
- 🤖 [Model Providers](Model-Providers-en): OpenAI, Gemini, Claude, DeepSeek, Qwen, Kimi, GLM, Doubao and more (15 in total)
- 💬 [Talking to Panda](Talking-to-Panda-en): how the zero-command interface works, with lots of examples

### How it works
- 🧠 [Agent & Tools](Agent-and-Tools-en): the multi-step tool loop and all 60 tools
- 📜 [Skills & Prompts](Skills-and-Prompts-en): progressively disclosed skills and how to write your own
- 🔔 [Proactive Assistant](Proactive-Assistant-en): when Panda speaks up unprompted, and why it usually stays quiet
- 👁️ [Vision & Perception](Vision-and-Perception-en): raycast first-person reconstruction, object IDs, space and entity observation, place memory

### Gameplay & ecosystem
- ✨ [Creative Features](Creative-Features-en): ghost-block building previews, particle guidance, reminders, death recall, notes and more
- 🔌 [Plugin Integrations](Plugin-Integrations-en): Vault, PlaceholderAPI, LuckPerms, WorldGuard, Towny and more
- ⚡ [Command Proposals](Command-Proposals-en): how the agent runs commands only after the player confirms

### Operations
- ⚙️ [Configuration](Configuration-en): every `config.yml` option explained
- 🌍 [Languages](Languages-en): 12 built-in languages and custom translations
- 🔑 [Permissions & Admin](Permissions-and-Admin-en)
- 🚀 [Performance](Performance-en): per-tick budgets, load shedding and tuning
- 🛡️ [Privacy & Security](Privacy-and-Security-en)
- ❓ [FAQ](FAQ-en)
- 🛠️ [Development](Development-en)

## 🏗️ The big picture

```mermaid
flowchart LR
    P["🎮 Player<br/>panda what is this?"] --> A["🧠 Agent<br/>system prompt + skill catalog"]
    A -->|load_skill| S["📜 Skills"]
    A -->|tool calls| T["🛠️ 60 tools<br/>run on the main thread"]
    T --> W["🌍 World / inventory / memory"]
    T --> I["🔌 Plugin APIs"]
    T --> V["👁️ Vision reconstruction"]
    T -->|results & images| A
    A --> R["💬 A one- or two-sentence answer<br/>+ clickable confirm buttons"]
```

<!-- nav:bottom -->
---

<div align="center">

[📚 Contents](Home-en) &nbsp;·&nbsp; [📦 Installation](Installation-en) ➡️

</div>
<!-- /nav:bottom -->
