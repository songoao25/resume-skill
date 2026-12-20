# GitHub 英文简历相关开源项目调研（≥20）

> 核实日期：2026-12-20（browser.search 联网核实）。Star 为约数，不同聚合站快照相差数百至数千属正常，下表取 2026-12 中下旬较新读数；已知基线（career-ops 约 8.95 万等）与实测基本一致，个别已微涨。
> 中文/双语判定分四档：**原生**（界面/locale/模板内置中文）｜**可改**（Unicode/字体可换、需自己配 CJK）｜**LLM 可生成**（内容能写中文，但模板/流程以英文市场为准）｜**弱**（英文单版式、无 i18n）。
> FlowCV、cv-maker 见文末说明：前者是闭源 SaaS、后者同名仓过多无法定版，均不计入开源数，仅作对照。

## 总览表

| # | 名称（repo） | Star 约 | 类型 | 中文/双语 |
|---|---|---:|---|---|
| 1 | career-ops（career-ops-hq/career-ops） | 89.5k | AI 求职 skill/流水线 | LLM 可生成 |
| 2 | ai-job-search（ai-job-search-dev/ai-job-search） | 76.6k | AI 求职 skill/流水线（Claude Code） | LLM 可生成，核心称语言无关 |
| 3 | resume.github.com（resume/resume.github.com） | 62.9k | GitHub 档案生成简历 | 弱 |
| 4 | Reactive Resume（reactive-resume/reactive-resume） | 46.7k | GUI 生成器 + MCP + agent skills | 原生（55 语言界面） |
| 5 | AIHawk（feder-cr/Jobs_Applier_AI_Agent） | 32.9k | AI 自动投递 agent | LLM 可生成 |
| 6 | Resume Matcher（srbhr/Resume-Matcher） | 29.6k | AI 定制 + ATS 评分 + 生成器 | 原生（界面/生成含中文） |
| 7 | Awesome-CV（posquit0/Awesome-CV） | 29.1k | LaTeX 模板 | 可改（XeLaTeX 换 CJK 字体） |
| 8 | RenderCV（rendercv/rendercv） | 18.2k | YAML as code 生成器 | 原生 locale（mandarin_chinese） |
| 9 | best-resume-ever（salomonelli/best-resume-ever） | 16.5k | Vue 多模板生成器 | 可改（多语言/RTL，中文需自加） |
| 10 | HackMyResume（hacksalot/HackMyResume） | 9.3k | CLI 多格式生成/校验/分析 | 可改（数据任意语言，主题英文） |
| 11 | OpenResume（xitanggg/open-resume） | 9.0k | 浏览器生成器 + ATS parser | 弱（美式英文版式） |
| 12 | sb2nov/resume | 7.0k | LaTeX 模板 | 可改（pdfLaTeX 需改引擎） |
| 13 | LapisCV（BingyanStudio/LapisCV） | 5.2k | Markdown 简历主题 | 原生中文友好 |
| 14 | JobSpy（speedyapply/JobSpy） | 5.1k | 职位抓取库/MCP | 不适用（抓取层） |
| 15 | Deedy-Resume（deedy/Deedy-Resume） | 5.1k | LaTeX 双栏模板 | 可改（XeTeX） |
| 16 | ResumeSkills（Paramchoudhary/ResumeSkills） | 3.7k | Claude/Codex skill 包 | LLM 可生成 |
| 17 | Resumake（saadq/resumake.io） | 3.6k | Web 表单→LaTeX PDF | 弱 |
| 18 | latexcv（jankapunkt/latexcv） | 3.4k | LaTeX 模板集 | 可改（多语言诉求走 issue） |
| 19 | Jake's Resume（jakegut/resume） | 2.8k | LaTeX 单页模板 | 可改（pdfLaTeX 需改引擎） |
| 20 | moderncv（xdanaux/moderncv，CTAN 类） | 1.9k | LaTeX 类 | 可改 |
| 21 | AltaCV（liantze/AltaCV） | 1.6k | LaTeX 双栏模板 | 可改（三引擎） |
| 22 | YAMLResume（yamlresume/yamlresume） | 1.6k | YAML as code 生成器 | 原生（11 语言含中文） |
| 23 | proficiently-claude-skills | ~0.49k | Claude skill 流水线 | LLM 可生成 |
| 24 | ResumeLM（olyaiy/resume-lm） | 0.33k | AI 生成器（已归档） | LLM 可生成 |
| 25 | JSON Resume（jsonresume monorepo） | 0.33k* | JSON 标准+CLI+主题 | 可改（schema 语言无关） |
| 26 | job-hunter（wexxwuther/job-hunter） | 未核到稳定数 | agent skill 家族（9 skills） | LLM 可生成 |
| 27 | tech-resume（mzupan/tech-resume） | 未核到稳定数 | agent skill | LLM 可生成 |
| 28 | job-hunt-skills（Remotivated/job-hunt-skills） | 未核到稳定数 | Claude/Codex plugin | LLM 可生成 |

\* JSON Resume 旧 CLI 约 4.7k、schema 约 2.4k 已并入 monorepo 并归档旧仓，326 的新仓数字严重低估其十年生态。

## 逐项

### 1. career-ops — 89.5k — AI 求职流水线
- 核心：扫职位板、按 CV 给岗位 1–5 分、定制 ATS 友好简历+cover letter、面试准备、投递跟踪；本地跑在 Claude Code/Codex 等 AI CLI，**不替用户点 Submit**。180+ 公司 portal 预配置（据 2026-12-16 报道）。
- 模板/语言：ATS PDF 模板；英文市场为主，内容靠 LLM 可写中文，无中文职位源/locale 证据。
- 优：当前星数第一、全流程闭环、防编造检查、MIT。缺：需终端+AI CLI、非托管网站、每份仍须人工核对改写。

### 2. ai-job-search — 76.6k — AI 求职流水线
- 核心：Claude Code 框架，`/setup` 建档、`/scrape` 抓 portal 去重排序、`/apply` 评估+定制 CV/cover letter（drafter-reviewer 双 agent）、`/interview`、`/outcome`、`/upskill`；LaTeX 输出 + pdftotext ATS 可解析检查。
- 模板/语言：LaTeX CV（lualatex）+ cover letter（xelatex）；自称 core 语言/国家无关，portal skills 可按市场替换（原版偏丹麦市场）。
- 优：指令文件为主、文件即记录、MIT。缺：强绑 Claude Code 订阅/API、需 LaTeX；**切勿 fork**（fork 必公开，setup 会把姓名/薪资写进 tracked 文件，须建 private 仓）。

### 3. resume.github.com — 62.9k — 档案生成
- 核心：用 GitHub 用户名生成在线简历页（repos/语言/贡献）。模板/语言：单一样式、英文。
- 优：零填写、星数高。缺：2023-02 后基本停更、不适合正式投递/ATS、无中文。

### 4. Reactive Resume — 46.7k — GUI 生成器+MCP+skills
- 核心：免费开源 builder，18 模板（单/双栏、ATS-safe 筛选）、可读性检查、JD 关键词匹配、cover letter、投递跟踪、AI 助手（BYOK：OpenAI/Anthropic/Gemini/OpenRouter/Ollama）、REST API+MCP server、32 个 resume/career agent skills、导入 JSON/JSON Resume/LinkedIn/PDF/DOCX，导出 PDF/DOCX/MD/JSON。
- 模板/语言：界面 55 语言；cover letter 问候/落款随信件语言。中文：原生界面，内容双语靠自建多份文档。
- 优：非技术用户最友好、生态最完整、MIT、自托管。缺：功能面大、AI 需自带 key、双栏模板仍有 ATS 风险需选 ATS-safe。

### 5. AIHawk — 32.9k — 自动投递 agent
- 核心：读简历→搜千万级职位索引→1–5 分匹配→用户选定确认后在可见 Firefox 里填雇主 ATS 表单（Greenhouse/Lever/Ashby/Workday 等）并提交；附 ATS 简历模板。
- 模板/语言：英文 ATS 渠道为主。优：唯一真·自动提交的头部项目、MIT。
- 缺：风险最高一档——自动投递的账号/合规/质量风险；2026-11 的 1.0 是重写版，星数继承自 2024 旧 AIHawk；有不可关的匿名遥测（据 2026-12 评测）；需付费模型网关 key。中文渠道（BOSS/智联等）无支持证据。

### 6. Resume Matcher — 29.6k — AI 定制+ATS
- 核心：master resume→按 JD 定制、纯代码 ATS 分数与 parse 检查（不调 LLM）、cover letter、面试准备、Kanban 跟踪；100+ LLM（Claude/ChatGPT/DeepSeek/Kimi/GLM/本地）；MCP 可让 Claude Code/Cursor/Codex 驱动；提示词禁止编造技能/雇主/数字。
- 模板/语言：10 模板（Single/Two Column、Modern、LaTeX、Clean、Vivid、Deedy 等），A4/Letter，headless Chromium 出文本 PDF；界面与生成支持英/西/中/日/葡/法/韩。
- 优：ATS 评分可解释、Apache-2.0、中文原生。缺：自托管/Docker 门槛、定制质量随模型。

### 7. Awesome-CV — 29.1k — LaTeX 模板
- 核心：一套宏出 CV/résumé/cover letter，语义化标记，Font Awesome 图标头，XeLaTeX/Overleaf/Docker。
- 模板/语言：单栏彩色标题；Unicode 字体，换思源/苹方等 CJK 字体即可中文（需自配 fontspec）。
- 优：LaTeX 类星数第一、仍在维护、版式成熟。缺：图标头对 ATS 低-中风险（图标可能变乱码）、LPPL-1.3c、需 TeX 环境。

### 8. RenderCV — 18.2k — YAML as code
- 核心：YAML→Typst→出版级 PDF（及 PNG/HTML/MD），JSON Schema 编辑器补全、严格校验、watch 模式；另有官方 agent skill（rendercv-skill）。
- 模板/语言：6 主题 classic/harvard/engineeringresumes/engineeringclassic/sb2nov/moderncv；22 locale 含 mandarin_chinese，可全自定义。
- 优：排版精度、版本控制、MIT、中文 locale 原生。缺：无 GUI、locale 只管月份/短语不做地址重排与标点本地化、主题自由度靠改参数。

### 9. best-resume-ever — 16.5k — Vue 多模板
- 核心：YAML 数据→Vue 预览→Puppeteer PDF，多份多版式一次出。
- 模板/语言：Cool/Creative/Green/Purple/Side Bar/Left Right/Material Dark/Oblique，支持 RTL。
- 优：模板颜值高、MIT。缺：2024-06 后无提交、双栏/侧栏 ATS 风险、中文需自加字体与文案。

### 10. HackMyResume — 9.3k — CLI 瑞士军刀
- 核心：JSON（FRESH/FRESCA 或 JSON Resume schema）→HTML/MD/LaTeX/Word/PDF/纯文本/JSON/XML/YAML；校验、两格式互转、关键词与空档分析。
- 模板/语言：预装 FRESH 主题 positive/modern/compact/minimist 等，可装 JSON Resume 主题；数据语言任意、主题文案英文。
- 优：多格式与标准互通的先驱、MIT、纯本地。缺：2018 后无正式版、2022-04 后停更、依赖老旧——只宜借鉴 schema/主题设计。

### 11. OpenResume — 9.0k — 生成器+parser
- 核心：浏览器内实时预览、美式 ATS 版式（对 Greenhouse/Lever 友好）、PDF 导入、**resume parser 测 ATS 可读性**；无注册、数据不出浏览器、可离线。
- 模板/语言：单一现代版式、英文。优：parser 是独特价值、隐私、AGPL-3.0。
- 缺：2024-10 后停更、模板只有一种、中文/双语弱（字段与版式按美国惯例）。

### 12. sb2nov/resume — 7.0k — LaTeX 模板
- 核心：Sourabh Bajaj 的一页单栏软件工程师模板，Jake's 的源头，fork 量极高（约 1.9k）。
- 模板/语言：pdfLaTeX、单版式；中文需换 XeLaTeX+ctex/fontspec 自改。优：ATS 低风险、MIT、Overleaf 即用。缺：无 cover letter、无 i18n。

### 13. LapisCV — 5.2k — Markdown 主题
- 核心：在 VSCode/Typora/Obsidian 里用 Markdown 写简历、CSS 主题导出 PDF。
- 模板/语言：中文社区出身，中文排版友好，英文亦可。优：写作体验轻、无 LaTeX。
- 缺：ATS 取决于导出文本层、模板量小、自动化/定制能力无。

### 14. JobSpy — 5.1k — 职位抓取（流水线组件）
- 核心：Python 库并发抓 LinkedIn/Indeed/ZipRecruiter/Glassdoor/SEEK/Naukri/HelloWork/Bayt/BDJobs→DataFrame，另有 MCP server（mcp-jobspy）。
- 模板/语言：不做简历；Indeed/Glassdoor 支持多国参数，无中文平台。
- 优：给 skill 流水线供数最省事、MIT、活跃。缺：抓取易被封、合规自担、薪资/去重需二次清洗。

### 15. Deedy-Resume — 5.1k — LaTeX 双栏
- 核心：一页双不对称栏、XeTeX、面向 CS 本科生。优：信息密度与颜值、Apache-2.0。
- 缺：双栏 ATS 高风险、2022 后停更、字体（Mac 变体）分发受限、中文自配。

### 16. ResumeSkills — 3.7k — skill 包
- 核心：22 个 SKILL.md（ats-optimizer、bullet-writer、jd-analyzer、resume-tailor、cover-letter-generator、interview-prep、formatter、creative-portfolio 等），`npx skills add` 装到 Claude Code/Cursor/Codex 等。
- 模板/语言：无模板无 PDF，输出聊天文本；LLM 可写中文。
- 优：零代码、跨 agent、MIT、安装量大。缺：匹配分是 LLM 估算非真 ATS、强推量化易诱发编造数字、质量全靠宿主模型。

### 17. Resumake — 3.6k — Web→LaTeX
- 核心：表单填空生成 LaTeX 简历 PDF，无广告/账号/数据收集，MIT。
- 模板/语言：多款 LaTeX 版式、英文。优：不懂 LaTeX 也能出 LaTeX 质感。
- 缺：原站已关停/重构 beta（beta.resumake.io，旧版在 v2-(old) 分支）、维护不确定、中文弱。

### 18. latexcv — 3.4k — LaTeX 模板集
- 核心：9 款设计（classic/modern 等），pdfLaTeX。优：MIT、仍维护、语言不支持可提 issue。
- 缺：各款 ATS 风险不一、中文需自改引擎字体。

### 19. Jake's Resume — 2.8k — LaTeX 单页
- 核心：单文件 218 行、单栏、Education/Experience/Projects/Technical Skills，显式带 `\input{glyphtounicode}`+`\pdfgentounicode=1` 保证机器可读——ATS 低风险的标杆。
- 模板/语言：pdfLaTeX、MIT、已归档（完成态）。中文需换 XeLaTeX 自改。
- 优：美国 CS 求职默认推荐、极简可审计。缺：无 cover letter、无设计感、停更（对模板不算缺点）。

### 20. moderncv — 1.9k（GitHub 镜像）— LaTeX 类
- 核心：CTAN 经典类，classic/casual 等样式、左栏日期、配套 cover letter，v2.6.1（2026-06）仍维护。
- 模板/语言：多引擎（pdf/Xe/Lua）、欧洲/学术 CV 常用；中文可改。
- 优：保守机构风、多页友好、LPPL。缺：左栏日期 ATS 中风险、图标头、版式显旧。

### 21. AltaCV — 1.6k — LaTeX 双栏
- 核心：paracol 双栏、彩色点缀、技能圆点评分，三引擎支持。
- 优：颜值高、LPPL。缺：双栏+图标+圆点评分 ATS 高风险，只宜人看版。

### 22. YAMLResume — 1.6k — YAML as code
- 核心：一份 resume.yml 五引擎出 LaTeX/Typst PDF+HTML+MD+DOCX，watch 热重载、GitHub Action、AI 图片导入转 YAML；源自 PPResume 排版引擎开源。
- 模板/语言：含 jake、moderncv-banking/casual 等模板（一行切换）；11 语言 13 locale 含中文，深度本地化（章节名/国家/学位/地址与日期格式/标点/babel）。
- 优：中文/双语在 as-code 类里最深、MIT、活跃。缺：星数与生态小、PDF 需 TeX 或 Docker、固定 schema 灵活度不及 RenderCV。

### 23. proficiently-claude-skills — ~0.49k — skill 流水线
- 核心：Claude plugin 四 skill：setup（简历+偏好+LinkedIn 联系人访谈）、job-search、tailor-resume、cover-letter；每投递一文件夹。
- 优：结构清晰、marketplace 一键装。缺：无 license 文件（商用/再分发需谨慎）、背后是商业服务导流、星数小。

### 24. ResumeLM — 0.33k — AI 生成器（已归档）
- 核心：Next.js 自托管，BYOK 多模型（OpenAI/Claude/Gemini/Groq/DeepSeek）定制简历+cover letter、ATS 评分、多版本 dashboard、PDF 导出，AGPL-3.0。
- 缺：托管站 2026-10 关停、仓已归档只读——只宜 fork 参考，不宜押注。

### 25. JSON Resume — monorepo 0.33k（旧仓合计约 7k）— 标准
- 核心：JSON schema+CLI+主题市场+registry，一份数据多主题渲染 HTML/PDF；Reactive Resume、HackMyResume 均可导入/兼容。
- 优：互操作标准、MIT、十年生态。缺：本身不是成品工具、主题质量参差、中文靠主题字体。

### 26. job-hunter — 星数未核到 — skill 家族
- 核心：9 skills（orchestrator+career-profile/job-search/resume-tailor/cover-letter/tracker/interview-prep/outcome-learning/outreach），搜 LinkedIn/Indeed/州职位板、岗位合法性+匹配双 1–5 分、防编造门；Claude Code/Codex/OpenClaw/Hermes 通吃，MIT。
- 优：打假岗（ghost jobs）定位独特、跨 harness。缺：2026-05 新项目、未经大规模验证、中文渠道无。

### 27. tech-resume — 星数未核到 — agent skill
- 核心：同一 SKILL.md 通吃 Claude Code/Codex/Copilot/Gemini CLI/OpenCode；先访谈建 profile、每 JD 问 3–8 个缺口问题、出 DOCX+PDF、强调 ATS 可解析且不像 AI 写的，MIT。
- 优：DOCX 交付贴合真实投递、缺口提问防编造。缺：新项目、需 Python、中文靠 LLM。

### 28. job-hunt-skills — 星数未核到 — plugin
- 核心：Claude Code/Cowork/Codex plugin，简历构建/定制、cover letter、公司研究、面试准备、LinkedIn 文案；用用户已有 AI 订阅。
- 优：非技术用户路径（Cowork）友好、MIT。缺：商业站导流、验证规模小。

## 对照项（不计入开源数）

- **FlowCV**：闭源 freemium SaaS（奥地利小团队），非开源、无 GitHub 星数。50–100+ 模板、首份简历永久免费无限下载无水印、多语言+RTL、cover letter；多版本/AI 写作/翻译在付费档（Pro 约 $5/月年付）。是 GUI 类的体验标杆，但不可自托管/改代码。
- **cv-maker**：同名 GitHub 仓众多、无公认头部项目，本次不单独定版；同类需求由 Reactive Resume/OpenResume/Resumake 覆盖。
- **cover-letter 类**：无独立头部开源仓，能力都内嵌在流水线/生成器里（career-ops、ai-job-search、Resume Matcher、Reactive Resume、ResumeSkills 的 cover-letter-generator、Awesome-CV/moderncv 的信件类）。

## 结论要点

1. **格局两层**：2026 年 AI 流水线（career-ops 89.5k、ai-job-search 76.6k）星数碾压传统生成器/模板；但二者都要终端+AI CLI，普通用户仍靠 Reactive Resume（46.7k）这类 GUI。
2. **ATS 安全共识**：单栏+文本层+标准章节名；Jake's/sb2nov 低风险，双栏（Deedy/AltaCV/best-resume-ever 侧栏）高风险，图标头（Awesome-CV/moderncv）是隐藏扣分项。OpenResume parser 与 Resume Matcher 的纯代码评分是仅有的可验证手段。
3. **中文/双语梯队**：原生——Reactive Resume（55 语言界面）、Resume Matcher（含中文生成）、RenderCV（mandarin_chinese locale）、YAMLResume（深度本地化）、LapisCV；可改——所有 XeLaTeX 模板换 CJK 字体；弱——OpenResume、Resumake、resume.github.com。AI skill 类靠 LLM 写中文，但职位源全是英文渠道，中文市场（BOSS/智联/牛客）是空白。
4. **维护风险**：best-resume-ever、HackMyResume、OpenResume、Deedy、ResumeLM 已停更/归档，星数是历史存量；活跃头部是 career-ops、ai-job-search、Reactive Resume、Resume Matcher、RenderCV、YAMLResume、JobSpy。
5. **合规红线**：AIHawk 式自动提交风险最高；career-ops/ai-job-search 的「人点 Submit」+防编造门是行业稳妥做法；ai-job-search 切勿公开 fork 泄露个人档案。

## 主要来源

- https://skillnest.dev/best/resume/
- https://aiacumen.org/blog/ai-resume-skills-github-2026
- https://resumematcher.fyi/blog/open-source-resume-builders/
- https://github.com/srbhr/Resume-Matcher
- https://github.com/feder-cr/Jobs_Applier_AI_Agent
- https://github.com/salomonelli/best-resume-ever
- https://github.com/hacksalot/HackMyResume
- https://github.com/xitanggg/open-resume
- https://github.com/jakegut/resume
- https://github.com/paramchoudhary/resumeskills
