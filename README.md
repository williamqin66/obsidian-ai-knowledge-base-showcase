# 知野 · AI-Native Obsidian Knowledge Base

> 这是从一套长期使用的私人知识库中抽离出的公开展示版：保留系统设计、AI 协作规则与少量脱敏示例，不包含真实私人资料。

![知野知识地貌](99%20Assets/Images/zhino-knowledge-landscape.png)

## 它展示什么

这不是一个“把文件堆进文件夹”的笔记模板，而是一套让人和 AI 长期协作的知识维护系统：

- 用 `00 Inbox → 10 Sources → 20 Wiki → 30 MOC` 把采集、证据、综合和导航拆成不同责任层。
- 原始来源保持不可擅改，AI 的总结与推理进入 Wiki，并尽量回链到证据。
- 通过 `AGENTS.md`、可复用 Prompt、模板和 Git 历史，让跨会话维护保持一致、可审计、可回滚。
- 首页把知识本身放在第一屏，后台管理与维护入口放到后面。
- Ingest 与 Lint 采用“先检查、再修改、最后验证”的工作流，避免自动化制造结构化噪音。

## 系统结构

```mermaid
flowchart LR
  A[外部资料] --> B[00 Inbox\n临时入口]
  B -->|明确授权后 ingest| C[10 Sources\n不可擅改的证据]
  C --> D[20 Wiki\nAI 综合知识]
  D --> E[30 MOC\n导航与上下文]
  F[AGENTS.md + Prompts] -.治理.-> B
  F -.治理.-> C
  F -.治理.-> D
  G[Git] -.审计与回滚.-> C
  G -.审计与回滚.-> D
```

```text
00 Inbox/        临时采集入口；不会自动进入知识层
10 Sources/      原始证据，按内容性质分类
20 Wiki/         跨来源综合后的可复用知识
30 MOC/          领域地图与首页导航
40 Projects/     阶段性项目和交付
90 System/       模板、Prompt、日志与机器状态
99 Assets/       图片和附件
AGENTS.md        AI 维护规则与安全边界
```

## 可以直接查看的内容

- [`30 MOC/Home.md`](30%20MOC/Home.md)：知识优先的 Obsidian 首页。
- [`AGENTS.md`](AGENTS.md)：人机协作、来源保护、引用与 Git 安全规则。
- [`90 System/Prompts/Ingest.md`](90%20System/Prompts/Ingest.md)：从 Inbox 到 Wiki 的可复用入库流程。
- [`90 System/Prompts/Lint.md`](90%20System/Prompts/Lint.md)：断链、重复、孤立页和证据质量检查。
- [`20 Wiki/AI/自主智能体的权限治理.md`](20%20Wiki/AI/%E8%87%AA%E4%B8%BB%E6%99%BA%E8%83%BD%E4%BD%93%E7%9A%84%E6%9D%83%E9%99%90%E6%B2%BB%E7%90%86.md)：经脱敏重写的示例 Wiki。
- [`20 Wiki/Economics/平台交叉补贴的评估框架.md`](20%20Wiki/Economics/%E5%B9%B3%E5%8F%B0%E4%BA%A4%E5%8F%89%E8%A1%A5%E8%B4%B4%E7%9A%84%E8%AF%84%E4%BC%B0%E6%A1%86%E6%9E%B6.md)：跨领域分析框架示例。

## 本地预览

1. 下载或克隆仓库。
2. 在 Obsidian 中选择“打开本地库”。
3. 打开 `30 MOC/Home.md`。
4. 如需首页动态表格，安装并启用 Dataview；Obsidian Bases 可用于 `.base` 视图。
5. 在“外观 → CSS 代码片段”中启用 `personal-ai-home`。

## 公开版隐私边界

公开仓库不包含私人 Vault 的原始 Git 历史，也不包含真实 Inbox、完整剪藏、读书高亮、私人批注、项目内容、运行日志、机器状态、账号信息、Token 或插件本地数据。示例 Source 与 Wiki 均为公开版专用的重写内容。

更完整的发布边界见 [`PRIVACY.md`](PRIVACY.md)。
