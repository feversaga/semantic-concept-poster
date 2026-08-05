# semantic-concept-poster

把单个汉字、词语、词组、短句或字母组合的**语义、情绪与文化联想**，转译成极简、强隐喻、强排版的高级概念海报。

## 特性

- **语义优先**：先提炼主题文字的核心张力，再构造一个"一眼读懂、值得回味"的视觉隐喻
- **标题即骨架**：核心标题占画面 40%–70%，作为构图第一视觉层，而不是普通文字覆盖层
- **统一视觉语言**：拼贴 / 丝网印刷 / 石版印刷 / 版画质感，限色板、克制留白
- **自动成图**：直接调用图像生成工具完成海报，支持 16:9、4:5、3:4、2:3、1:1 画幅

## 使用

触发方式（任一）：

- "为『沉默』做一张概念海报。"
- "把『越界』的精神状态视觉化，3:4。"
- "用字母 `EXIT` 设计一张极简艺术海报。"
- "主题是『温柔的暴力』，生成展览感海报。"

## 安装（跨平台兼容）

本 skill 使用标准的 `SKILL.md`（YAML frontmatter: `name` + `description`）格式，**WorkBuddy 与 Codex CLI 可直接共用同一份文件**，无需任何格式转换。

### WorkBuddy

```bash
git clone https://github.com/feversaga/semantic-concept-poster.git \
  ~/.workbuddy/skills/semantic-concept-poster
```

### Codex CLI

```bash
git clone https://github.com/feversaga/semantic-concept-poster.git \
  ~/.codex/skills/semantic-concept-poster
```

> 说明：`agents/openai.yaml` 是 Codex 生态的 Agent 展示配置（display_name / short_description / default_prompt），WorkBuddy 会忽略该文件，仅读取 `SKILL.md`；Codex 同时读取两者。两份平台的 SKILL.md 完全一致，改一处即双端生效。

## 目录结构

```
semantic-concept-poster/
├── SKILL.md          # 技能主文件（工作流 + 输出规范）
└── agents/
    └── openai.yaml   # Agent 展示配置
```
