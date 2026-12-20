# 简历痛点全网调研：求职 / 个人展示 / 求学·考研·留学

> 调研日期：2026-12-20（Asia/Shanghai）
> 方法：`browser.search` 联网检索，覆盖 Reddit r/resumes / r/jobsearchhacks 转述、知乎、牛客、V2EX、Hacker News、Product Hunt、HR/招聘者视角文章、ATS 数据溯源、AI 简历识破讨论，以及中文求职/考研/留学指南对小红书、B站、即刻等平台讨论的二次转述。
> 证据边界（重要）：小红书、B站、即刻的站内帖子/视频在公开搜索索引中召回很差，本轮多为指南站转述其共识（如 HR 7 秒扫描、AI 套话、模板避雷），未直接抓到站内原帖。因此下文凡标注「小红书/B站/即刻（转述）」者，证据强度低于知乎/牛客/V2EX/HN/Product Hunt 的可点开原文；不把转述冒充原帖。所有数字均标注来源与口径，营销站数字与可溯源研究分开写。

---

## 0. 一句话结论

简历的根本痛点不是「不会排版」，而是**三重陌生叠加**：不知道这份文件是给谁、在几秒内、按什么规则做淘汰决策的；不知道自己的经历里什么算证据；不知道同一份经历在不同行业/国家/场景（求职 vs 导师 vs 个人展示）要换成哪套语言与形态。现有解法大多只解决其中一层：模板站解决「好看」，AI 工具解决「写满」，攻略文解决「知道规则」，但很少有工具先做**场景判定 + 证据挖掘 + 可追问校验**，再产出文件。于是用户在「空白焦虑 → 套模板/AI 代写 → 同质化/编数 → 被识破或面试答不上」之间循环。

三类场景的决策逻辑完全不同，混用是最大事故源：

| 场景 | 读者 | 决策 | 时间 | 核心问题 |
|---|---|---|---|---|
| 求职简历（Resume） | ATS 解析 + HR + 用人经理 | 要不要给面试 | 初筛约 6–7.4 秒（TheLadders 眼动，见 §3.7） | 你能不能干这个岗、证据在哪 |
| 个人展示简历（个人站/作品集/名片） | 合作方、客户、同行、陌生访客 | 要不要记住你、联系你、信任你 | 黄金 3 秒定去留（个人站指南口径） | 你是谁、独特在哪、作品深度如何 |
| 求学/考研/留学（复试简历 / Academic CV / SOP 配套） | 导师、复试组、招生委员会 | 能不能读研、能不能被带、方向匹不匹配 | 导师扫几十秒、邮件约 3 分钟（考研指南口径） | 有没有科研潜力与基础、经不经得起追问 |

---

## 1. 痛点清单（每条：痛点 / 证据 / 现有解法不足）

### 1.1 完全陌生：不知道简历是什么、写什么、怎么展示、用什么语言、必备项有哪些

**痛点。** 新手（尤其应届、跨考、第一次投律所/外企/留学）连文档类型都分不清：Resume vs CV vs 个人陈述 vs 自传 vs 作品集；不知道必备模块与顺序；不知道该用中文还是英文、正式语还是口语；打开模板对着「实习经历」栏光标闪烁。

**证据。**
- 中文把 CV 与 Resume 都译成「简历/履历」，字面分不出；美国分得很清（Resume=1 页企业求职、CV=多页学术），英国/欧洲却几乎同义，这是中文用户最易混淆处。见 https://prepedu.com/zh-hant/blog/resume-vs-cv-in-english 与 https://cv.mianlingai.com/guide/english-resume （后者给出对照：中文常见照片/年龄/婚姻，英文只写姓名+联系方式；中文职责段落式，英文成就量化动词短句）。
- 知乎「没有实习经历怎么写简历，校园经历也不怎么多？」高赞答直言：帮过的学生起码三分之一是「简历空白户」，打开模板盯着实习栏光标一直闪。https://www.zhihu.com/question/666124722/answer/3616787822
- V2EX 技术简历帖指出：大多数人找个模板一句句改，根本不知道这个地方为什么这样写、会有什么效果。https://global.v2ex.com/t/989645
- 考研复试简历不是求职简历：求职比「会不会干活」，复试比「能不能读研、能不能被带」，同一素材角度完全不同；简历是提纲、个人陈述是故事、研究计划是方案、邮件是敲门砖。https://www.yikaoyan.com/guides/2027-retest-resume-flagship-guide

**现有解法不足。** 攻略文把定义讲得很全，但用户当下要的是「我这一种情况该交哪份、第一行写什么」；模板站默认用户已知道类型，直接让填空。缺一个**先问场景（投给谁/哪个国家/哪个行业/什么阶段）再决定文档类型、语言、模块顺序**的入口。

### 1.2 没经历怎么写：空白户、零实习、校园经历也少

**痛点。** 自认「什么都没做过」：没实习、社团拿不出手、竞赛系内三等、兼职是收银/奶茶、成绩平平。怕写了露怯，不写又空；更怕被教唆造假。

**证据。**
- 知乎同帖给出五类深挖：学校活动、竞赛、团体/科研项目、志愿者/助理、兼职；并强调 0 实习只要证明能力适合也能拿 offer，关键是挖经历+包装+差异化。https://www.zhihu.com/question/666124722/answer/3616787822
- 同帖另一答：真空白时只能靠三件事——对目标岗位的理解热情、最低风险承诺、接下来 4–8 周能补上的一件事；最大禁忌是「什么岗位都能做」，HR 不知道把你放哪个池子。出处同上。
- 牛客应届标本帖：学历不占优时靠可验证证据抢第一印象（开源身份、star、论文、线上系统），「能搜到的证据 > 你自己说的形容词」。https://www.nowcoder.com/discuss/917446188943572992

**现有解法不足。** 范文多是「有经历的人怎么写得更好」，对真空白只给鼓励话术；AI 工具在素材不足时倾向编造（见 1.10）。缺**经历挖掘访谈**：按五类逐项追问动作/数字/产出物，并诚实区分「可写 / 需补一件现在能做的事 / 不该写」。

### 1.3 量化成果：只会写职责，不会写结果；没数据更不会写

**痛点。** 满屏「负责日常…协助完成…参与…」，HR 看不出规模与水平；被要求量化后又卡在「我就是拧螺丝，哪有数字」，或随手编一个整百分比。

**证据。**
- 多源一致把「duties instead of achievements / 没有数字」列为头号错误：规模本身也是数字（团队人数、站点、预算、班次）。https://flowresume.io/guides/resume-mistakes-fixes/ ；https://www.workplacea.com/blog/common-resume-mistakes
- 中文指南：形容词无信息量，有数据用数据、没数据找过程指标（工单量、客户数、文档篇数、活动场次）；STAR 里行动+结果不可省。https://www.100fenjianli.com/job_message/job_power/305
- 技术简历量化指标库：性能/规模/成本/质量/业务/工程效率六维；真没数据可用量级估算、相对值、去监控/汇报里捞、退而写场景规模；并警告「没有数字的经历 ≈ 没写」。https://743v45.github.io/di4urp/posts/tech-resume-content/
- 考研版量化三来源：过程量、结果量、相对量，数字必须真实可解释。https://www.yikaoyan.com/guides/2027-retest-resume-flagship-guide

**现有解法不足。** 公式（强动词+动作+量化）人人会背，难在**从用户流水账里挖出可辩护的数字口径**（分子分母、周期、对比基线）。现有 AI 常直接补「提升 30%」式圆数，反成识破信号（见 1.10）。

### 1.4 模板选择：好看 vs 能过筛 vs 不撞衫

**痛点。** 双栏深色侧边栏、进度条技能、图标色块看起来高级，投网申却解析错乱；套热门模板又与竞争者撞脸；不知道自己内容量适合单栏还是双栏。

**证据。**
- 双栏在 ATS 里按左到右横向读取会串行，图片/图标/特殊字体致无法识别；建议网申用上下布局、邮件/纸质可用左右布局，准备两版。https://www.pandaresume.cn/resume-templates/two-column ；https://15386.cn/a/475067.html
- V2EX 招聘方视角：不要照搬热门模板，竞争对手也在干一样的事，技能介绍毫无亮点；简历都不肯动脑易被认为不爱动脑。https://v2ex.com/t/623704
- Product Hunt 上 GetAResume 作者自述试过的工具各错一处：贵、对齐差、不 ATS 友好、满屏通用 AI 文本、导出 PDF 带水印且文字不可复制。https://www.producthunt.com/p/getaresume-app/getaresume-app
- Enhancv 评 Resume.io：创意模板有真实 ATS 风险，多数模板只是同一底层布局的变体；AI 建议机械、通用关键词插入能过扫描却让真人觉得公式化。https://enhancv.com/blog/resume-io-review/

**现有解法不足。** 模板站按「风格」分类，不按**内容量/投递渠道/行业惯例**推荐；不做导出后解析自测（复制粘贴顺序、字段错位）。用户为颜值付费，代价在初筛才暴露。

### 1.5 ATS 与网申机筛：恐惧被机器秒拒，却不知机器到底怎么筛

**痛点。** 听过「75% 简历被 ATS 淘汰」后过度优化：堆关键词、白字隐藏、技能表塞 20+ 词；或反过来完全不顾解析，整页截图式 PDF 投递。

**证据（须分口径）。**
- **神话溯源**：75% 说法源于 2012 年已倒闭公司 Preptel 的销售话术，无发表方法；Enhancv 2025 年访谈 25 位美国招聘者，23 位（92%）称系统不因格式/内容/设计自动拒绝，真正自动过滤是 knockout questions（84% 依赖，如工作授权/证书/地点），44% 有 AI fit score 多作参考。样本小、非全国代表。https://www.scowter.com/guides/ats-rejection-statistics ；https://www.kraftcv.com/blog/ats-myths-debunked-resume-rejected-2026
- **营销站仍在传播旧数字**：75% 被 ATS 拒、99% Fortune 500 用 ATS、格式错误占 ATS 拒绝最高 25%、43% 合格者被 ATS 拒（哈佛/埃森哲转述）等，见 https://writecv.ai/blog/resume-statistics-2026 与 https://www.resumethrive.com/resume-statistics-every-job-seeker-should-know-in-2025/ ——引用时必须注明这是二手汇总、与上条溯源冲突。
- **中国网申实情（转述）**：大厂 ATS 关键词匹配、央国企网申淘汰率最高约 70%（机器卡学历/年龄/专业硬条件，人工看实习/证书/照片）；Moka/北森/飞书招聘/Workday 先解析再进 HR 后台。https://15386.cn/a/475067.html ；https://www.mianlingai.com/blog/how-to-write-resume-guide-2026/
- Reddit r/jobsearchhacks 转述案例：朋友求职四个月几乎无回音，问题在双栏布局让 ATS 把职位与日期拼成乱码、职责无量化、缺 JD 关键词（campaign/analytics/SEO 等）、废话 objective。https://m.economictimes.com/news/international/us/employee-reviews-friends-resume-and-finds-5-mistakes-that-were-getting-her-rejected-check-yours-before-applying/amp_articleshow/127408031.cms
- 隐藏白字会在 ATS 导出时显形，显欺骗；技能单独罗列 20+ 的拒绝率远高于融入经历描述（Edligo 2025 转述，样本 1000 份被拒简历）。https://www.kraftcv.com/blog/ats-myths-debunked-resume-rejected-2026

**现有解法不足。** 工具卖「ATS 分数」制造焦虑，却不区分**解析失败（真问题）/ 关键词缺口（可补）/ knockout 硬条件（改简历没用）**；也不告诉用户 75% 是神话。缺诚实的机筛自测：文本可复制顺序、标准标题、单栏、关键词自然嵌入经历而非堆表。

### 1.6 一页还是两页：怕太短显单薄，怕太长被嫌不会取舍

**痛点。** 应届硬凑两页、资深压一页压到 8 号字；第二页只剩三行；双栏第二页左栏空一长条。

**证据。**
- HN 经典争论：一方「One page. Only one page」讲故事取舍，另一方斥把整个职业塞一页是 belittle 自己、两页不可约复杂度可以接受。https://news.ycombinator.com/item?id=13379733
- 数据口径在变：2025 年窄多数 HR（51%）偏好两页、82% 认为 1–2 页可接受（One Simple Resume 汇总）。https://www.onesimpleresume.com/resume-statistics
- 中文共识：应届一页、社招两页以内、第一页上半放最匹配内容；3 年以内尽量一页。https://www.qituowang.com/portal/191121.html
- 行业硬线：投行 Analyst/Associate/VP 一页无例外，第二页信号是不会 prioritize；学术 CV 无页数上限，PhD 申请者 2–3 页。https://www.wallstreetguide.net/post/investment-banking-resume-the-one-page-template-that-gets-interviews ；https://www.verabytesoftware.com/blog/academic-cv

**现有解法不足。** 「一页优先」口号不解决取舍顺序；自动「智能一页」缩字号牺牲可读性。缺按**年限/行业/场景定页数 + 先强后弱排序 + 砍什么**的决策。

### 1.7 HR 视角：7 秒扫描与前三分之一

**痛点。** 用户按自传顺序写（自我评价占满首屏），HR 却只扫顶部定位、最近经历、数字动词、硬技能；最重要的证据埋在第二页。

**证据。**
- TheLadders 眼动：初筛平均 7.4 秒（2012 年 6 秒、2018 年更新），80% 时间在 6 个数据点；招聘者平均每岗看 40–60 份、首筛淘汰约 80%（LinkedIn Talent Solutions 转述）。https://www.onesimpleresume.com/resume-statistics ；https://writecv.ai/blog/resume-statistics-2026
- 中文 F 型动线拆解：0–1.5 秒看姓名/联系方式/求职意向，1.5–4.5 秒纵扫时间线，4.5–6.5 秒抓数字动词，6.5–7 秒核硬技能学历。https://www.mianlingai.com/blog/how-to-write-resume-guide-2026/
- 牛客版三确认：5 秒你是谁投什么岗、30 秒关键词与可核验证据、面试能按写的追问圆上。https://www.nowcoder.com/discuss/917446188943572992

**现有解法不足。** 攻略讲动线，工具不做**首屏审计**：合上 PDF 能否复述定位、最硬证据是否在第一屏、每段首行是否有关键词+结果。

### 1.8 证件照与个人信息：放不放、放什么、哪国哪行哪样

**痛点。** 国内习惯放证件照、写性别/年龄/政治面貌/籍贯；投外企/英文简历放了反成歧视风险；投律所/金融放花哨照显不专业；不放又怕央国企/传统行业觉得不完整。

**证据。**
- 国家分界：美国/加拿大/英国/爱尔兰/澳洲/新西兰不放（EEOC、Equality Act 2010 等反歧视）；德国/法国/南欧/中东/日本/中国常预期放，德国 Bewerbungsfoto 有专门形制；跟岗位所在国惯例走，不跟居住国。https://novoresume.com/career-blog/including-photo-on-resume ；https://www.hirabble.com/blog/resume-format-by-country ；https://dsyn.studio/blog/resume-photo-by-country
- 行业分界：法律简历黑白单栏无照片（除非明确要求）、无自我评价长段；身高体重婚育出现易被怀疑职业判断力。https://www.qituowang.com/portal/187964.html ；V2EX 开发岗建议尽量不放照片、分散注意力。https://v2ex.com/t/623704
- 中文应届指南内部也冲突：一处称「一定要放证件照、不正式第一眼被 pass」，另一处称除非明确要求否则不放、生活照自拍过度修图减分。https://www.zhihu.com/question/666124722/answer/3616787822 ；https://www.qituowang.com/portal/191121.html

**现有解法不足。** 模板默认带照片位，用户被版式推着放；工具不按**目标国家×行业×雇主类型（外企总部惯例）**给放/不放与个人信息清单（政治面貌、籍贯、婚姻、身份证号绝不放等）。

### 1.9 双语与翻译：中译英的翻译腔、时态、术语与形制全错位

**痛点。** 把中文简历逐字译英：was responsible for…、放照片年龄婚姻、自我评价直译、时态混乱、学位/学校/证书名不地道；律所/外企要中英双版不知合一还是分开；留学 CV 与求职 Resume 混做。

**证据。**
- 英文简历五误区：直译翻译腔、放个资、一份投所有岗、表格文本框图标、时态混乱（现职现在时、离职过去时）。https://cv.mianlingai.com/guide/english-resume
- 律所投递：同时要求中英文又未要求分开时，可合成一份 PDF 中文在前英文在后；附件名如「院校－姓名－毕业年月.pdf」。https://15386.cn/a/474728.html
- V2EX 在线简历模板做中英双语对应、删 zh 即单语，部署 GitHub Pages/Netlify——个人展示场景的双语维护成本。https://www.v2ex.com/amp/t/351441

**现有解法不足。** 机翻/AI 直译保留中文逻辑（职责段落、谦辞、集体主语）；缺**重写而非翻译**：强动词成就句、量化前置、个资删减、术语对照（法考/四六级/GPA 换算/学位名）与双版一致性校验（日期、数字、职位名两版对齐）。

### 1.10 AI 味与同质化：被识破、编数、面试答不上

**痛点。** 用 ChatGPT/DeepSeek 代写后满屏赋能/闭环/抓手或 leverage/spearheaded，条目等长、圆百分比、技能表复读 JD；HR 一眼识破，或面试追问口径即崩；所有人用同一模型写得一模一样。

**证据。**
- 招聘者不用 AI 检测器，靠模式匹配：条目等长、动词膨胀与职级不符、通用 summary、圆数无基线、孤儿技能（只在技能表出现）。https://hireflow.net/blog/how-recruiters-spot-ai-resumes ；https://www.bloomcareer.io/blog/ai-resume-red-flags
- TopResume 2025 年 5 月 600 名美国 hiring manager 调查：33.5% 称 20 秒内能认出 AI 简历；Resume Now 2025 转述 62% 雇主拒绝缺个性化的 AI 简历。https://resumeproofed.com/blog/can-recruiters-tell-chatgpt-resume ；https://resumevera.com/blogs/can-recruiters-tell-chatgpt-resume
- 词频证据：佛罗里达州立大学研究 ChatGPT 发布后 delve 等词频暴涨（delve 近 15 倍），集群出现即露馅。https://resumeproofed.com/blog/can-recruiters-tell-chatgpt-resume
- 中文版四破绽：空洞大词、无口径百分比（35% 分子分母答不上）、复读 JD、花哨排版解析乱码；自检法是删掉公司岗位名看句子换岗是否仍成立。https://www.mianlingai.com/blog/ai-resume-making-optimization-guide-2026/
- Product Hunt 新产品以此为卖点反证痛点：RoleFit 主打 zero-hallucination、只抽真实事实、指标留 [X%] 占位，因朋友被 AI 编数在面试绊倒；ARIV/GetAResume 主打只用真实经历定制。https://www.producthunt.com/@mich_liuph/activity ；https://www.producthunt.com/products/ariv-2
- 估计约 46–50% 求职者已用 AI 写简历（Resume Genius 2025 等转述），同质化是结构性结果。https://writecv.ai/blog/resume-statistics-2026

**现有解法不足。** 「去 AI 味」工具多做同义词替换，不解决**无事实输入**的根源；检测器不可靠。正确边界是 AI 做压缩与 JD 对照、人守事实与数字——但多数产品默认一键代写、鼓励交初稿。

### 1.11 投递定制：一份海投 vs 每岗重写一小时

**痛点。** 知道要定制，却投几十上百岗没精力；母版与定制版版本混乱；定制过头变成复读 JD。

**证据。**
- 定制 vs 未定制面试率 5.7% vs 3.1%（Huntr 2024-10 至 2026-07 tracker 数据）；61% 招聘者直接刷掉明显未定制的简历（CareerBuilder 2023 转述）。https://www.scowter.com/guides/ats-rejection-statistics ；https://writecv.ai/blog/resume-statistics-2026
- Product Hunt ARIV 创始人：朋友同一份投 100 岗无回音，每岗重写要一小时。https://www.producthunt.com/products/ariv-2
- 中文实操：维护母版、每投花 3 分钟改意向/置顶相关经历/补关键词；或 20 分钟定制胜海投 200 份。https://www.mianlingai.com/blog/how-to-write-resume-guide-2026/ ；https://www.rlut.cn/news/tljsfjldscdhddnlclwtchsxxgcfjnxjlrhtcxmjlhhxjnrjlsmnzzmsgdyj.html
- HN 早期观点：每家公司一份定制一页、附项目附录。https://news.ycombinator.com/item?id=999432

**现有解法不足。** 工具要么全自动重写（编造/复读风险），要么让用户手动复制改。缺**母版素材库 + 只改三处（意向、顺序、同义词）+ 变更对照确认**的轻定制流程（GetAResume 的 master resume 勾选模式是少数对症设计）。

### 1.12 文件命名、格式与投递礼仪：最后一步翻车

**痛点。** 文件名「简历.pdf / 新建文档 / 最终版改2」、发 Word 跨设备跑版、网盘链接要权限、邮件标题「个人简历」正文「请查收」、附件点开是旧版。

**证据。**
- 律所 HR 问卷（近 30 位，2022 年采集）：标题正文附件全叫个人简历、涉及三团队 HR 还得回信问投哪个方向；建议点开附件自查、直接附 PDF 不放需登录网盘、命名院校－姓名－毕业年月。https://15386.cn/a/474728.html
- 字节 HR 建议（牛客转述）：命名岗位+姓名+毕业时间+学校+专业，PDF 1–2 页；中文通用式姓名-应聘岗位-年限/毕业年份-手机号.pdf。https://15386.cn/a/475067.html ；https://www.mianlingai.com/blog/how-to-write-resume-guide-2026/
- 考研导师邮件：标题姓名-本科学校-报考专业-初试分数、附件姓名-报考专业-简历.pdf、正文 300–500 字、不群发。https://www.yikaoyan.com/guides/2027-retest-resume-flagship-guide
- 英文/学术：Firstname-Lastname-Resume.pdf、Surname_Firstname_CV.pdf，文件名不带重音符防 ATS 解析错。https://hpx07.me/blog/developer-resume-tips ；https://scholarsofa.com/academic-cv-for-phd-and-scholarship-applications/

**现有解法不足。** 编辑器导出默认名不管投递语境；不生成配套邮件标题/正文/签名，不做发送前自发试读与版本登记（投了哪家哪版何时）。

### 1.13 行业惯例差异：法学 / 金融 / 科技 / 学术各有一套潜规则

**痛点。** 用互联网花哨模板投律所、用学术长 CV 投企业、用通用版投投行，都在第一眼被判「不懂行」。

**证据。**
- **法学**：合伙人扫不超过 30 秒看能否省时间，HR 看硬门槛与格式专业，中年级律师看要不要重教文书；结构越难替代越靠前（教育→法考→实务→学术写作→语言），机构写全称、法考写 A 证与分数（可观才写）、诉讼与非诉至少两版、实习写清到岗/每周天数/时长。https://www.qituowang.com/portal/187964.html ；https://15386.cn/a/474728.html
- **金融/投行**：一页、衬线字体 Times New Roman/Garamond 10–11pt、0.5 英寸边距、教育置顶 GPA 两位小数、每条 deal bullet 含交易类型规模/对手方/亲自做的模型文档/结果；视觉出挑是负信号，一个 typo 即 ding。https://wadecv.com/investment-banking-resume ；https://www.honestquo.com/blog/investment-banking-resume-template ；https://www.wallstreetplaybook.org/blog/investment-banking-resume-checklist
- **科技**：单栏无技能条、GitHub/博客/在线 demo 可点且有维护才放（空主页不如不放）、项目写问题→方案→结果与取舍、关键词标亮级而非熟悉级、Markdown/LaTeX/Typst 与 JSON 结构化维护是程序员特有诉求。https://www.nowcoder.com/discuss/917446188943572992 ；https://v2ex.com/t/623704 ；https://us.v2ex.com/t/775455
- **学术**：无页限、发表按类型分组（同行评审/章节/会议/预印本/under review 诚实标注）、引用格式统一、自己名字加粗、ORCID/Google Scholar、导师与论文题目；企业式 objective+照片+软技能表是错体裁。https://cvida.io/articles/academic-cv ；https://www.researchbench.co.uk/guides/academic-cv/ ；https://scholarsofa.com/academic-cv-for-phd-and-scholarship-applications/

**现有解法不足。** 通用模板库按颜色分，不按行业潜规则分；范文不解释「为什么这行必须在这」。缺行业包：模块顺序、字体页数、必写/禁写、bullet 公式、证据类型。

### 1.14 应届生 / 转行 / 空窗：身份转换的叙事难题

**痛点。** 应届硬套社招模板、教育背景放前面怕丢人；转行者职衔与目标岗全不匹配、时间线显不相关；空窗/跳槽/二战/跨考不知解释还是遮掩。

**证据。**
- 应届与社招差在证据类型：应届用课程项目/竞赛/实习/社团证明，教育靠前不丢人；社招用业绩。https://www.qituowang.com/portal/191121.html
- 转行本质是翻译问题：旧行业语言写旧工作，招聘者只见不相关；要用目标行业语言重述可迁移技能、hybrid 格式技能置顶、summary 明说转换而非道歉；分三层（直接迁移/相邻/真缺口需补证）。https://www.aurapal.org/blog/career-change-resume ；https://simplecv.io/blog/how-to-write-a-resume-for-a-career-change-with-no-experience/
- 未解释的空窗、日期重叠、拉长结束日期遮空窗是最易被背调识破的谎。https://flowresume.io/guides/resume-mistakes-fixes/ ；https://www.workplacea.com/blog/common-resume-mistakes
- 考研四类写法差异：跨考/二战/工作后/无科研各有主体段落与重点。https://www.yikaoyan.com/guides/2027-retest-resume-flagship-guide

**现有解法不足。** 模板按时间倒序默认线性人生；缺身份转换叙事：定位行、迁移映射表、缺口补证计划、空窗一句诚实解释的位置。

### 1.15 个人展示简历：不是求职，却被迫用求职格式介绍自己

**痛点。** 独立开发者/设计师/创作者/学者要给合作方与公众看：PDF 一页装不下作品过程，个人站又不知放什么、怕自夸、怕没人看、维护双语与更新成本高。

**证据。**
- 独立站简历不是把 PDF 搬上网，而是个人数字展厅/动态职业叙事：展示思考过程、项目深度、个人品牌；四大模块为品牌宣言、核心项目陈列（STAR-PLUS 加复盘）、技能矩阵、关于我与连接点。https://www.xiaotaopu.com/article/1973.html
- 产品形态印证：把简历变个人网站、作品详情页、从已有简历沿用内容、草稿确认再发布、调整展示区块与联系方式。https://talencat.cn/personal-website
- 程序员个人站传统：Hugo Academic 主题改项目展示、中英双语、GitHub Pages/Netlify 部署，门槛在搭建维护而非内容。https://www.v2ex.com/amp/t/351441

**现有解法不足。** 求职工具导出的是一次性文件，不支持**一源多形态**（一页 PDF / 个人站 / 名片链接 / 双语版同源更新）；展示型文案又易写成空泛形容词，缺作品叙事与证据链接规范。隐私分级（哪些联系方式公开）也常被忽略。

### 1.16 求学/考研/留学专属：导师匹配、材料套件与时机

**痛点。** 不知复试前能不能联系导师、邮件群发套话、简历写成求职版、个人陈述写成抒情散文、研究计划与简历素材重复劳动、材料不齐失去资格。

**证据。**
- 先读院校规定：部分院校明确复试前不联系导师或统一走学院邮箱，先确认规则再决定发不发；只联系 1–2 位方向匹配导师、不群发不抄送、至少读导师 1–2 篇论文。https://www.yikaoyan.com/guides/2027-retest-materials-flagship-guide ；https://mtoutiao.xdf.cn/kaoyan/202502/14094811.html
- 复试简历是面试提问提纲：写什么就可能被问什么，一页、真实、可追问；每条做追问演练（为什么做/困难/重做怎么改），答不上删改。https://www.yikaoyan.com/guides/2027-retest-materials-flagship-guide
- 留学/博士：硕士与早期 PhD 申请 CV 两页为宜、博后 3–5 页，发表状态诚实标注、无发表宁可删该节不注水。https://scholarsofa.com/academic-cv-for-phd-and-scholarship-applications/

**现有解法不足。** 考研工具多卖模板与邮件话术，不做**素材套件一致性**（简历/陈述/研究计划/邮件同一事实不同切面）与规则核查（学校当年办法、时机、附件清单）。

### 1.17 诚信与可追问性：包装边界没人划线

**痛点。** 「包装可以狠」到哪算造假？头衔膨胀、团队成果算个人、技能写精通、数字估算不标注，面试一追问全崩，还可能背调出局。

**证据。**
- 牛客：包装可以狠，但面试要能圆上；每一句都是面试题，写不圆别写。https://www.nowcoder.com/discuss/917446188943572992
- 技能只列能聊 5 分钟的、链接空主页不如不放、数字不编。https://hpx07.me/blog/developer-resume-tips ；https://tutorialscenter.com/interview-questions/resume-portfolio
- 错别字代价：77% 雇主称 typo 触发立即拒绝（汇总口径 59–77% 随方法年份变）；联系方式打错是无声出局。https://www.onesimpleresume.com/resume-statistics

**现有解法不足。** 润色工具只管好听不管可辩护；缺逐条**追问演练与证据标注**（事实/估算/团队成果中个人边界）。

### 1.18 工具本身的痛点：付费墙、水印、订阅与隐私

**痛点。** 花 45 分钟做完才发现下载要付费、试用自动续费难取消、导出带水印或文字不可复制、简历数据上云隐私不明。

**证据。**
- Product Hunt 上 Resume.io 评分 1.3/5，投诉几乎全在计费：试用转订阅无清晰警告、取消失败、取消后继续扣费、拒绝退款；Reddit 同样怒在订阅而非编辑器。https://enhancv.com/blog/resume-io-review/
- Infinite Resume/RoleFit 等新品以免费无水印、无 $15 下载墙、不用 $30/月订阅为核心卖点，反证存量痛点。https://www.producthunt.com/@satish_pophale/activity ；https://www.producthunt.com/@mich_liuph/activity
- 中文工具对比把免费导出边界与数据隐私（云同步 vs 仅存本地浏览器）列为选型维度。https://www.mianlingai.com/blog/ai-resume-making-optimization-guide-2026/

**现有解法不足。** 商业模式与用户低频需求（几周用完）冲突；本地优先、无水印导出、数据可带走应是默认而非卖点。

---

## 2. 痛点 × 场景矩阵（速查）

| 痛点 | 求职 | 个人展示 | 考研/留学 |
|---|---|---|---|
| 不知文档类型/语言 | Resume vs CV、中文 vs 英文 | PDF vs 个人站 vs 名片 | 复试简历 vs 陈述 vs 研究计划 vs Academic CV |
| 没经历 | 零实习深挖五类 | 作品少先做一件可展示的 | 无科研用课程设计/竞赛/毕设 |
| 量化 | 业绩/过程指标 | 项目深度与复盘数字 | 过程量/结果量/相对量 |
| 模板/ATS | 单栏可解析、两版策略 | 视觉叙事、移动端 | 一页朴素、宋体黑体、学术引用格式 |
| 页数 | 应届 1 页、社招 ≤2、投行 1 | 不限，靠信息架构 | 复试 1 页、PhD CV 2–3 页 |
| 照片个资 | 按国家×行业 | 公开分级、品牌形象 | 一般不需照片（除非学校要求） |
| AI 味 | 套话/圆数/复读 JD | 空泛品牌宣言 | 抒情模板、动机套话 |
| 定制 | 每岗改三处 | 按受众调区块 | 按导师方向靠、读其论文 |
| 文件投递 | 命名+PDF+邮件 | 链接分享、SEO/打开速度 | 标题/附件命名/时机/不群发 |

---

## 3. 关键数据口径备忘（引用时防误用）

1. **7.4 秒**：TheLadders 眼动初筛平均，2012 年 6 秒、2018 年更新为 7.4 秒，是最常引数字，不等于 HR 只看 7 秒定生死。https://www.onesimpleresume.com/resume-statistics
2. **75% 被 ATS 拒**：2012 年 Preptel 销售话术、无方法，已被溯源为神话；Enhancv 2025 年 25 位招聘者中 92% 不自动拒绝。营销站仍在传 75%，引用须标注冲突。https://www.scowter.com/guides/ats-rejection-statistics
3. **定制面试率 5.7% vs 3.1%**：Huntr tracker 数据（2024-10 至 2026-07），非随机实验。出处同上。
4. **AI 识破**：33.5% hiring manager 称 20 秒认出（TopResume 2025，n=600）；62% 拒绝缺个性化 AI 简历（Resume Now 2025 转述）。均为自报，非检测准确率。https://resumeproofed.com/blog/can-recruiters-tell-chatgpt-resume
5. **投递量**：2025 年平均每岗 257.6 份申请（Employ 2025，经 HR Dive 转述），约 4–6 人进面试。https://www.onesimpleresume.com/resume-statistics
6. **中国网申 70% 淘汰、85% 大厂 ATS**：中文指南转述，无原始调研链接，作方向参考不作定论。https://15386.cn/a/475067.html

---

## 4. 对简历 Skill 的启示（推测，与上文证据分开）

以下为基于证据的产品推断，非调研事实：

1. **入口先分诊**：场景（求职/展示/考研留学）× 国家语言 × 行业 × 阶段，决定文档类型、页数、照片、模块顺序，再谈内容。
2. **证据库而非一次性文件**：母版素材（经历、数字口径、产出链接）一源多出——求职一页、定制版、双语版、个人站、复试一页同源更新。
3. **挖掘访谈补空白**：按五类经历追问动作/数字/产出；真空白给 4–8 周补证计划，不编造。
4. **量化带口径**：每数字标注基线/周期/个人边界，圆数与无口径百分比拦截。
5. **双过筛自测**：机器关（可复制顺序、单栏、标准标题、关键词自然嵌入）+ 人眼关（首屏定位、5 秒复述、最硬证据置顶）。
6. **去 AI 味靠事实密度**：禁词表只是表层，核心是具体动作、工具、约束、取舍与可核验链接；逐条追问演练。
7. **投递套件**：文件名、邮件标题正文、附件自查、版本登记、导师联系规则核查一并交付。
8. **诚实数据观**：不卖 ATS 神话分数，区分解析失败/关键词缺口/硬条件 knockout。

---

## 5. 主要来源索引

- 知乎零实习：https://www.zhihu.com/question/666124722/answer/3616787822
- 牛客应届标本与筛选视角：https://www.nowcoder.com/discuss/917446188943572992
- V2EX 技术简历（招聘方/程序员）：https://v2ex.com/t/623704 ；https://global.v2ex.com/t/989645 ；https://us.v2ex.com/t/775455 ；https://www.v2ex.com/amp/t/351441
- Hacker News 一页争论：https://news.ycombinator.com/item?id=13379733 ；https://news.ycombinator.com/item?id=999432
- Product Hunt 工具痛点：https://www.producthunt.com/p/getaresume-app/getaresume-app ；https://www.producthunt.com/products/ariv-2 ；https://enhancv.com/blog/resume-io-review/
- ATS 溯源与数据：https://www.scowter.com/guides/ats-rejection-statistics ；https://www.kraftcv.com/blog/ats-myths-debunked-resume-rejected-2026 ；https://www.onesimpleresume.com/resume-statistics
- AI 识破：https://hireflow.net/blog/how-recruiters-spot-ai-resumes ；https://resumeproofed.com/blog/can-recruiters-tell-chatgpt-resume ；https://www.mianlingai.com/blog/ai-resume-making-optimization-guide-2026/
- HR 扫描与中文实操：https://www.mianlingai.com/blog/how-to-write-resume-guide-2026/ ；https://15386.cn/a/475067.html
- 法学：https://15386.cn/a/474728.html ；https://www.qituowang.com/portal/187964.html
- 金融：https://wadecv.com/investment-banking-resume ；https://www.wallstreetguide.net/post/investment-banking-resume-the-one-page-template-that-gets-interviews
- 学术/留学：https://cvida.io/articles/academic-cv ；https://www.verabytesoftware.com/blog/academic-cv ；https://prepedu.com/zh-hant/blog/resume-vs-cv-in-english
- 考研复试：https://www.yikaoyan.com/guides/2027-retest-resume-flagship-guide ；https://www.yikaoyan.com/guides/2027-retest-materials-flagship-guide
- 照片国家惯例：https://novoresume.com/career-blog/including-photo-on-resume ；https://www.hirabble.com/blog/resume-format-by-country
- 个人展示：https://www.xiaotaopu.com/article/1973.html ；https://talencat.cn/personal-website
- 转行：https://www.aurapal.org/blog/career-change-resume ；https://simplecv.io/blog/how-to-write-a-resume-for-a-career-change-with-no-experience/
