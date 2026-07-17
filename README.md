# 中文绩效产出助手

一个低负担、结果导向的中文绩效写作工作流。你不用先整理提纲，只要用语音把半年或一年的工作讲出来，AI 会负责追问关键细节、搭建框架，并在你确认后生成可直接使用的绩效正文。

核心流程：

`语音讲述 → 关键追问 → 框架确认 → 正文产出 → 精简修订`

## 它解决什么问题

- 不知道从哪里开始：先说，不要求先填表或写提纲。
- 工作很多但重点不清：按业务价值和个人贡献重新排序。
- 只有过程、缺少结果：追问前后变化、数据口径、代表案例与复用价值。
- 容易把团队结果写成个人成果：明确区分“项目整体结果”和“本人负责部分”。
- 数据还没找齐：统一标为 `🟨XX`，不编造，也不阻塞写作。
- 文字太密、套话太多：结论式标题，重点项目多写，过程动作自然分点。

## 两种使用方式

### 方式一：安装为 Agent Skill

适合支持 Agent Skills / `SKILL.md` 的 AI 工具。复制完整的 [`write-performance-review-cn`](write-performance-review-cn/) 文件夹到对应的 Skills 目录即可。

常见位置：

- Codex：`~/.codex/skills/write-performance-review-cn/`
- Claude Code：`~/.claude/skills/write-performance-review-cn/`
- VS Code / GitHub Copilot（项目级）：`.github/skills/write-performance-review-cn/`
- 其他兼容 Agent Skills 的工具：按其文档选择技能目录，核心入口均为 `SKILL.md`

安装后可以直接说：

> 帮我写 H1 绩效。我想先用语音讲，你来追问、出框架，确认后再成稿。

`agents/openai.yaml` 只用于部分 OpenAI/Codex 界面展示；其他工具即使忽略它，也不影响核心 Skill 使用。

### 方式二：复制通用提示词

如果同事使用 ChatGPT、Claude 网页版、Gemini、DeepSeek，或其他暂不支持 Skill 安装的聊天型 AI，直接打开 [`prompts/universal-prompt.md`](prompts/universal-prompt.md)，复制全文作为首条提示词即可。

语音入口取决于所用产品：有麦克风按钮就直接口述；没有时可用电脑或手机系统听写，也可以粘贴零散笔记。语音的价值不是形式本身，而是降低“先整理再表达”的负担，让背景、难点和关键判断更容易被保留下来。

## 推荐使用方法

1. 把 Skill 装进工具，或复制通用提示词。
2. 用语音自由讲述，想到哪里讲到哪里，可分多段发送。
3. 讲完后说“我讲完了”。
4. 回答 AI 每轮 1–3 个关键追问；不知道的数据可以直接说不知道。
5. 先确认模块、权重和案例归属，再让 AI 写正文。
6. 最后一轮只反馈：哪里说大了、说小了、漏了，或不像自己的语言。

## 文件结构

```text
.
├── README.md
├── prompts/
│   └── universal-prompt.md
└── write-performance-review-cn/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── conversation-and-output-patterns.md
```

## 设计原则

- 先识别“改变了什么”，再决定怎么分模块。
- 结果优先于动作，个人贡献优先于泛化协同描述。
- 不平均分配篇幅，最重要的项目占最大权重。
- 同一案例可以承担不同证据，但不重复计算贡献。
- 数字未知就留 `🟨XX`；支持高亮的编辑器中可替换为真正的黄色高亮。
- 最终稿应当可以直接复制，而不是一份还需要用户二次重写的分析报告。

## 标准说明

本项目的 Skill 采用开放的 Agent Skills 目录规范：一个包含 `SKILL.md` 的文件夹，可按需附带 `references/`、`scripts/` 或其他资源。不同产品的安装位置可能不同，请以对应产品的最新文档为准。

- [Agent Skills 开放规范](https://openagentskills.dev/docs/specification)
- [VS Code：Agent Skills 使用说明](https://code.visualstudio.com/docs/agent-customization/agent-skills)
