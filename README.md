# resume-skill · 双语简历 Skill

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

本项目及作者个人全部开源项目均采用 MITNC-1.0（MIT + No Claude）许可证。
This project and all of the author's open-source projects are licensed under MITNC-1.0 (MIT + No Claude).

为完全不知道简历是什么的人做的中英双语简历 skill。模板站解决好看，AI 解决写满，这个 skill 先解决三件事：投给谁、什么算证据、怎么说人话。

## 它做什么

六步：**分诊**（求职/个人展示/考研留学 × 国家 × 行业 × 阶段）→ **证据挖掘**（采访建素材库，不编造）→ **行业包成稿**（法学优先，黑白单栏一页）→ **双语派生**（重写非直译，术语表加一致性校验）→ **双过筛自测**（机器解析加人眼首屏，去 AI 味，逐条追问）→ **投递套件**（PDF/DOCX/纯文本、命名、邮件、版本登记）。

## 怎么用

把本仓放进你的 agent skills 目录，对 agent 说「帮我做简历」，它会先问投给谁，再采访你的经历。真实简历档案只存本地，不要提交进公开仓。

## 结构

- `SKILL.md` 主流程与铁律
- `templates/` 中英模板与素材库模板
- `industries/` 行业包（法学、通用/金融/科技/学术）
- `references/` 去 AI 味、术语表、排版规范
- `examples/` 虚构人物示例（中英双版）
- `research/` 调研报告（痛点与竞品）

---

# resume-skill (English)

A bilingual (Chinese/English) resume skill for people who have never written one. Template sites make it pretty, AI makes it full; this skill first answers: who is it for, what counts as evidence, and how to say it like a human.

Six steps: triage (job / personal showcase / grad school × country × industry × stage) → evidence mining (interview into a material bank, no fabrication) → industry-pack drafting (law first, black-and-white single column, one page) → bilingual derivation (rewrite, not literal translation, with glossary and consistency checks) → dual screening self-test (machine parsing + human first-screen, de-AI-flavor, claim-by-claim grilling) → submission kit (PDF/DOCX/plain text, file naming, email, version log).

Drop this repo into your agent's skills directory and say "help me write a resume". Keep real resume data local; never commit it to a public repo.
