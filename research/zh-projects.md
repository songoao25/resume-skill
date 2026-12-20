# 中文及中英双语简历开源项目调研

> 调研日期：2026-12-20。Star 为联网搜索到的 2026 年 12 月前后快照约数，会浮动；「未核到」表示搜索摘要未给出可靠数字，不臆测。维护状态以最近 push / 更新报道为准，模板类项目长期不更新不等于不可用。
>
> 范围说明：任务点名的 **ResumeCV** 未检索到可确认的、具代表性的中文开源仓库（同名结果多为个人 CV 或无关项目），故不单列臆测条目，改以实际核到的同类项目补足。**超级简历 WonderCV** 核心编辑器为商业产品、非开源，仅有模板目录类公开资源，单列说明不冒充开源生成器。名为 magic-resume / open-resume 的项目各有多个互不隶属的同名仓，务必按 owner 区分。

## 总览表

| # | 项目 | Star 约数 | 类型 | 双语 | 维护 |
|---|---|---|---|---|---|
| 1 | geekcompany/ResumeSample | 28.4k | Markdown 内容模板集 | 否（中文） | 低频，2024-08 后少 push |
| 2 | JOYCEQL/magic-resume（魔方简历） | 11.8k | AI 在线编辑器 | 中/英/阿 UI | 活跃，2026-12 仍更新 |
| 3 | billryan/resume | 11.6k | LaTeX 模板 | 中英分支 | 长期少维护，模板可用 |
| 4 | xitanggg/open-resume | 9.0k | 在线生成器+解析器 | 英文为主 | 2024-10 后停滞 |
| 5 | dyweb/awesome-resume-for-chinese | 8.9k | 中文模板索引 | 索引本身中文 | 低频收录 |
| 6 | Hacker233/resume-design（猫步简历） | 4.2k | 在线生成器+AI | AI 翻译 | 2026-04 有 push |
| 7 | CyC2018/Markdown-Resume | 3.3–3.5k | Markdown+CSS 模板 | 否 | 2019 后基本停更 |
| 8 | visiky/resume | 3.2k | 在线生成器（JSON 数据） | 中英界面/内容 | 2023-08 后少更新 |
| 9 | hua1995116/react-resume-site（木及简历） | 2.34k | Markdown 在线工具 | 中文为主 | 2024-04 后开源版停滞 |
| 10 | mdnice/markdown-resume | 1.98k | Markdown/富文本排版 | 中文为主 | 2023-07 后停滞 |
| 11 | Renovamen/oh-my-cv | 1.11k | 本地优先 Markdown 生成器 | 中英可用 | 2024-07 后少更新 |
| 12 | acmenlei/codecv（CodeCV） | 1.0k | Markdown 在线工具 | 有英文模板/AI 翻译（商业版） | 开源仓 2024-03 后停滞 |
| 13 | OrangeX4/Chinese-Resume-in-Typst | 1.0k | Typst 中文模板 | 中文为主 | 2026-12 有 push |
| 14 | dyweb/Deedy-Resume-for-Chinese | ~0.58k | LaTeX 双栏模板 | 中文版 | 低频 |
| 15 | geekplux/cv_resume | ~0.55k | LaTeX（ModernCV 中文版） | 中文为主 | 低频，2025-12 有更新记录 |
| 16 | AniChikage/open-resume | 未核到（新项目） | 自部署生成器，156 模板 | 7 种界面语言含简中 | 新近发布，活跃待观察 |
| 17 | leochiu-a/open-resume | 未核到 | 本地双语生成器 | 中英同份维护 | 新近项目 |
| 18 | Magic-Resume/Magic-Resume | 未核到 | AI 简历工作台+MCP | 中英 | 新近活跃 |
| 19 | duyunzhoudyz/CV-Tailor（简小匠） | 未核到 | AI/ATS 工作台 | 中英增量翻译 | 新近活跃 |
| 20 | StoneLL1/resume-builder | ~0.17k（12 月初） | Agent Skill+Typst 模板 | 中文 9 套/英文 9 套 | 活跃，2026-12 更新 |
| 21 | Sean-9/resume.skill | 未核到 | Agent Skill | 中文优化为主 | 2026 新项目 |
| 22 | mikezhangyl/jd-cv-grill | 13 | 双语 JD 定制 Skill | 中英 | 2026 新项目 |
| 23 | golixp/typst-resume-zh-cn | 7 | Typst 包，7 主题 | 中文+英文 README | 2026-12 更新 |
| 24 | chaneflow/Bilingual-Resume | 未核到（小） | Typst 双语模板 | 中英同架构切换 | 2026 新项目 |
| 25 | 超级简历 WonderCV 模板目录 | 未核到 | 商业产品+公开模板目录 | 中文为主 | 商业运营中，非开源核心 |

另有 AI/JD 类小 skill 一批（星数小、2026 年集中涌现）：coinluu/resume-jd-optimizer-cn、ouxxyy/jd-resume-match、snowmays/jdfit、xfq/OfferHunter 等，见文末「AI 简历优化 skill 群」。

---

## 逐项详情

### 1. geekcompany/ResumeSample
- **链接**：https://github.com/geekcompany/ResumeSample
- **Star**：约 28.4k（28,383，2026-12 快照），中文简历类星数第一。
- **类型**：纯 Markdown 内容模板集（无排版引擎）。
- **核心功能**：按岗位分 PHP/iOS/Android/前端/Java/C++/NodeJS/架构师/通用 9 份程序员简历范文，技能清单与关键词可直接参考改写。
- **中文排版质量**：无排版层，质量取决于用户自己转 PDF 的工具；内容结构（技能清单前置、项目描述）是中文程序员简历的经典范式。
- **双语支持**：无，仅中文。
- **优缺点**：优——内容范式影响了一代中文程序员，零门槛；缺——范文年代久、技术栈与写法偏旧，无一页控制、无 ATS 意识、无导出。
- **维护状态**：2014 年创建，最后 push 约 2024-08，低频/近停滞，靠存量口碑涨星。

### 2. JOYCEQL/magic-resume（魔方简历，magicv.art）
- **链接**：https://github.com/JOYCEQL/magic-resume
- **Star**：约 11.8k（11,760），近 30 天仍涨数百星，是当前最活跃的中文简历生成器。
- **类型**：现代 Web 在线编辑器（TanStack Start + TypeScript），可自部署/Docker。
- **核心功能**：实时预览、主题/模板、自动一页、导入 PDF/Markdown/JSON、导出 PDF；AI 润色/语法检查，自带 Key 接 DeepSeek/豆包/OpenAI/Gemini 等多模型；数据存浏览器 localStorage，隐私优先、无需注册。
- **中文排版质量**：中上。针对中文求职场景设计（证件照、一页纸、中文模块），中英混排有 AI 语法检查兜底；模板数量与精致度不及商业超级简历。
- **双语支持**：UI 中/英/阿拉伯语（RTL）；简历内容可写英文，但无「同一份中英双版同步维护」机制。
- **优缺点**：优——活跃、免费、本地存储、自带模型；缺——Apache-2.0 附加非商业限制（SaaS/企业商用/二次商业化需授权，不是纯开源）；localStorage 清缓存即丢数据；单人维护。
- **维护状态**：活跃，2026-12 仍高频提交。

### 3. billryan/resume
- **链接**：https://github.com/billryan/resume
- **Star**：约 11.6k（11,614），TeX 类前列。
- **类型**：LaTeX 模板（XeLaTeX 编译）。
- **核心功能**：一页优雅排版、FontAwesome 图标、可选照片；master 英文版 + zh_CN 简体中文分支，Adobe 思源字体支持完整 CJK。
- **中文排版质量**：高。中文 LaTeX 简历的事实标准之一，字距、章节、日期对齐都经多年打磨；但中文字体文件大、需自备字体授权注意（字体不随 MIT 许可）。
- **双语支持**：有——中英两分支/两份 PDF 示例，是早期双语模板代表；但双版靠手工维护两份 tex，无同步机制。
- **优缺点**：优——排版精度、PDF 文本可检索、Git 版本管理；缺——LaTeX 门槛、字体体积与授权、样式单一、改版式要懂 TeX。
- **维护状态**：2015 年创建，实质更新约 2021 年后趋停，模板本身稳定可用。

### 4. xitanggg/open-resume（OpenResume，open-resume.com）
- **链接**：https://github.com/xitanggg/open-resume
- **Star**：约 9.0k（9,021）。
- **类型**：Next.js 在线生成器 + 简历解析器（parser），全浏览器运行。
- **核心功能**：表单编辑、实时预览、主题色/字体/间距调节、PDF 导出；独有功能是上传 PDF 反向解析结构（模拟 ATS 解析效果）。
- **中文排版质量**：弱。面向美式简历设计，无照片、无中文模块习惯（教育背景要素、政治面貌等），中文字体与断行未专门优化；中文用户多 fork 魔改，故有多个「中文版 open-resume」。
- **双语支持**：界面英文为主，内容可填中文但无双语机制。
- **优缺点**：优——解析器思路对 ATS 友好度自检极有价值、隐私好；缺——AGPL-3.0 商用限制、单模板风格、中文适配差。
- **维护状态**：2024-10 后无提交，停滞约两年。

### 5. dyweb/awesome-resume-for-chinese
- **链接**：https://github.com/dyweb/awesome-resume-for-chinese
- **Star**：约 8.9k（8,852）。
- **类型**：索引/清单（awesome list），非工具本身。
- **核心功能**：收录适合中文的简历模板，分 LaTeX / HTML-JS / Typst 三类，附截图。
- **中文排版质量**：不适用；其价值在选型——中文模板生态的入口地图。
- **双语支持**：清单中文，所收模板中英皆有。
- **优缺点**：优——一站看全中文模板生态；缺——收录更新慢、新项目（Typst/AI 类）覆盖不足、链接失效无人清。
- **维护状态**：2018 年创建，由 @hoochanlon 等维护，低频更新。

### 6. Hacker233/resume-design（猫步简历）
- **链接**：https://github.com/Hacker233/resume-design
- **Star**：约 4.2k（4,155）。
- **类型**：Vue3 在线生成器，MIT。
- **核心功能**：海量模板/主题切换、高度可定制模块、导出高清 PDF/图片/JSON/Markdown；AI 生成、AI 润色、AI 语种翻译。
- **中文排版质量**：中上，模板量大、贴合国内审美（照片、彩色主题）；部分模板偏花哨，ATS 解析友好度参差。
- **双语支持**：靠 AI 翻译生成英文版，非双版同步维护。
- **优缺点**：优——功能全、导出格式多、MIT 可商用二开；缺——界面与模板质量不均、AI 功能依赖外部服务配置。
- **维护状态**：2022 年创建，2026-04 有 push，间歇活跃。

### 7. CyC2018/Markdown-Resume
- **链接**：https://github.com/CyC2018/Markdown-Resume
- **Star**：约 3.3–3.5k。
- **类型**：单文件 Markdown + CSS 模板（Typora 导出 PDF）。
- **核心功能**：改 Resume.md 即用，图标以本地图片引用，附中文排版格式检查工具链接。
- **中文排版质量**：简洁通用，一页密度好；但强依赖 Typora 的 CSS 渲染，换编辑器即跑版，Markdown 本身不紧凑需样式补救。
- **双语支持**：无英文版。
- **优缺点**：优——极简、好懂、CS-Notes 作者背书；缺——2019 年后停更、导出链脆弱、无模板可选。
- **维护状态**：基本停更，存量使用。

### 8. visiky/resume（在线简历生成器）
- **链接**：https://github.com/visiky/resume
- **Star**：约 3.2k（3,243）。
- **类型**：在线生成器，数据存用户自己 GitHub 仓库的 resume.json。
- **核心功能**：3 套模板、主题色与模块标题可改、左编辑右预览、导 PDF；无需后端、不上传服务器。
- **中文排版质量**：中上，模板精致、克制，适合程序员；模板数少。
- **双语支持**：有——中/英国际化切换，是早期明确做双语的生成器。
- **优缺点**：优——数据在自己 GitHub、可版本管理、隐私好；缺——使用流程（拼 URL 参数）对非程序员不友好、模板少。
- **维护状态**：最后实质 push 约 2023-08，低频/停滞。

### 9. hua1995116/react-resume-site（木及简历）
- **链接**：https://github.com/hua1995116/react-resume-site ；产品 https://www.mujicv.com
- **Star**：约 2.34k（2,336），GPL-3.0。
- **类型**：Markdown 在线简历工具（基础版开源，完整产品在 mujicv.com）。
- **核心功能**：左 Markdown 右实时预览、主题切换、智能一页、证件照、字体切换、导入导出 .md、云端存储（产品版）、Puppeteer 后端导出所见即所得 PDF。
- **中文排版质量**：好。专为中文 Markdown 简历设计，标题层级规范化后版式专业，是一页纸中文简历的代表方案。
- **双语支持**：中文为主，可写英文内容但无双语机制。
- **优缺点**：优——Markdown 专注内容、主题解耦、国内用户量大（上线 5 个月导出 1 万+）；缺——开源的只是基础版，完整功能在闭源产品；开源仓 2024-04 后停滞；标题层级写错即跑版。
- **维护状态**：产品在运营，开源仓低频/停滞。

### 10. mdnice/markdown-resume
- **链接**：https://github.com/mdnice/markdown-resume
- **Star**：约 1.98k（1,983）。
- **类型**：Markdown + 富文本双模式在线排版工具（resume.mdnice.com）。
- **核心功能**：4 种模板切换、自定义、导出 PDF；README 附 STAR 写法与细节规范（时间格式、颜色≤3 种等）。
- **中文排版质量**：好，克制专业；强制一页、仅电脑端、仅 Chrome。
- **双语支持**：中文为主。
- **优缺点**：优——理念清晰（考验逻辑与细节、不考验设计）、双模式照顾非 Markdown 用户；缺——无许可证声明（默认版权保留，复用需授权）、多年未更新、功能单薄。
- **维护状态**：2023-07 后停滞，作者自述忙其他项目。

### 11. Renovamen/oh-my-cv
- **链接**：https://github.com/Renovamen/oh-my-cv
- **Star**：约 1.11k（1,108–1,113），GPL-3.0。
- **类型**：浏览器内、本地优先的 Markdown 简历生成器（ohmycv.app）。
- **核心功能**：Markdown 编辑、主题、本地存储、导出 PDF，学术 CV 场景友好。
- **中文排版质量**：中上，中英混排处理较细，适合学生/学术人群。
- **双语支持**：中英内容皆可，无双版同步。
- **优缺点**：优——本地优先隐私好、界面现代；缺——GPL 限制、模板与中文求职模块（照片等）不如国内产品全。
- **维护状态**：2024-07 后少更新。

### 12. acmenlei/codecv（CodeCV）
- **链接**：https://github.com/acmenlei/codecv ；产品 codecvcv.com
- **Star**：约 1.0k（1,003）。
- **类型**：Markdown 在线简历工具，可 Docker 自部署。
- **核心功能**：Markdown + 所见即所得双模式、模板库、导入导出 Markdown、导出 PDF/PNG/MD；商业版另有 AI 润色、AI 翻译、行业模板（国企/银行/事业单位等）与会员。
- **中文排版质量**：中上，模板贴合国内行业场景是其卖点。
- **双语支持**：有英文模板与 AI 中英互译（主要在商业版）。
- **优缺点**：优——双编辑模式、行业模板；缺——开源仓声明「未经允许勿商用」且许可证不规范（NOASSERTION）、开源版与商业版功能差大、导出依赖国外 serverless 时不稳定。
- **维护状态**：开源仓 2024-03 后停滞，产品以商业版运营。

### 13. OrangeX4/Chinese-Resume-in-Typst
- **链接**：https://github.com/OrangeX4/Chinese-Resume-in-Typst
- **Star**：约 1.0k（1,001，2026-12 刚破千）。
- **类型**：Typst 中文简历模板。
- **核心功能**：组合式简洁语法、可选照片、完整版 + simple-resume 简化版（纯原生语法入门）、Typst Web App 在线编辑或 VS Code+Tinymist 本地预览导出。
- **中文排版质量**：高。专为中文设计，参考 uniquecv 等版式，Typst 的中英混排、断行优于 HTML 方案，编译快于 LaTeX。
- **双语支持**：中文为主，英文内容可混排，无双版机制。
- **优缺点**：优——语法比 LaTeX 简单、开箱即用、作者是 Typst 生态核心贡献者；缺——Typst 在国内 HR/ATS 侧无感知（只交付 PDF 没问题）、字体需自备、模板单一。
- **维护状态**：活跃，2026-12 有 push。

### 14. dyweb/Deedy-Resume-for-Chinese
- **链接**：https://github.com/dyweb/Deedy-Resume-for-Chinese
- **Star**：约 0.58k（576）。
- **类型**：LaTeX 双栏一页模板（Deedy Resume 中文版）。
- **核心功能**：左右双栏高信息密度、思源黑体/宋体中文支持、适合应届生一页塞满。
- **中文排版质量**：中上，双栏密度高但中文长句在窄栏易碎行；双栏对 ATS 解析不友好。
- **双语支持**：原版英文、此为中文版，可各维护一份。
- **优缺点**：优——应届生一页神器、实现简单好改；缺——双栏 ATS 风险、LaTeX 门槛。
- **维护状态**：低频。

### 15. geekplux/cv_resume
- **链接**：https://github.com/geekplux/cv_resume
- **Star**：约 0.55k（549）。
- **类型**：LaTeX 模板，基于 ModernCV 做中文字体支持与标点规范优化，XeLaTeX 编译。
- **中文排版质量**：中上，传统学术/正式风格，中文标点处理是其专门优化点。
- **双语支持**：中文为主，ModernCV 本身可写英文。
- **优缺点**：优——正式稳重、适合学术/国企风格；缺——ModernCV 样式偏旧、自定义空间小。
- **维护状态**：低频，2025-12 有更新记录。

### 16. AniChikage/open-resume（JustCV 自部署版）
- **链接**：https://github.com/AniChikage/open-resume
- **Star**：未核到（2026 年新发布）。
- **类型**：自部署 Web 生成器，MIT，Docker/Node，数据存自有 SQLite。
- **核心功能**：156 款模板全开放无水印、所见即所得、自动保存/撤销重做/模块拖拽、导出 PDF/PNG/Word(.doc)/JSON、可选自配 AI 润色。
- **中文排版质量**：中上，模板覆盖中文求职与英文 CV，中英混排实测无明显破版；中文 PDF 内嵌字体文件偏大。
- **双语支持**：界面 7 种语言含简中/繁中；内容中英模板皆有。
- **优缺点**：优——模板量碾压同类开源、MIT、数据自有；缺——单工作空间无多用户隔离、Word 是 .doc 非 .docx、新项目成熟度待验。与 xitanggg/open-resume 无隶属关系。
- **维护状态**：新近发布，作者在 V2EX 征集反馈，活跃待观察。

### 17. leochiu-a/open-resume
- **链接**：https://github.com/leochiu-a/open-resume
- **Star**：未核到。
- **类型**：本地优先在线生成器，MIT，Next.js。
- **核心功能**：表单编辑自动保存、多模板配色、导出 PDF/HTML；核心卖点是**同一份简历中英双版并行维护**，用浏览器内置 Translator/Prompt API 在设备端翻译改写（Chrome 138+/Edge 148+），只译散文部分、专有名词（公司名、技能）原样保留，避免 TypeScript 译成「打字稿」。
- **中文排版质量**：中，模板现代简洁，中文专门优化有限。
- **双语支持**：强——本清单里双语同步设计最明确的生成器，原稿语言有标记、译稿可手改。
- **优缺点**：优——双语工作流与端侧 AI 隐私设计出色；缺——AI 功能依赖新版 Chrome/Edge、项目小众。
- **维护状态**：2024-11 创建，新近迭代中。

### 18. Magic-Resume/Magic-Resume（magic-resume.cn）
- **链接**：https://github.com/Magic-Resume/Magic-Resume
- **Star**：未核到。
- **类型**：AI 简历工作台，MIT 核心，Next.js + LangGraph Agent + MCP server。
- **核心功能**：约 19–20 套 ATS 友好模板（含 compact-cn-photo、cn-formal-photo 等中文照片版）、AI 就地提议修改逐条接受/跳过、六模式（创建/优化/分析/翻译/面试/导出）、IndexedDB 本地优先、一键翻译保格式、MCP 供 AI 编程工具做补丁式编辑。
- **中文排版质量**：中上，专设中文正式/紧凑照片模板，A4/Letter、密度间距可调。
- **双语支持**：中英界面 + 一键整份翻译。
- **优缺点**：优——MIT 真开源、Agent+MCP 架构前沿、中文模板专门设计；缺——与 JOYCEQL 魔方简历同名易混淆、云同步/面试在付费托管版、自部署需 Node 22+。
- **维护状态**：新近活跃。

### 19. duyunzhoudyz/CV-Tailor（简小匠）
- **链接**：https://github.com/duyunzhoudyz/CV-Tailor ；站点 cv-tailor.win
- **Star**：未核到。
- **类型**：本地优先 Web 工作台，MIT，免注册、BYOK（自带模型 Key）。
- **核心功能**：一份母版按多份 JD 批量定制、确定性规则引擎六维 ATS 体检与 JD 缺口分析（离线可跑）、防编造改写（不许模型编数字）、21 套 A4 模板、矢量可检索 PDF + 原生 .docx 导出、投递包。
- **中文排版质量**：高（自述出版级 A4 物理标尺排版）；双轨 ATS 透视：国内轨查北森/Moka/BOSS 直聘关注的教育四要素（院校/学历/专业/精确年月）与年限切分，海外轨查 Workday/Greenhouse 的 EEO 红线（年龄/婚育/政治面貌/证件照）。
- **双语支持**：强——增量翻译只重译改动块、术语表保真、中英数值核验、一键派生英文版。
- **优缺点**：优——把中文 ATS 规则与防编造做成确定性引擎，是同类最懂国内招聘系统的一个；缺——功能极重、学习成本高、部分能力在 Pro/托管版、项目新。
- **维护状态**：新近活跃。

### 20. StoneLL1/resume-builder（Agent Skill）
- **链接**：https://github.com/StoneLL1/resume-builder
- **Star**：约 0.17k（2026-12 初 160–172，仍在涨）。
- **类型**：Agent Skill（Claude Code/Codex/OpenClaw 等）+ 本地网页精修 + Typst 排版。
- **核心功能**：采访式采集经历→事实核对/追溯→选模板→浏览器可视化精修→Typst 实时渲染导出 PDF；18 套模板（中文 9：OrangeX4、Chi CV、Resume NG、Miku CV、Unique CV 等；英文 9：RenderCV Harvard/Classic 等）；子 skill 做单岗 JD 投递版+中文 HR 招呼语、面试准备一页纸。写作方法论蒸馏自近百篇小红书高赞经验帖，含终版断行规范。
- **中文排版质量**：高，模板均选自成熟中文 Typst 模板且有断行/短尾收行细则。
- **双语支持**：中英单语各 1–2 页，跨语言选模板由 Agent 翻译核验；不支持双语混排。
- **优缺点**：优——从素材到 PDF 全闭环、事实追溯防编造、中文求职语境最贴；缺——本地环境依赖重、无 Linux 自动安装、部分模板许可证未声明（NOASSERTION）。
- **维护状态**：活跃，2026-12 更新。

### 21. Sean-9/resume.skill（简历一条龙）
- **链接**：https://github.com/Sean-9/resume.skill
- **Star**：未核到（2026 新项目）。
- **类型**：Agent Skill（SKILL.md + 本地脚本），MIT。
- **核心功能**：经历采集、贡献拆分、STAR 改写、JD 定向修改、数字来源分级、内容体检、经历库复用；导出 DOCX/PDF/Markdown/纯文本（纯文本供 BOSS 直聘粘贴）；中文字体随包、离线渲染、PDF 可搜索；与模拟面试 skill 共用经历库。
- **中文排版质量**：中上，专做中文排版优化与离线字体。
- **双语支持**：中文为主。
- **优缺点**：优——「只写你说过的内容」防编造、数字分级、经历库复用是好设计；缺——模板美学非其长、生态小。
- **维护状态**：2026 年新项目，活跃待观察。

### 22. mikezhangyl/jd-cv-grill（JD 简历深挖）
- **链接**：https://github.com/mikezhangyl/jd-cv-grill
- **Star**：13。
- **类型**：双语 JD 定制 Skill，MIT。
- **核心功能**：拆 JD 岗位画像/硬性要求/ATS 关键词，逐轮追问真实贡献与指标，输出定制 bullet、技能映射、缺口策略、待确认事实。
- **中文排版质量**：不做排版，产出内容稿。
- **双语支持**：强——中文/英文 JD 与简历、中英混合场景皆可。
- **优缺点**：优——证据优先、双语；缺——无 PDF 交付、星数极小。
- **维护状态**：2026 新项目。

### 23. golixp/typst-resume-zh-cn
- **链接**：https://github.com/golixp/typst-resume-zh-cn
- **Star**：7，MIT，已上 Typst Universe 包仓库。
- **类型**：Typst 包模板，7 种主题（墨青/象牙白/陶土/松绿/石墨/黑白打印/花信）。
- **核心功能**：content.typ 写内容、main.typ 切主题，模块化组件（经历/教育/项目/技能），Noto Sans CJK SC 字体栈，GitHub Actions 标签发布 PDF。
- **中文排版质量**：高，专为简体中文调优，主题设计有杂志/品牌感（借鉴 Anthropic/Claude/GitHub 版式）。
- **双语支持**：中文模板 + 英文 README，内容可混排。
- **优缺点**：优——设计感强、包化分发规范；缺——极新、字体需自备下载、主题多但未经大量用户验证。
- **维护状态**：2026-12 更新中。

### 24. chaneflow/Bilingual-Resume
- **链接**：https://github.com/chaneflow/Bilingual-Resume
- **Star**：未核到（小）。
- **类型**：Typst 中英双语模板，统一架构靠 lang 参数切换。
- **核心功能**：resume-zh.typ / resume-en.typ 双文件、按语言自动选字体（中文 Noto Sans SC、英文 Arial）、可选照片、教育/工作/项目/技能/奖项/论文专利/证书/活动模块齐全。
- **中文排版质量**：中上，面向中文招聘场景设计。
- **双语支持**：强——同架构双语是其立项点。
- **优缺点**：优——双语结构对齐、模块全；缺——新小项目、双版内容仍靠手工同步。
- **维护状态**：2026 新项目。

### 25. 超级简历 WonderCV（商业产品，非开源核心）
- **站点**：wondercv.com；公开资源为模板目录类仓库（135+ ATS 友好中文模板索引、Word 模板下载、简历指南），目录内容 CC BY-SA 4.0（据第三方目录站转述）。
- **Star**：未核到可靠数字。
- **类型**：商业 SaaS + 公开模板/范文资源。
- **核心功能**：在线编辑、范文库、ATS 解析测试过的单栏模板、PDF/Word 导出；进阶模板与高频导出需会员。
- **中文排版质量**：高，国内商业标杆，模板与范文量最大。
- **双语支持**：中文为主，有英文模板。
- **优缺点**：优——内容生态（范文/岗位模板）无开源项目能比；缺——核心闭源、付费墙、数据在云端。
- **维护状态**：商业运营活跃。对开源 skill 的价值是**对标对象**：其 ATS 规范（忌嵌套表格、图片文字、特殊字符）与岗位范文结构值得借鉴，但不可复制其模板资产。

---

## AI 简历优化 skill 群（2026 年涌现，星数普遍小）

这一批是「Claude skills 中文简历」生态的真实面貌：2026 年集中出现、单个星数多在个位到百位、方法论高度趋同——JD 拆解、证据追问、STAR 改写、防编造、ATS 关键词。

- **coinluu/resume-jd-optimizer-cn**：JD 驱动中文优化，证据映射（已覆盖/弱覆盖/未覆盖/不建议硬凑）、ATS 纯文本版、面试追问，MIT。
- **ouxxyy/jd-resume-match**：可复算匹配分 + 原文行号证据引用 + 离线 HTML 报告 + 本地 MCP，明确声明非 ATS 官方分、不做排版。
- **snowmays/jdfit**：在原 DOCX 上优化并用 Word 原生批注解释每处修改，五维评分，适合要交 Word 的场景。
- **xfq/OfferHunter**：STAR 四行式项目写法、双语示例、HTML/LaTeX 模板，面向 AI 岗位。
- 第三方横评（claudecodehq）还收录 asu-resume-skill、resume-tuning、resume-coach、HeiGe-Resume、resume-builder-cn、cn-resume-optimizer 等 11 个中文 skill，定位差异在：猎头式百分制打分、扫描件/图片输入、校招 vs 社招区分、「参与/负责/主导」用词分级、中文名与可验证指标保留。

## 结论：对做中文/双语简历 skill 的启示

1. **三层生态已分明**：内容模板（ResumeSample）→ 排版引擎（LaTeX/Typst/Markdown）→ AI 生成器/skill。星数最高的仍是老内容模板，但增长与活跃全在 AI 编辑器（魔方简历）与 skill 类。
2. **中文排版的胜负手**：一页纸控制、证件照、教育四要素（院校/学历/专业/精确年月）、中英混排空格与标点、字体嵌入后 PDF 文本可检索（CMap 不乱码）。Typst（OrangeX4、golixp、StoneLL1 内置）正取代 LaTeX 成为新模板默认引擎。
3. **双语的真需求是「双版同步」而非「能写英文」**：做得最好的是 leochiu-a（专有名词不译、原稿标记）、CV-Tailor（增量重译+术语表）、StoneLL1（中英模板各 9 套）。手工维护两份 tex/md 是所有老方案的共同痛点。
4. **国内 ATS 规则是中文独有壁垒**：北森/Moka/BOSS 直聘的字段解析、纯文本粘贴版、HR 招呼语；海外版则要反向删除年龄/婚育/政治面貌/照片（EEO 红线）。CV-Tailor 的双轨透视是最完整的公开实现。
5. **防编造已成共识卖点**：数字来源分级、事实追溯、证据行号、可复算评分——AI 简历 skill 若还停留在「帮你润色」，已被这一批甩开。
6. **许可证陷阱**：魔方简历（Apache+非商业）、CodeCV（声明勿商用）、mdnice（无许可证）、木及（GPL+基础版开源）都不是可自由商用的真开源；MIT 的猫步、AniChikage open-resume、Magic-Resume、CV-Tailor、StoneLL1 才适合做底座或借鉴代码。
7. **同名混淆风险**：magic-resume 有两家、open-resume 至少三家，引用/对标时必须带 owner。
