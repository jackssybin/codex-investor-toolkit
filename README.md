# codex-investor-toolkit

> 一个金融科技码农的投资决策辅助工具集。
> **不荐股、不喊单、不承诺收益。**
> 只做一件事：**用 Codex 帮你把"凭感觉下单"改成"凭流程下单"。**

作者：不看盘的程序员

---

## 这是什么

一套可以在 [Codex CLI](https://github.com/openai/codex) 里直接跑的 **Skill 集合**，
每个 skill 对应我小红书上的一期内容。你把 skill 装到 `~/.codex/skills/` 目录，Codex 就会在你需要的时候自动调用它。

**核心哲学**：散户和机构差的不是信息，是**决策流程**。
机构下单要过 5 道系统，散户只过一道——情绪。这个仓库就是把机构那 5 道系统的一部分，搬到你的电脑上。

---

## Skill 列表

| Skill | 作用 | 对应笔记 |
|---|---|---|
| [`investor-guard`](./skills/investor-guard) | 下单前拦截器：审问你 3 个问题，回答不合格禁止下单 | 🅰️1 |
| (后续持续更新) | | |

---

## 快速开始

### 1. 安装 Codex CLI
参见 [Codex 官方文档](https://developers.openai.com/codex/cli)。

### 2. 安装本仓库的 skill
```bash
git clone https://github.com/YOUR_NAME/codex-investor-toolkit.git
cp -r codex-investor-toolkit/skills/* ~/.codex/skills/
# Windows: copy skills/investor-guard 到 %USERPROFILE%\.codex\skills\
```

### 3. 触发使用
在 Codex 里对话时说：
> "我想买 XX 股票 / 基金，帮我过一遍下单前检查"

Codex 会自动调用 `investor-guard` skill，逐条审问你。

---

## 红线

- ❌ 不告诉你买什么、卖什么
- ❌ 不承诺任何收益
- ❌ 不透露非公开信息
- ✅ 只做**决策流程**和**心理学**层面的辅助

---

## License

MIT

## 免责声明

本工具仅用于个人决策流程辅助，不构成投资建议。所有投资决策与后果由使用者本人承担。
