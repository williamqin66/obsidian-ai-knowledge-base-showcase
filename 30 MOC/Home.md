---
type: moc
title: 知野
aliases:
  - Home
  - 知识中心
updated: 2026-08-28
tags:
  - moc
  - home
cssclasses:
  - personal-ai-home
  - wide
  - bases-wide
  - bases-plain
---

> [!home-cover]
> ![[99 Assets/Images/zhino-knowledge-landscape.png|知野 · 知识地貌]]
>
> # 知野
>
> 把读过的、想过的和仍未想明白的，放在同一片视野里。

## 此刻生长

> [!home-grid]
> > [!domain-ai] [[30 MOC/AI|AI · 智能与行动]]
> > 从模型能力走向目标、工具、权限、审计与人类确认。
> >
> > [[20 Wiki/AI/自主智能体的权限治理|自主智能体的权限治理]]
>
> > [!domain-economics] [[30 MOC/Economics|Economics · 激励与信任]]
> > 用单位经济、交叉补贴和依赖关系理解平台生态。
> >
> > [[20 Wiki/Economics/平台交叉补贴的评估框架|平台交叉补贴的评估框架]]
>
> > [!domain-general] [[30 MOC/General|General · 方法与连接]]
> > 让采集、证据、综合和导航各自承担清晰责任。
> >
> > [[20 Wiki/General/知识摄入的分层原则|知识摄入的分层原则]]

## 一眼之间

> [!home-dashboard]
> > [!home-kpi] 知识存量
> > ```dataview
> > TABLE WITHOUT ID length(rows) AS "知识页"
> > FROM "20 Wiki"
> > WHERE type = "wiki"
> > GROUP BY true
> > ```
> > 持续生长的知识页
>
> > [!home-kpi] 证据源
> > ```dataview
> > TABLE WITHOUT ID length(rows) AS "Sources"
> > FROM "10 Sources"
> > GROUP BY true
> > ```
> > 可追溯的证据输入
>
> > [!home-kpi] 门外候读
> > ```dataview
> > TABLE WITHOUT ID length(rows) AS "Inbox"
> > FROM "00 Inbox"
> > GROUP BY true
> > ```
> > 尚未进入知识层

## 新叶

![[30 MOC/Bases/Home Knowledge.base#新叶]]

## 未竟之问

![[30 MOC/Bases/Home Knowledge.base#未竟之问]]

## 阅读流

![[30 MOC/Bases/Home Sources.base#新近收藏]]

## 行动与幕后

> [!home-utility-grid]
> > [!projects] [[40 Projects/Projects|手边事 · 正在做的事]]
> > 阶段性目标与交付在这里展开，成熟知识再回流到 Wiki。
>
> > [!system] 幕后 · 如何运转
> > [[AGENTS|维护规则]] · [[README|框架说明]] · [[90 System/Prompts/Ingest|Ingest]] · [[90 System/Prompts/Lint|Lint]]
