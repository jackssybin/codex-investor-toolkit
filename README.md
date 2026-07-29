# codex-investor-toolkit

> 🛑 **散户和机构差的从来不是信息，是流程。**
>
> 作者：[不看盘的程序员](https://www.xiaohongshu.com) — 小红书同名
>
> 金融科技开发 8 年，不上班的时候在研究"人在钱面前为什么会犯蠢"。

---

## 这是什么

一套可以在 [Codex CLI](https://github.com/openai/codex) 里直接跑的 **Skill 集合**。
每个 skill 对应我一篇小红书笔记。你把 skill 装到 `~/.codex/skills/` 目录，
Codex 会在你每次想下单时自动审问你。

**机构下单前要过 5 道系统，散户只过 1 道——情绪。**
这个仓库就是把机构那 5 道系统的一部分，搬到你的电脑上。

---

## Skill 列表

| Skill | 状态 | 作用 | 对应笔记 |
|---|---|---|---|
| [`investor-guard`](./skills/investor-guard) | ✅ 已完成 | 下单前 3 道审问 + 24h 冷却机制 | 🅰️1 下单前拦截器 |
| `trade-journal-review` | 🚧 计划中 | 用 Codex 分析你的交易记录，揪出心理偏见 | 🅰️6 3 年数据揪偏见 |
| `daily-brief` | 🚧 计划中 | 每天早 8 点，Codex 自动生成个人财经晨报 | 🅰️4 财经晨报 |
| `buffett-rules` | 🚧 计划中 | 巴菲特 60 年信件提炼的 12 条决策规则 | 🅰️2 巴菲特 12 规则 |

---

## 快速开始

### 1. 安装 Codex CLI
```bash
npm install -g @openai/codex
# 或参见 https://developers.openai.com/codex/cli
```

### 2. 安装本仓库的 skill
```bash
git clone https://github.com/jackssy/codex-investor-toolkit.git
# macOS / Linux
cp -r codex-investor-toolkit/skills/* ~/.codex/skills/

# Windows
# 复制 skills\investor-guard 到 %USERPROFILE%\.codex\skills\
```

### 3. 使用
在 Codex 里说：

> "我想买 XX，帮我过一遍下单前检查"

Codex 自动触发 `investor-guard`，逐条审问你。

---

## 一次真实的审问

```
用户：我想买 XX，帮我过一下。

Codex：
审问 1 · 动机溯源
→ 刚刷到 3h，昨天不想买 → FOMO 高危

审问 2 · 下跌演练
→ 跌 10% 拿住 / 跌 30% 就割 → 预案自相矛盾

审问 3 · 仓位边界
→ 5 万 / 占 40% / 没写止损 → 重仓警告

综合建议：24 小时冷却，推迟下单。
```

[完整审问示例 →](./examples/demo-run.md)

---

## 设计哲学

### 不做的
- ❌ 不告诉你买什么、卖什么
- ❌ 不预测涨跌方向
- ❌ 不承诺任何收益
- ❌ 不透露非公开信息

### 做的
- ✅ 审问你的决策流程
- ✅ 识别你的心理偏见
- ✅ 给你 24 小时冷静期
- ✅ 把每次决策存档，帮你发现自己亏钱的模式

---

## 路线图

- [x] investor-guard — 下单前拦截器
- [ ] trade-journal-review — 交易记录心理偏见分析
- [ ] daily-brief — 个人财经晨报自动生成
- [ ] buffett-rules — 巴菲特 12 条决策规则 skill
- [ ] penalty-system — 追涨杀跌自动罚款系统
- [ ] fund-rebalancer — 基金调仓辅助决策

---

## 我需要你的反馈

如果你用了 `investor-guard`，去小红书那条笔记下面告诉我：
1. 它拦下过你几次？
2. 哪道审问最能让你冷静？
3. 你还想要什么功能？

小红书账号：**不看盘的程序员**（点我主页置顶笔记就是这篇）

---

## License

MIT

## 免责声明

⚠️ 本工具仅用于个人决策流程辅助，**不构成投资建议**。
所有投资决策与后果由使用者本人承担。
使用本工具前，请确认你已阅读并理解 [behavioral biases 清单](./skills/investor-guard/assets/biases.md)。
