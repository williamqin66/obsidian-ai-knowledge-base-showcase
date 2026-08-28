# 知野

> 一套由 Obsidian、Git 和 AI Agent 共同驱动的个人知识系统。

![知野知识地貌](99%20Assets/Images/zhino-knowledge-landscape.png)

「知野」关注一个常见的知识管理问题：收藏越来越容易，真正能反复使用的知识却没有同步增长。文章、书摘和临时想法散落在不同入口里；如果只做归档，最后得到的仍然是一堆很少再打开的文件。

项目将 AI 放在知识维护环节：人负责选择资料、提出问题和作最终判断，AI 负责搜索、分类、综合、链接和持续维护。重点不是一次生成多少笔记，而是让知识在长期使用中逐渐变得更清楚、更可靠。

## 项目概览

| 项目 | 内容 |
| --- | --- |
| 设计与实现 | 信息架构、AI 工作流、内容规范、首页设计、Git 维护机制 |
| 技术栈 | Obsidian、Markdown、Bases、Dataview、Git、Codex |
| 当前版本 | V1，已完成核心框架、动态首页和维护流程 |
| 系统规模 | 7 个采集入口、5 类来源、4 个动态 Base 视图、2 套维护工作流 |

## 要解决的问题

知识库真正难的不是收集，而是后续维护：

- 新资料进入得很快，但分类和消化跟不上。
- 原文、摘录和 AI 总结容易混在一起，时间久了无法判断依据。
- 不同会话中的 AI 会采用不同写法，重复页面和断链逐渐增加。
- 页面数量增长后，首页往往先变成管理后台，而不是知识入口。

「知野」把这些问题拆到不同层处理，让每一层只承担一种主要责任。

## 系统如何工作

```mermaid
flowchart LR
  A[外部资料] --> B[00 Inbox\n等待判断]
  B -->|Ingest| C[10 Sources\n原始证据]
  C --> D[20 Wiki\n综合知识]
  D --> E[30 MOC\n导航与关系]
  F[AGENTS.md + Prompts] -.维护规则.-> B
  F -.维护规则.-> C
  F -.维护规则.-> D
  G[Git] -.版本记录.-> C
  G -.版本记录.-> D
```

```text
00 Inbox/        接收 RSS、网页、书摘、视频字幕和手动资料
10 Sources/      保存可追溯的原始证据
20 Wiki/         沉淀跨来源、可继续生长的知识页
30 MOC/          组织领域地图与首页导航
40 Projects/     承载阶段性目标和交付
90 System/       保存模板、Prompt、日志和运行规则
99 Assets/       管理图片与附件
AGENTS.md        约束 AI 的修改范围与维护方式
```

## 五个设计决定

### 1. 原文和综合分开

`10 Sources/` 保留出处和原始内容，`20 Wiki/` 承担总结、比较和推理。这样既能继续加工知识，也能随时回到证据。

### 2. 收藏不等于入库

内容先进入 Inbox。只有在确认值得保留之后，才会进入 Sources 和 Wiki。这一步刻意保留人工判断，避免自动化把低价值信息快速变成结构化噪音。

### 3. 先找旧页面，再建新页面

AI 在创建 Wiki 前必须搜索文件名、标题、别名、正文标题和 MOC。一个概念尽量只保留一个 canonical page，减少重复和冲突。

### 4. 首页先展示知识

首页的第一屏是正在生长的领域、知识页和问题。Inbox、Sources、Projects 与系统维护入口放在后面，避免把知识库做成数据库后台。

### 5. 维护过程可以追溯

`AGENTS.md` 固化长期规则，Ingest 与 Lint Prompt 负责重复流程，Git 记录每次变化。AI 不只需要“写得出来”，还要知道什么时候不该改、改完如何验证。

## 当前成果

- 建立 7 个采集入口：Newledge、RSS、Bilibili、Apple Books、Web、Mobile 和 Manual。
- 按资料性质划分 Clippings、Papers、Books、Documents 和 Notes 五类来源。
- 完成首页、知识地图、动态统计、近期内容与开放问题视图。
- 建立 Ingest 和 Lint 两套 AI 维护流程，覆盖来源保护、重复检查、引用、断链和 Git 校验。
- 用三组知识页验证结构能够承载 AI、经济学与知识管理等不同主题。

## 从哪里开始看

- [`30 MOC/Home.md`](30%20MOC/Home.md)：知识优先的 Obsidian 首页。
- [`DESIGN.md`](DESIGN.md)：问题定义、职责分工与关键取舍。
- [`AGENTS.md`](AGENTS.md)：人机协作、来源保护、引用与 Git 安全规则。
- [`90 System/Prompts/Ingest.md`](90%20System/Prompts/Ingest.md)：从 Inbox 到 Wiki 的可复用入库流程。
- [`90 System/Prompts/Lint.md`](90%20System/Prompts/Lint.md)：断链、重复、孤立页和证据质量检查。
- [`20 Wiki/AI/自主智能体的权限治理.md`](20%20Wiki/AI/%E8%87%AA%E4%B8%BB%E6%99%BA%E8%83%BD%E4%BD%93%E7%9A%84%E6%9D%83%E9%99%90%E6%B2%BB%E7%90%86.md)：AI 主题知识页。
- [`20 Wiki/Economics/平台交叉补贴的评估框架.md`](20%20Wiki/Economics/%E5%B9%B3%E5%8F%B0%E4%BA%A4%E5%8F%89%E8%A1%A5%E8%B4%B4%E7%9A%84%E8%AF%84%E4%BC%B0%E6%A1%86%E6%9E%B6.md)：跨领域分析框架示例。

## 本地运行

1. 克隆仓库并在 Obsidian 中打开根目录。
2. 打开 `30 MOC/Home.md`。
3. 安装并启用 Dataview，以显示首页动态统计。
4. 在“外观 → CSS 代码片段”中启用 `personal-ai-home`。
5. 使用 Obsidian Bases 查看卡片、列表和图表视图。

## 名字

「知野」不是一张整理完毕的知识目录。它更像一片持续生长的地貌：有已经连成路径的部分，也有仍然空白、等待下一次阅读和思考的地方。
