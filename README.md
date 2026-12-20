# resume-skill

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/songoao25/resume-skill?style=flat)](https://github.com/songoao25/resume-skill/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/songoao25/resume-skill?style=flat)](https://github.com/songoao25/resume-skill/forks)
[![Last commit](https://img.shields.io/github/last-commit/songoao25/resume-skill?style=flat)](https://github.com/songoao25/resume-skill/commits/main)
[![Issues](https://img.shields.io/github/issues/songoao25/resume-skill?style=flat)](https://github.com/songoao25/resume-skill/issues)
[![Bilingual](https://img.shields.io/badge/Languages-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-blue.svg)](README.zh-CN.md)

**English** | [简体中文](README.zh-CN.md)

This project and all of the author's open-source projects are licensed under MITNC-1.0 (MIT + No Claude).
本项目及作者个人全部开源项目均采用 MITNC-1.0（MIT + No Claude）许可证。

A universal bilingual (Chinese/English) resume skill for **every industry, every major, every career stage, and every situation** — job hunting, internships, personal showcase, graduate-school and study-abroad applications, career changes, and first resumes for people who have never written one.

Template sites make it pretty. AI makes it full. This skill first answers three questions: who is it for, what counts as evidence, and how to say it like a human.

## How it works

Six steps:

1. **Triage** — scenario (job / showcase / grad school) × country × industry × stage.
2. **Evidence mining** — interview the user into a material bank; no fabrication, numbers need a basis.
3. **Industry-pack drafting** — equal-weight packs for general, law, finance, tech, and academia, plus a general method that adapts to any other field; black-and-white single column, one page first.
4. **Bilingual derivation** — Chinese and English versions rewritten from one source of truth, not literal translation; glossary plus consistency checks.
5. **Dual screening self-test** — machine parsing (ATS) and human first-screen, de-AI-flavor pass, claim-by-claim grilling.
6. **Submission kit** — PDF/DOCX/plain text, file naming, cover email, version log. The human always clicks Submit.

## Usage

Drop this repo into your agent's skills directory and say "help me write a resume" (or 「帮我做简历」). The agent asks who the resume is for first, then interviews you about your experience. Keep real resume data local; never commit it to a public repo.

## Repository layout

- `SKILL.md` — main workflow and ground rules
- `templates/` — Chinese template, English template, material-bank template
- `industries/` — industry packs, all equal: general, law, finance, tech, academia
- `references/` — de-AI-flavor rules, bilingual glossary, layout spec
- `examples/` — fictional worked examples (Chinese and English)
- `research/` — pain-point and competitor research behind the design

## License

[MITNC-1.0](LICENSE) — MIT for everyone except Anthropic.
