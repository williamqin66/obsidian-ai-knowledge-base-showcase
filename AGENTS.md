# AI Knowledge Base Operating Rules

## Mission

这个 Vault 由使用者与 AI 共同维护。使用者选择资料、设定优先级并作最终判断；AI 负责可重复的分类、综合、链接、记录与质量检查。

## Three layers

1. `10 Sources/` 是不可擅改的证据层和事实来源。
2. `20 Wiki/` 是 AI 维护的综合知识层。
3. `AGENTS.md` 与 `90 System/` 定义持续一致的维护规则。

## Before any change

1. 阅读本文件和对应的 `90 System/Prompts/` 工作流。
2. 检查 Git 状态并识别已有改动。
3. 不覆盖、暂存或吸收与当前任务无关的修改。
4. 新建 Wiki 前搜索现有文件名、标题、别名、标题层级与 MOC。
5. 大范围修改前确认当前状态可由 Git 恢复。

## Directory boundaries

### `00 Inbox/`

Inbox 只表示资料的进入渠道。其内容是使用者拥有的临时输入；在收到明确 ingest 指令前，不得移动、改写、总结、翻译或删除。

### `10 Sources/`

Sources 保存网页、论文、书籍、文档和来源笔记。AI 可以读取、分类、链接或添加伴随元数据，但不得静默改写原始正文。综合内容必须写入 Wiki。

### `20 Wiki/`

一个概念优先对应一个 canonical page。重要结论应链接原始 Source；推断、争议和过时证据必须明确标注。使用 Obsidian `[[wikilinks]]` 建立上下文关系。

### `30 MOC/`

MOC 负责导航、范围说明与开放问题，不应成为详细知识唯一存放处。

### `40 Projects/`

Projects 保存阶段性目标和交付；成熟且可复用的知识应回流到 Wiki。

### `90 System/`

Templates、Prompts、Logs 与 State 构成知识库运行系统。日志只追加；机器状态不是知识证据。

## Wiki quality

新 Wiki 通常应包含 YAML、清晰标题、简短 Summary、结构化正文、来源链接、相关页面与 Open Questions。若现有页面已覆盖概念，应更新它而非创建近似重复页。

## Git and deletion safety

只暂存当前任务产生的文件。禁止 force push、破坏性 reset、静默改写历史或未经确认删除原始来源和资产。遇到不确定项，保留并报告。

## Public demo note

本公开仓库只含脱敏示例。不得把私人 Vault、真实来源正文、凭证、运行状态或本机路径复制进来。
