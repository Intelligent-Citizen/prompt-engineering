# prompt-engineering（6R 提示词工程 Skill）

一个可复用的提示词工程 Skill：把用户的零散需求、原始笔记、背景资料或一句话请求，整理成**可直接复制使用的高质量提示词**。

本仓库源自 [PMPai/Demo-Prompt](https://github.com/PMPai/Demo-Prompt/tree/main/prompt-engineering) 中的 `prompt-engineering` 目录，现独立发布于 `Intelligent-Citizen` 组织下，便于在多个 Agent 环境（WorkBuddy / OpenClaw / OpenAI Agents SDK 等）中复用。

---

## 核心方法：6R 框架

Skill 要求最终提示词**固定使用六个英文大写标题**，顺序不可增删：

| 段落 | 名称 | 作用 |
|------|------|------|
| **R**OLE | 角色 | 明确 AI 的专业身份、经验层级、思考方式、语气与服务对象 |
| **R**EQUEST | 任务 | 把目标、步骤、处理对象、判断标准与交付范围整理成清晰任务，复杂任务拆成编号步骤 |
| **R**ESOURCE | 资源 | 列出可用的文本、文件、数据、链接、工具、上下文；缺失时以占位符标明 |
| **R**ESTRAIN | 约束 | 写清禁止事项、风格边界、不可越过的范围；默认补充「不捏造事实、不确定要标注」等安全约束 |
| **R**ESULT | 结果 | 定义输出的形式、结构、语言、长度、格式、字段与可验收标准 |
| **R**EFERENCE | 参考 | 提供参考标准、范例或评判依据 |

这六段合称 **6R**，是把"想到什么就写什么"的裸提示词升级为"可执行、可验收、可复用"契约的骨架。

---

## 工作方式

- **默认不追问**：除非关键信息缺失到无法生成有效提示词，否则直接产出；不确定之处用 `[请补充...]` 之类的占位符标出。
- **语言跟随用户**：默认使用用户输入的语言；若用户指定语言、平台、模型或场景，则按指定处理。
- **只输出提示词本身**：除非用户明确要求解释、版本对比或评分。
- **重组而非搬运**：不把用户的零散原话简单堆砌，而是重组为明确的任务、边界、资源、输出格式与参考标准。

---

## 目录结构

```
prompt-engineering/
├── README.md              # 本文件
├── SKILL.md               # Skill 定义（frontmatter + 6R 完整规则）
└── agents/
    └── openai.yaml        # OpenAI Agents SDK 的界面元信息与默认提示词
```

---

## 安装与使用

### WorkBuddy / OpenClaw

将整个仓库目录复制到 Agent 的 skills 目录下，例如：

```bash
git clone https://github.com/Intelligent-Citizen/prompt-engineering.git
cp -r prompt-engineering ~/.workbuddy/skills/
# 或 OpenClaw
cp -r prompt-engineering ~/.openclaw/skills/
```

安装后，当用户提出"帮我写一个提示词""优化这段 prompt""把需求转成可复用的 AI 提示词"等请求时，Skill 会自动激活。

### OpenAI Agents SDK

`agents/openai.yaml` 提供界面显示名称、简述与默认提示词：

```yaml
interface:
  display_name: "提示词工程"
  short_description: "将用户零散需求整理成可直接复制使用的六段式高质量提示词"
  default_prompt: "Use $prompt-engineering to turn my rough request into a copy-ready six-section prompt."
```

---

## 示例

用户输入：

> 帮我写一个提示词，让 AI 读完一份会议记录后，整理成给老板看的一页摘要。

Skill 输出（6R 结构）：

```text
ROLE
你是一名资深管理顾问，擅长把冗长的会议讨论提炼为高层决策者可在 1 分钟内读完的要点。语气精炼、客观、结论先行。

REQUEST
阅读我提供的会议记录，完成以下工作：
1. 识别会议的核心议题与最终决议；
2. 提炼 3-5 条关键结论，每条一句话；
3. 列出待办事项，标注负责人与时间（若原文未提及则用占位符）；
4. 指出尚未达成共识或存在争议的问题。

RESOURCE
[粘贴会议记录全文]
如涉及数据图表，请一并提供或说明关键数字。

RESTRAIN
不要复述逐字对话；不要臆测原文未提及的负责人、时限或决议；不确定的信息用 [待确认] 标注；不要输出与决策无关的细节。

RESULT
输出一页摘要，包含四部分：核心议题、关键结论（3-5 条）、待办事项表（事项/负责人/时限）、待决问题。总长度控制在 400 字以内，使用中文，结论在前、依据在后。

REFERENCE
以"结论是否可直接支撑老板决策"为质量判断标准；摘要应做到无需回看原文即可掌握会议结果。
```

---

## 来源与授权

方法论与本 Skill 源自用户自有的提示词工程实践，最早收录于 `PMPai/Demo-Prompt` 仓库。本次为同一内容的独立发布，供个人与内部使用。
