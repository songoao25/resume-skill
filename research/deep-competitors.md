# 深化调研 3：竞品细节复核（career-ops / Reactive Resume / StoneLL1 / CV-Tailor / leochiu-a）

> 日期：2026-12-20。联网复核许可证与可借鉴点，与 en-projects.md / zh-projects.md 既有条目对照；星数只作量级参考，口径冲突时并列。结论先行：**五家原创代码均为 MIT**，差异在第三方资产、托管版付费边界与形态（skill 流水线 / GUI 生成器 / 本地工作台）。

## 0. 复核总表

| 项目 | 形态 | 许可证（复核） | 双语 | 最值得借鉴的一点 | 最大不可照搬处 |
|---|---|---|---|---|---|
| career-ops（career-ops-hq/career-ops） | AI CLI skill 流水线 | MIT | LLM 可生成，无中文源/locale | 评分门+防编造门+永不代投 | 英文职位源与市场假设 |
| Reactive Resume（reactive-resume/reactive-resume） | GUI 生成器+MCP+skills | MIT（主仓与 skills 仓均 MIT） | 界面 55 语言，内容多份自建 | 模板 ATS-safe 筛选+32 skills 分工 | 双语同步靠多文档手工 |
| StoneLL1/resume-builder | Agent Skill+Typst | 原创 MIT；部分上游模板 NOASSERTION | 中英模板各 9，单语交付 | 采访→事实追溯→断行规范闭环 | 无 Linux 自动安装、模板许可混杂 |
| CV-Tailor 简小匠（duyunzhoudyz/CV-Tailor） | 本地优先 Web 工作台 | 全仓 MIT；托管站 Pro 付费边界另声明 | 增量翻译+术语表 | 确定性规则层与模型层分离、双轨 ATS | 功能极重、部分能力在 Pro |
| leochiu-a/open-resume | 本地优先生成器 | MIT | 中英同份并行维护（最明确） | 字段级翻译边界+原稿标记+stale 提示 | 端侧 AI 依赖新版 Chrome/Edge |

---

## 1. career-ops

- **复核事实**：MIT；2026-04 开源，星数 2026-09 约 72k、11 月底约 85k、既有调研 12 月约 89.5k，量级一致持续涨。`npx @santifer/career-ops init` 装入 AI 编码 CLI（Claude Code/Codex/OpenCode/Gemini CLI 等），本身是 prompts/modes/scripts+Go TUI，不是独立模型服务。作者自报 740 岗评估→68 投递→12 面试→1 offer。
- **可借鉴**：
  1. **结构化评估块**：粘贴 JD 出 A–H 块（角色摘要、CV 匹配、职级策略、薪酬研究、个性化、STAR+Reflection 面试准备、岗位真实性/幽灵岗检查、工作授权信号），全球分 1–5 为五维（匹配、北极星对齐、薪酬、文化信号、红旗）整体判断而非算术平均；<4.0 明确劝退、可 override 但明示。
  2. **防编造门进生成器**：PDF 生成拦截无法追溯到 cv.md/故事库的数字与主张，除非显式 `--skip-fact-check`——把「不编造」从提示词变成代码门。
  3. **永不代投**：只起草简历/cover letter/ outreach（<300 字符），不点 Submit、不发邮件；本地文件即记录（Markdown/YAML），无遥测无后端。
  4. **故事库**：5–10 个 STAR+R 主故事跨评估复用，面试准备与简历同源。
  5. 扫描层用 Greenhouse/Ashby/Lever 公开 API 零抓取，180+ 公司 portal 预配置（既有调研口径）。
- **许可证注意**：MIT 可自由借鉴代码与模式；但其隐私叙事须诚实转述——文件本地存，推理仍发给用户所用 AI CLI 厂商，本地推理走 Ollama/OpenAI 兼容端点。
- **对中文 skill 的落点**：评分门与防编造门直接移植；职位源换中文渠道时须重做合规评估，不可把英文 portal 扫描假设搬到 BOSS/智联。

## 2. Reactive Resume

- **复核事实**：主仓 MIT、无跟踪无广告无付费档（托管与 AI provider 费用自理）；18 模板（含 Porygon/Smeargle），单栏/双栏/**ATS-safe 筛选器**；AI 助手 BYOK（OpenAI/Anthropic/Gemini/OpenRouter/Ollama 等）；REST API+MCP server；另有独立仓 reactive-resume/skills（2026-11-27 建，MIT）32 个 agent skills，插件一键装并连 MCP，写回须用户批准。
- **可借鉴**：
  1. **skills 分工表**：resume-writer（成稿文本）/ resume-builder（结构化 JSON、追问缺失事实）/ resume-content-guide（按国家行业定去留并审计）/ accomplishment-inventory（先建证据库再起草）/ resume-bullet-writer（职责→影响、追问真实数字或诚实区间）/ resume-tailor（副本上定制+缺口提问），另 14 个职业角色指南（销售看配额、医疗看执照等，各带 worked example）。这是「一个 skill 做全部」之外的模块化范本。
  2. **模板按 ATS 安全性筛选**而非只按颜值；用自己内容预览模板。
  3. **MCP 写回需批准**：agent 读简历/cover letter/投递记录，改动经用户确认才落——与 career-ops 永不代投同属人机边界设计。
  4. 导入面全：JSON/JSON Resume/LinkedIn/PDF/DOCX；导出 PDF/DOCX/MD/JSON。
- **许可证注意**：MIT，代码与 skills 均可借鉴/复用，保留版权声明即可。
- **短板**：界面 55 语言≠双语简历同步，中英双版靠建多份文档手工维护；双栏模板仍有 ATS 风险，靠用户选 ATS-safe。

## 3. StoneLL1/resume-builder

- **复核事实**：Agent Skill（Claude Code/Codex/Koda/Coddy 等）；采访追问→事实核对/追溯→模板画廊（中文 9：OrangeX4、Chi CV 原版/中文版、Resume NG、Miku CV、Qianxi、Unique CV、Habaneraa、SweetGargamel；英文 9：RenderCV Classic/ModernCV/Harvard/Ink/Opal、Basic Resume、ImpreCV、Modern CV、Index CV）→浏览器可视化精修（点选编辑、板块内拖拽）→Typst 实时渲染看真实页数→规范命名 PDF。子 skill：resume-opt（单岗 JD 投递版+手机可读中文 HR 招呼语）、interview-prep（按岗轮次追问+考前一页纸速记卡）。写作指南为唯一权威，方法论蒸馏自小红书高赞经验帖，含 §10.2 终版断行规范（实际栏宽下短尾收行、一行半补实、冗余括注清理）。
- **可借鉴**：
  1. **事实追溯四态**：已确认/待确认/缺失阻塞/已省略可筛选，表述可查来源——防编造的 UI 化。
  2. **先内容后模板**：阶段 A 不启动服务不谈排版；模板由用户在画廊选，agent 不替用户定版式、不重写模板。
  3. **真实页数渲染**：Typst 保存即重渲，页数所见即所得，不靠估算。
  4. **中文语境件**：HR 招呼语、断行细则、中文模板选型，是英文竞品没有的。
  5. 本地边界诚实：网页只听 127.0.0.1，但明确说本地网页≠整个 AI 工作流离线（取决于 agent/模型服务）。
- **许可证注意（重要）**：原创部分 MIT；第三方资产各循其许可，模板注册表逐项登记；**OrangeX4、Chi CV 中文版、Unique CV 上游未声明许可证，记 NOASSERTION，不被本项目 MIT 覆盖**。借鉴其架构与方法无碍，直接打包这三套模板再分发有风险，须逐项核上游或替换为许可清晰的模板。字体亦各循其许可，开放字体按模板安装。
- **短板**：Windows/macOS 为主、无 Linux 自动安装；中英各用原版字体布局、不做跨语言/双语适配（单语交付，跨语言靠 agent 翻译核验）；本地环境依赖重（Python+Typst+字体）。

## 4. CV-Tailor（简小匠，duyunzhoudyz/CV-Tailor）

- **复核事实**：本地优先 Web 工作台，免注册、数据默认只存浏览器，BYOK；全仓 MIT、支持自托管二次开发，官方托管站 cv-tailor.win 商业边界在 LICENSING.md 透明声明（Pro 解锁全部 21 模板、无限定制版、快照、批量改写、双语翻译、ZIP 投递包等，第三方转述价 ¥8.8/月或 ¥28.8 买断，价格以官网为准）。Node ≥22.13 自部署；GitHub Pages 纯静态镜像无 serverless 接口。
- **可借鉴**：
  1. **两层架构**：确定性规则层 100% 离线（六维 ATS 体检纯函数同分、JD 缺口分析、0 秒离线试修、双轨透视、A4 精排导出），模型层按需 BYOK 且不许编数字。无 Key 全套诊断照跑——把 LLM 从必需降为可选。
  2. **六维体检可复算**：8 类求职阶段动态调权，符号感知词法精确匹配 .NET/C++17/Go 与 40 组同义词，拆「母版可召回」与「真缺口」。
  3. **双轨 ATS 透视**：国内轨查教育四要素与全职/实习年限切分（北森/Moka/BOSS）；海外轨查 EEO 红线（年龄/出生/婚育/政治面貌/证件照，豁免业务描述中的年龄段）、英文标题日期规范、双栏横向串行模拟；另查 PDF 字体 CMap/私有区乱码熔断。
  4. **母版→多 JD 定制**、物理 A4 标尺（210×297mm）矢量可检索 PDF+原生 OOXML .docx+JSON Resume v1+Markdown、单岗投递包、BOSS ≤120 字招呼语、网申双轨复制文本。
  5. **诚实口径**：明示诊断分是结构模拟、非商业 ATS 私有算法、不等于录用率——反 ATS 神话营销的范本（与 pain-points §1.5 溯源一致）。
  6. 双语：增量翻译只重译改动块、术语表保真、中英数值核验（既有调研）。
- **许可证注意**：MIT 全仓含 21 模板渲染器与导出管线（第三方转述），自托管无碍；托管站 Pro 是服务收费非代码许可限制，借鉴时区分「代码可复用」与「托管权益不可冒充」。
- **短板**：功能极重、学习成本高；新项目（2026-11-29 发布，星数百量级）未经大规模验证；部分能力在 Pro/托管版。

## 5. leochiu-a/open-resume

- **复核事实**：MIT；Next.js 16+React 19+Tailwind+shadcn/ui+react-pdf；无账号无服务器，简历存浏览器，翻译改写用浏览器内置 Translator/Prompt API 端侧运行（Chrome/Edge 新版），不支持时手写第二语言其余功能照常。2024-11 建仓，星数小（2026-11 约 38 星量级）。另有实验性 WebMCP：编辑器注册为 agent 工具供浏览器 agent 填表（W3C 社区组草案，非标准，API 可变）。
- **可借鉴（双语设计最细）**：
  1. **同份双语并行维护**：编辑器中部语言页签切换，圆点标记 original（原稿语言），译稿是其翻译。
  2. **字段级翻译边界**：只译散文——意向岗位、城市、简介、职衔与描述、学校学位专业；姓名/邮箱/电话/URL/技能/公司名逐字复制（技能过翻译器会把 TypeScript 译成「打字稿」、Google 译成「谷歌」）。
  3. **stale 处理**：原稿更新后译稿顶部面板提供更新/从头重译/交换原稿语言；用户手改过的译稿字段受保护不被覆盖。
  4. **隐私叙事完整**：端侧 AI 使「不上传」在开 AI 后仍成立。
- **许可证注意**：MIT 可复用；注意与 xitanggg/open-resume（AGPL-3.0）、AniChikage/open-resume（MIT，156 模板）同名无隶属，引用必须带 owner。
- **短板**：AI 功能依赖新版 Chrome/Edge 内置模型；模板与中文专门优化有限；项目小众、WebMCP 为实验草案不可押注。

## 6. 横向结论：拼装路线（推断，与证据分开）

1. **骨架学 CV-Tailor**：确定性规则层（体检/缺口/双轨/导出）离线可跑，模型层 BYOK 可选——中文 ATS 规则是独有壁垒，规则可复算才可信。
2. **流程学 career-ops + StoneLL1**：评分门劝退低匹配、防编造代码门、事实四态追溯、永不代投、故事库复用。
3. **模块学 Reactive Resume skills**：证据库→bullet→定制→内容指南分工，职业角色指南带 worked example；模板带 ATS-safe 标签。
4. **双语学 leochiu-a + CV-Tailor**：原稿标记、字段级不译清单、stale 增量重译、手改保护、术语表与数值核验。
5. **许可红线**：五家原创 MIT 均可借鉴；真正风险在第三方模板/字体（StoneLL1 三套 NOASSERTION 为典型）与同名混淆（open-resume 三家、magic-resume 两家）。自研模板或只用许可清晰的上游，注册表逐项登记来源与许可。

## 主要来源
- career-ops：https://mattcullerton.com/tokdocs/career-ops-review-a-claude-code-tool-that-scores-jobs-against-your-cv/ ；https://career-ops.org/blog/why-career-ops ；https://secmunch.com/careers/career-ops-the-open-source-ai-agent-that-scores-jobs-before-you-apply
- Reactive Resume：https://github.com/reactive-resume/reactive-resume ；http://github.com:443/reactive-resume/skills
- StoneLL1：https://github.com/StoneLL1/resume-builder ；https://skillfoxx.ru/en/skills/resume-builder
- CV-Tailor：https://gh.lighten.top/duyunzhoudyz/CV-Tailor ；https://template0.com/item/cv-tailor ；https://trendshift.io/repositories/393217
- leochiu-a：https://github.com/leochiu-a/open-resume ；https://github.com/leochiu-a/open-resume/blob/HEAD/docs/webmcp.md
- 既有调研：en-projects.md、zh-projects.md、pain-points.md
