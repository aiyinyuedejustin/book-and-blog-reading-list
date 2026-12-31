[系统书房](../README.md)　/　课程选读

# 南京大学《生成式软件工程》2026

**蒋炎岩 · 秋季学期**　[课程主页](https://jyywiki.cn/GSE/2026/)　·　[视频回放](https://space.bilibili.com/202224425/lists/8942017?type=season)　·　[18 讲与 4 个实验](#lectures)　·　[447 条课件链接](appendix-links.md)

当一份能跑的作业只需要一句话，怎样知道交作业的人到底学会了什么？可以先读[最后一讲](https://jyywiki.cn/GSE/2026/lect18.md)。成绩单里的一个逗号、一次调错的缓存，都能用来检验自己有没有看懂一个系统。

<a name="books"></a>

## 从问题选一本书

| 带着这个问题读 | 书房导读 | 起点 |
| --- | --- | --- |
| 看懂一个例子，怎么判断换个场景还会用？ | [人是如何学习的](../books/how-people-learn/README.md) | 第 2、3 章 |
| 为什么多几个人，交付反而更慢？ | [人月神话](../books/mythical-man-month/README.md) | 第 4 章，再读第 2 章 |
| 哪些判断可以交还给接口？ | [软件设计的哲学](../books/software-design/README.md) | 第 2、4、5 章 |
| 不能穷举输入时，怎样推理？ | [Structured Programming](../books/structured-programming/README.md) | 第一部分的两节短文 |
| 系统什么时候应该打断人？ | [Google SRE](../books/site-reliability-engineering/README.md) | 第 1 版第 4、6 章 |
| 反常现象何时会动摇既有解释？ | [科学革命的结构](../books/scientific-revolutions/README.md) | 第 II 章，再读第 VI 至 VIII 章 |

[原整理稿](#raw-books)为其中五本加了星标，表示整理者对课堂推荐程度的判断。书房还选入了[第 3 讲课件第 4 页](appendix-links.md#lecture-03)引用的《人是如何学习的》。关于《科学革命的结构》的线索来自课程视频整理，公开的第 18 讲文字稿未直接列出这本书。

**也可以只读一篇**　[自动化与人的判断](../articles/README.md#human)选了四篇原文，涉及人工接管、误删事故、使用者改造工具和 Agent 工作环境。

<a name="lectures"></a>

## 按讲次读

| 主题 | 课程讲义 | 实验与案例 |
| --- | --- | --- |
| 起点与版本 | [01 欢迎来到未来](https://jyywiki.cn/GSE/2026/lect1.md) · [02 提示词与上下文工程](https://jyywiki.cn/GSE/2026/lect2.md) · [03 版本管理（1）](https://jyywiki.cn/GSE/2026/lect3.md) · [04 版本管理（2）](https://jyywiki.cn/GSE/2026/lect4.md) | [实验 1 · 会成长的个人助手](https://jyywiki.cn/GSE/2026/lab1.md) |
| 需求与架构 | [05 软件工程的来龙去脉](https://jyywiki.cn/GSE/2026/lect5.md) · [06 需求和架构（1）](https://jyywiki.cn/GSE/2026/lect6.md) · [07 需求和架构（2）](https://jyywiki.cn/GSE/2026/lect7.md) | [实验 2 · Deeper Research](https://jyywiki.cn/GSE/2026/lab2.md) |
| 开发与演化 | [08 Agent Native 开发](https://jyywiki.cn/GSE/2026/lect8.md) · [09 DeepSeek Harness](https://jyywiki.cn/GSE/2026/lect9.md) · [10 软件的演化](https://jyywiki.cn/GSE/2026/lect10.md) | [把关规则与案例](https://jyywiki.cn/GSE/2026/p10/dsh-checks.html) |
| 验证与分析 | [11 软件质量保障（1）](https://jyywiki.cn/GSE/2026/lect11.md) · [12 软件质量保障（2）](https://jyywiki.cn/GSE/2026/lect12.md) · [13 软件分析工具](https://jyywiki.cn/GSE/2026/lect13.md) | [实验 3 · 蒸馏你自己](https://jyywiki.cn/GSE/2026/lab3.md) |
| 发布与生态 | [14 软件发布与运维](https://jyywiki.cn/GSE/2026/lect14.md) · [15 开源软件与生态](https://jyywiki.cn/GSE/2026/lect15.md) · [16 软件工程的未来](https://jyywiki.cn/GSE/2026/lect16.md) | [ICSE 历年论文主题](https://jyywiki.cn/GSE/2026/p16/icse-review.html) |
| 人因与回顾 | [17 人因软件工程](https://jyywiki.cn/GSE/2026/lect17.md) · [18 课程总结](https://jyywiki.cn/GSE/2026/lect18.md) | [实验 4 · 递归自改进](https://jyywiki.cn/GSE/2026/lab4.md) |

[按讲次查课件引用 →](appendix-links.md)　·　[查看书架与阅读进度](../books/README.md)

<a name="catalog"></a>

## 课程资料整理稿

[书籍](#raw-books)　·　[论文和演讲](#raw-papers)　·　[开源项目](#raw-projects)　·　[工具](#raw-tools)　·　[网站](#raw-sites)　·　[人物](#raw-people)　·　[概念](#raw-concepts)　·　[练习](#raw-practice)　·　[讲义补遗](#raw-more)　·　[案例](#raw-cases)

下文保留了课程字幕整理中的推荐、举例、批评与存疑项。课堂出现过的材料不自动计入书房的正式书目。查证某项说法时，可按讲次对照上方讲义、回放和课件。

<details>
<summary>原整理稿的来源、方法与标注</summary>

蒋炎岩（绿导师）2026年南京大学《生成式软件工程》课程中推荐/提到的书籍、论文、GitHub项目、工具、网站、人物与架构设计概念，按分类整理，★强推优先。

## 来源与方法

- B站合集「[连载] 2026南京大学《生成式软件工程》(蒋炎岩)」19讲（讲1-18 + GPT总结版《古法编程死了以后》）：https://space.bilibili.com/202224425/lists/8942017?type=season
- 课程主页/讲义/slides：https://jyywiki.cn/GSE/2026/ （lect1-18.md、lab1-4.md、slides1-18.html 全下载核对，内嵌超链接447条见 [appendix-links.md](appendix-links.md)）
- 方法：B站自带AI字幕（yt-dlp登录拉取19讲）Swarm分片抽实体 → 全文逐行复读补漏 → 搜索验证（书籍/论文/GitHub/工具分路并行）→ jyywiki讲义与slides超链接交叉核对。纠错已应用，存疑标注不删除。
- 强度：★强推 / 推荐 / 提及 / 反面。模型版本号为课程时点（2026）叙事，可能已迭代；未来版本号（GPT-6.x、Claude Opus 5.x等）保留存疑。
- 讲次标注：[讲N]=第N讲，[总结]=GPT总结版/讲18总结（归属已按全文复读拆分）。

</details>

<a name="raw-books"></a>

## 一、书籍（★优先）

- ★《人月神话》The Mythical Man-Month — Frederick P. Brooks Jr.（1975，周年版1995含No Silver Bullet）[讲1,2,4,13] 为开课重买重读：焦油坑、加人更慢、沟通平方增长、本质/偶然复杂性。
- ★《软件设计哲学》A Philosophy of Software Design — John Ousterhout（2018，2nd ed.2021）[讲1,2] 紧凑的软件工程智慧，深模块、降复杂度。
- ★《Structured Programming》(1972) — Dahl、Dijkstra、Hoare（作者顺序） [讲7] 现代架构思想大体已在此出现。
- ★《科学革命的结构》— Thomas Kuhn (1962) [讲18] 范式/常规科学/危机/范式转换，readspace全双工精读演示。
- ★Google《Site Reliability Engineering》SRE Book [讲14] SRE工种源头，keep the site up。免费在线版 sre.google/books
- 《Operating Systems: Design and Implementation》— Andrew Tanenbaum（MINIX）[讲15] 附源码，理念与Linux对照。
- 《The Art of Computer Programming》— Donald Knuth [讲8举例]
- SICP《计算机程序的构造和解释》[讲3,5提及]
- 《Java Language Specification》《Java Virtual Machine Specification》[讲7推荐，他读过]
- 《The Unix-Haters Handbook》[讲7提及]；《101 BASIC Computer Games》[讲14提及]；《诗经》《施氏食狮史》[讲2提及，起名/指令遵循测试]；《侏罗纪公园》[总结提及]
- 马克思《哥达纲领批判》+《共同纲领》、政治课教材 [讲17] 生产力/生产关系建模社会（讲义无GPT形式化说法）。
- 蒋炎岩博士论文《并发程序共享内存访问依赖研究》（南大，导师吕建，2017毕业，2018 CCF优秀博士论文）[GPT总结] GPT+Lean约2万行证明为课上叙事。
- 已核实：《自然》百年科学经典、[Pro Git](https://git-scm.com/book/en/v2)（讲3/4讲义直链，让agent看不用通读）、Manuel Blum研究生建议原文、欧拉E41原文 https://scholarlycommons.pacific.edu/euler-works/72 。Boys' Life是杂志非书非推荐；《软件工程：实践者的研究方法》Pressman仅界面出现非推荐。存疑：GNU创建史闲书、未具名设计书。

<a name="raw-papers"></a>

## 二、论文 / 演讲 / 文章（★优先）

- ★Dijkstra《Go To Statement Considered Harmful》(1968) [讲5,7,总结] 写人能读能维护的代码。
- ★Dijkstra《The Humble Programmer》1972图灵奖演讲 [讲5,11,12,总结] testing shows presence not absence of bugs；brain power是最稀缺资源。
- ★Winston Royce《Managing the Development of Large Software Systems》(1970) [讲5,6,总结] 实为批判瀑布、主张do it twice/pilot=MVP，被误读最严重。
- ★Guy L. Steele《Growing a Language》OOPSLA 1998 keynote [讲7] 单音节词起步，growability哲学。验证：https://courses.cs.umbc.edu/undergraduate/331/spring16/park/resources/papers/gls-grow-lang.pdf
- ★E.F. Codd《A Relational Model of Data for Large Shared Data Banks》(1970) [讲7]
- ★RFC 1958《Architectural Principles of the Internet》[讲7] 唯一永存原则是变化。
- ★Trygve Reenskaug MVC原始短文(1979) [讲7] 两页纸干净架构。
- ★Doug McIlroy 1964管道备忘录 [讲7] 像接水管连接程序。
- ★MapReduce论文 Dean & Ghemawat (2004) [讲9] 非常好读，看例子。
- ★Cordis论文《A Programming Paradigm for Spatiotemporal Composability》Shi/Zhang/Cui [讲9,10] DSH架构论文。arXiv:2608.25512（搜索验证）
- ★OpenAI《Harness engineering: leveraging Codex in an agent-first world》Ryan Lopopolo, 2026-02-11 [讲8] 空仓库、0行手写代码、定环境/约束/反馈/验证。https://openai.com/index/harness-engineering/
- ★SWE-bench论文 Jimenez et al. 2023 (arXiv:2310.06770) [讲10,11,13] issue→patch→测试评估vision。
- SWE-agent论文 Yang et al. 2024 (arXiv:2405.15793) [讲11] ReAct loop喂测试失败修patch。
- ★1968 NATO软件工程会议summary [讲5] 直接读原summary；1980–2010 systems经典文献集约1000篇 [讲7强推，让AI收集核对]；UML Spec约700-796页 [讲5强推subagent切块通读]。
- ★Architecture-Based Runtime Software Evolution, Oreizy/Medvidovic/Taylor, ICSE'98（Most Influential Paper 2008）[讲16] 运行时替换component。https://ics.uci.edu/~peymano/papers/ICSE98.pdf
- ★Delta Debugging — Zeller & Hildebrandt《Simplifying and Isolating Failure-Inducing Input》TSE 2002 [讲16] 二分reduce最小复现。
- ★《The Time Is Here for Just-in-Time Systems》11位作者Stoica末位，arXiv:2605.24096，Jitskit [讲16] implementation is just a cache。
- Hoare《An Axiomatic Basis for Computer Programming》[讲12]；McCarthy 1962证明程序论述[讲12]；Abadi & Lamport《The Existence of Refinement Mappings》[讲12强推]；Necula & Lee《Safe Kernel Extensions Without Run-Time Checking》OSDI'96最佳论文（PCC是概念，题为Proof-Carrying Code的是POPL'97）[讲12强推]。
- Anthropic Blog《LLMs Are Making Formal Software Verification Feasible...》[讲12]；《On the Naturalness of Software》[讲13]；SOSP 2009《Detecting Large-Scale System Problems by Mining Console Logs》DOI 10.1145/1629575.1629587 [讲13，讲义仅“相关工作可参见”，强度降为推荐]；Jim Gray 2006存储论断[讲13]。
- 《The Bitter Lesson》Rich Sutton [讲5,15提及] scaling未停止。
- 键盘声侧信道 Zhuang/Zhou/Tygar《Keyboard Acoustic Emanations Revisited》CCS 2005 [讲17，讲义只链伯克利新闻稿]。
- 已坐实：2014 Traceability综述 DOI https://dl.acm.org/doi/10.1145/2593882.2593891；Levent Alpöge https://alpo.ge/remark.pdf；Jacobian arXiv:2608.00222、Navier-Stokes github.com/tristanbuckmaster/navier-stokes、VP≠VNP hexagonmath.org/2611.00954v1（均为2026主张未定论）；Humanize论文《Humanize: Judgement Engineering for Agentic Coding》arXiv:2610.08900（非插件）；InferGen arXiv:2612.18018。存疑：OpenAI swarm攻破HF复盘、Noam Brown访谈、CSPR paper。

<a name="raw-projects"></a>

## 三、GitHub / 开源项目（★优先）

- ★DeepSeek Harness (dsh) [讲8,9,10,11,14] agent-native标杆，everything is a plugin微内核，建议克隆学习。https://github.com/deepseek-ai/deepseek-harness （MIT，developer preview，搜索验证）
- ★Cordis [讲9,10] DSH vendoring插件框架，原Koishi/QQ bot插件管理。https://github.com/cordiverse/cordis
- ★Pi coding agent [讲1,2,3,6,8] 轻量开源agent框架，无subagent但插件生态丰富，YOLO。https://github.com/earendil-works/pi ，https://pi.dev （原badlogic/pi-mono，Mario Zechner，搜索验证）
- ★grill-me / grill-with-docs skill — Matt Pocock [讲7强推；讲9,10学生场景批评无穷追问] 做小东西前把细节问遍。https://github.com/mattpocock/skills （搜索验证）
- ★Linux内核（含0.11/2.6原始版本）[讲2,4,5,10,11,13,15] 大型高质量库最适合AI；回到原始版本沿演化史rebase feature。https://github.com/torvalds/linux
- ★OpenStreetMap [讲2,9] 宝藏，细到篮球场划线。https://www.openstreetmap.org
- ★Learn Git Branching [讲3] 古法编程巅峰可视化。https://learngitbranching.js.org
- ★NEMU（南大计基模拟器，余子濠（NEMU/一生一芯））[讲6,11,12,16] 差分测试载体；QEMU作golden version [讲1,11,16]。
- ★syzkaller [讲11] Linux内核覆盖率引导fuzzing。https://github.com/google/syzkaller
- ★OSS-Fuzz [讲11,15] 开源供应链持续fuzz扫描。https://github.com/google/oss-fuzz
- ★CompCert [讲12] 形式化证明正确的C编译器；★seL4 [讲12] 形式化验证OS内核；TLA+ [讲12] Lamport建模证明分布式协议。
- ★Codex代码库 [讲2,8,14] 下载让Pi读Bash风险判定/spec；release范例：git tag触发Actions多平台构建+签名。
- GNU工具链 GCC/GDB/make/Emacs/bash/coreutils [讲15强推]；Debian [讲1,15强推] unstable→testing→stable；Ubuntu/Slackware[提及]。
- jQuery [讲15强推] 一个$ API跨时代优雅抽象；React [讲7推荐，他偏向React更纯净] /Vue[提及]；AngularJS/Bootstrap/Three.js/Blender[提及]。
- Excalidraw [讲9推荐] 5分钟vibe demo画布。https://github.com/excalidraw/excalidraw
- Bun [讲10,总结] Zig全迁Rust顶层架构大改案例；xv6[讲10]；nanoGPT/nano-vLLM[讲10提及]；vLLM/SGLang[总结警示]。
- SWE-bench / SWE-bench Pro / Terminal-Bench [讲10]；SWE-agent [讲11] https://github.com/SWE-agent/SWE-agent
- OpenClaw/Clawdbot [讲1批评memory，讲8,9推荐兼批评封闭]；Devin/AutoGPT[讲8举例]；LangChain/LangGraph[讲15提及，远未到Linux级]。
- Apache生态 HTTP/Tomcat/Commons/Maven/Ant/Log4j/Hadoop/Spark/Flink/Storm [讲15提及]；Spark/Flink[讲9推荐]。
- Mozilla Firefox/Chromium/Edge、AOSP Android、XZ Utils（后门警示）、eBPF、GNU Hurd [讲15提及]。
- Netflix Chaos Monkey [总结正面]；thefuck [讲11提及]；Homebrew/xterm.js[讲2提及漂亮界面]；OpenJDK[讲1,16]；Android Runtime/JIT[讲2,总结]。
- DSH插件：dsh-bot（Nothing1024/dsh-bot已确认）、dsh-better-sidebar、pdf-reader、第三方TUI、PDF Reader、Token统计、高达驾驶舱 [讲9推荐/举例，存疑具体仓库]；Superpowers[讲9批评]；anti-slop skill / dsh-prose-standard [讲10强推/推荐，存疑]；Humanize见论文区（arXiv:2610.08900）。
- 他自制（多未公开/存疑名）：课程仓库+AGENTS.md、make-slides skill、AI耿同学skill、邮件skill/流水线、B站视频转图文、统分流水线千问OCR、QR Excel、gitv（Git可视化）、Pico Playground（儿童Python playground，高度疑似同物）、3D打印、LabMate(?)设备抽象层、readspace（自制harness，去存疑）、终端式个人主页、150行toy agent、Ralph Loop极简实现（Ralph Loop为Geoffrey Huntley提出，源Ralph Wiggum，非蒋自创）、Kindle逆向报告、Wish Coding Lab / Vibe Fab（讲15/16，勿混）、Agent OS保密项目、论文阅读软件、交通举报Skill。

<a name="raw-tools"></a>

## 四、工具 / 软件 / 模型（★优先）

- ★Git（核心）+ git worktree多Agent + tmux [讲3,4,8,10,11]；★Jujutsu/jj [讲4] change一等公民无staging。https://github.com/jj-vcs/jj
- ★Bash/Shell/Unix管道、sed/awk [讲7,8,9] 足够好的模型只给Bash tool就够。
- ★CI/CD + GitHub Actions + pre-commit/pre-push分层门控 + lint规则集 [讲8,10,11,12,13]；CodeQL [讲13强推] 代码当数据建库、QL查询。
- ★Lean [讲12,14,总结] 证明语言，他2万行完成博士证明；Coq/Rocq[提及]；SMT求解器、eBPF验证器[讲12]。
- ★Rust/safe Rust、Java/managed runtime [讲11,13] memory safety消灭pointer UB；C/C++指针反面。
- ★Markdown作source of truth、AGENTS.md/README短清爽、architecture.md/logbook [全课]；批评AI超长README slop。
- 模型/Agent（时点叙事）：ChatGPT/GPT系列、Claude Code/Claude Opus、Codex [全课强推/互review]；DeepSeek V4 Flash/Flash [讲1,2,5,6,9,11强推便宜主力]、DeepSeek V4 Pro[批评不听指令]；Kimi K3[讲2前端强推]/Kimi套餐[讲5通读UML]；千问Qwen本地27B+Ollama[讲1]；豆包输入法[讲1,3强推]/豆包[批评]；GLM、Gemini[提及]。存疑型号：GPT-5.6/6/6.2/6.3、Claude Opus 4.5/4.6/5.5/5.6/Fable、Kimi K3.1、TypeSafe AI System One/Jev[讲5]、ChatGPT Dots[讲17]、Qoder[讲17反面]。
- 开发：VS Code[讲2,8,11,13]、Neovim/Vim/Emacs/nano、gh/glab、Overleaf克隆.tex、eza/fd、QEMU、Chrome DevTools、curl、Python、TypeScript、getopt/POSIX[讲6强推]、just/Makefile/Bazel、Nginx[讲14]、Excel/XLOOKUP/Flash Fill[讲6,10]、MCP[讲9推荐小protocol做bridge]、Docker/容器/VM/Sandbox、Eiffel design by contract[讲5]、QuickCheck property testing[讲5]、Dafny/Verus[讲5提及]。
- 包管理：npm/pip/apt/PyPI/wheel/pyproject.toml/virtualenv/package-lock [讲15强推，让agent verbose解释pip全过程]。
- 反面/批评：SVN、Cursor额度、LeetCode/OJ训练局限、南大教务系统、标签打印机/扫描仪原厂软件、百度/CSDN slop、微信公众号、12306夜间停服（讲14中性例证，非反面）。

<a name="raw-sites"></a>

## 五、网站 / 博客 / 信息源

- ★GitHub + GitHub Trending [讲8推荐让agent每日推追问积累品位]；arXiv、Hacker News[提及]。
- ★Malleable Software — Geoffrey Litt等，Ink & Switch essay (2025-06) [讲16] https://www.inkandswitch.com/malleable-software/ （搜索验证作者）
- ★Mike Krieger《Mastering Simplicity》[讲16] Burbn→Instagram砍游戏，出处Next Big Idea Club对谈。
- How to Make Almost Anything (MIT课程) [讲15强推] 3D打印/激光切割wish fab。
- Gilbert Strang线性代数公开课、Stanford公开课 [总结强推回忆]。
- Conventional Commits https://www.conventionalcommits.org / Semantic Versioning https://semver.org / Keep a Changelog https://keepachangelog.com [讲3,15强推开源共识规范]（搜索验证）
- CMU SEI CERT C Coding Standard [讲13]；mirrors.nju.edu.cn、git.nju.edu.cn(?)、table.nju.edu.cn[提及]；阿里高校AI公益计划[讲17：按学校落地校内分配，非公众开放申请；南大师生校内申领千问办公+Qoder]。
- 提及：B站、知乎、小红书、X/Twitter、YouTube、抖音、橘鸦AI早报(?)、SkillHub(?)、GPT Store[讲14，讲集成距离，非强推；退役说无官方佐证存疑]、Polymarket[提及]。

<a name="raw-people"></a>

## 六、人物（★=反复强推）

★Fred Brooks、★John Ousterhout、★Dijkstra、★Winston Royce、★Margaret Hamilton、★Linus Torvalds、★Richard Stallman、★Guy L. Steele、★E.F. Codd、★Tony Hoare、★Leslie Lamport、★Andreas Zeller、★蒋炎岩本人/绿导师；费曼（学习法）、图灵、Church、Richard Sutton、Manuel Blum(?)、Donald Knuth、Jeffrey Dean、Sanjay Ghemawat、Matt Pocock、Geoffrey Litt、Mike Krieger、Elon Musk（prototypes easy production hard）、Andrew Tanenbaum、Paul Graham、Rob McCool、Bill Gates、梁文锋、余子濠（NEMU）、包云岗(?)、崔添翼（DeepSeek Harness领衔、Cordis共同作者）、史一帆 shigma（Koishi/Cordis原作者一作）、张伟（北大副教授、Cordis二作）；张子雅存疑无独立来源、马克思、欧拉、莱布尼茨、黎曼、Valiant、伽罗瓦、Kuhn、冯·诺伊曼、McCarthy、Curry/Howard、Peano、Guido van Rossum、Gilbert Strang、张雪峰（部分肯定）。

<a name="raw-concepts"></a>

## 七、架构 / 设计概念（全课核心，★优先）

- ★Intent → Specification → Implementation 三空间与gap + Verification填平 [全课主线]；intent开放必然漂移，grounding对齐。
- ★品味 taste [全课] 模型最缺，靠收集每领域最好10-20项目提炼、故意用好代码污染上下文培养。
- ★第一性原理、★算力换智力（三personality subagent/枚举+verifier/多模型互review）、★Everything is code / source of truth、★MVP / do it twice / pilot、★状态机（Everything is a state machine）、★Event Sourcing / append-only日志=ground truth / replay、★Persistent data structure / atomic change快照（Git核心结论）。
- ★架构=解耦/受限与自由平衡、essential vs accidental complexity、层次化分解、mental aids（枚举/归纳/抽象）、nicely factored solutions。
- ★Growability / Extension as First-Class Citizen、microkernel / everything is a plugin / Cordis（服务解析/依赖激活/生命周期）、event bus、UI slots、scope机制。
- ★Unix Philosophy / Text Streams / Pipe / 工具组合性；关系模型/关系代数；Internet架构只做connectivity；MVC / View=render(Model, ViewState) pure function UI（讲义公式）；React data flow。
- ★Agent-native开发 / Harness / Agent loop / Ralph Loop（同prompt世界变）/ Workspace即状态 / 开发者不可信 / 门控gate+lint+文档字数硬门禁 / logbook+plan / AGENTS.md分层 / skills渐进式披露。
- ★Traceability、validation划边界、parser/parsing state、中间语言IR/AST/DSL+编译器基础设施、checklist/决策表、TDD、敏捷do it infinite times（瀑布批评）。
- ★测试本质=生成输入触发fault+oracle；differential testing+golden version；coverage-guided fuzzing；property-based testing；100%覆盖率许愿；未测代码永远是错的；fault→error→failure链。
- ★形式化：Hoare逻辑/循环不变式/model checking/refinement mapping/符号执行/proof assistant/Curry-Howard/autoformalization/proof-carrying code/design by contract/assertion即specification。
- ★平滑演化/小delta、航母vs独木舟、RFC→ADR、linear history、gatekeeping/checker七大类、预想AI slop逐个写验证器、蒸馏自己self-distillation+评测集、trajectory保存压缩蒸馏成简历。
- ★发布运维：standalone单文件HTML、源码与生成物分离、tag+签名校验、跨平台build矩阵、expand-contract迁移、rollback/灰度canary、SRE/on-call、chaos engineering、reproducible build。
- ★开源：Copyleft/GPL/MIT（free as in freedom）、maintainer信任链、Goodhart's Law、reward hacking（反面）、Anyone builds anything（讲17讲义原文）。
- ★未来：implementation is just a cache、JIT/interpreter是免费profiler、MVP→Profile→优化飞轮、malleable software、放弃抽象=放弃对齐、know-how+预判+下注、慢科研、做错决定多久知道/改多少、模块藏易变、交易与函数调用分离。
- 其他：上下文工程=提示词工程、verifier机器可验证、YOLO vs沙箱、Bash风险判定、乐观/悲观锁/幂等/事务/审计、CQRS/DDD（lect6正面详述：Fowler Event Sourcing、Eric Evans DDD Reference；讲16的DDD=Data Display Debugger图形调试器，同名异义）、微服务/RESTful/CRUD批评、Conway定律、human factors、后训练/test-time scaling、审计成本趋零攻防不对称、OPC一人公司、scaling law/RSI/斩杀线、AI slop（全课批评）。

<a name="raw-practice"></a>

## 八、其他好东西 / 建议项目

二手屏幕小几百[讲3]；非标小设备几百块用模型驱动[讲5]；给小朋友极简编程界面[讲3]；自己vibe code可视化工具学概念[讲3]；简历要有GitHub/主页/preprint链接[讲1]；自建email管理系统[讲1]；Lab1会成长的个人助手[讲4亲手做]；个人数据库/学习助手[讲4]；Kindle逆向reference复刻法[讲15,16]；语音许愿Wish Coding Lab / Vibe Fab（讲15/16，勿混）[讲15,16]；3D打印/激光切割wish fab[讲15]；课程学好：操作系统/数据库/编译器/计算机系统基础/离散数学[全课，概念可迁移]。

## 验证说明
已搜索验证：DeepSeek Harness仓库与Cordis、Pi仓库迁移、grill-me作者与仓库、OpenAI Harness engineering原文、Growing a Language作者年份、人月神话/软件设计哲学作者版次、SWE-bench/SWE-agent论文、Architecture-Based Runtime Software Evolution作者奖项、Malleable Software作者、Conventional Commits/SemVer/Keep a Changelog规范。存疑项已在各条标注，多为字幕同音还原（人名/自制项目名/未来模型版本号）与课上未具名叙事。

<a name="raw-more"></a>

## 九、jyywiki 讲义/slides 新增实体（字幕总表未收，值得补入）

- 论文经典：Parnas 1972《On the Criteria To Be Used in Decomposing Systems into Modules》、Bainbridge 1983《Ironies of Automation》、Floyd 1967断言论文、Rice 1953、Wicked Problems 1973、Engelbart《Augmenting Human Intellect》/Bootstrapping、Denning工作集、Lost in the Middle、Generative AI at Work (QJE 2025)、Pre-train/Prompt/Predict综述 arXiv:2107.13586、Spence信号理论1973、Coase《企业的性质》1937、Simon、Strathern 1997（Goodhart出处）、RDD NSDI'12、Active learning PNAS 2014、Chi self-explanation 1989。
- 工具/项目：jq、fzf、xdotool、KLEE、AFL（讲11具名fuzz工具）、Astropy、Kubernetes、PostgreSQL（物化视图/事务隔离）、FoundationDB、Let's Encrypt、TodoMVC、System R、Scheme R7RS、CWEB、GNU DDD、SIMULA/Scheme、《Common Lisp: The Language》、POSIX/Shell规范、HotSpot GC、PHP-FPM、Spark RDD/Flink watermark、mini-SWE-agent（≠SWE-agent）、Lefthook、香山/DiffTest/Spike、San Mehat、Mathlib、DOOM/id Software、Cargo/crates.io、openEuler、Teleoperator。
- 博客/案例：Fowler三文（CI/Event Sourcing/CQRS）、Ralph Loop原文（Geoffrey Huntley）、Conway 1968原文 melconway.com/research/committees.html、Stripe Minions/幂等、AWS幂等重试、Claude Docs Chaos Loop（claude.dev/blog，460万文档10场景遇7）、StrongDM DTU、Anthropic C编译器实验、Michael Feathers特征测试、DORA dora.dev、Ariane 501调查报告、nayuki QR-Code-generator、anthropics/rattle PR#27、MIT+NO CLAUDE github.com/the-shop/mitnc、Paul Graham《黑客与画家》paulgraham.com/hp.html、Alan Kay Smalltalk史、Shneiderman Direct Manipulation、*How People Learn*、Agile Manifesto原则原文。
- 讲17/18新增：张小珺/姚顺宇、Xia TSE17、tokenmaxxing/token分配机制、赛马概率模型、blame routing、Atlassian复盘、Huber同行评审实验、PEP 8100、Rattle（1000万行/assert编译期证明）、Blender鹈鹕benchmark、铝价史（拿破仑三世/1860胸针）。
- 完整447条链接分类表见 [appendix-links.md](appendix-links.md)；其中严格未收203条多为史料/新闻证据链。

<a name="raw-cases"></a>

## 十、案例与具体版本（漏检复抽补入，非强推）

ICQ/OICQ、CS:GO生成案例、WorkBuddy/CodeBuddy、GitHub Actions薅算力养Claude Code跑Ralph Loop、CNCC/PODC、GRPO、Llama、RISC-V、Android G1、AVL/红黑树、Windows XP/7、x86-64/ARM64、Apple Silicon、iOS/鸿蒙、Qt/MFC、pandas/NumPy、Perl、树莓派、Gemini/DeepMind、蒋炎岩「劝退信」、QoderBot、昇腾/Verilog、Claude Max $200档、SVG鹈鹕benchmark、小红书、B站上大学、藏经阁盗版光盘、Google Maps/AJAX、Node.js/io.js、Ariane 5/Therac-25（课上未具名、据描述推断，存疑）。

## 验证说明（合并版）

搜索验证对上：DeepSeek Harness/Cordis（arXiv:2608.25512）、Pi迁移earendil-works/pi、grill-me（Matt Pocock）、OpenAI Harness engineering、Steele Growing a Language、SWE-bench/SWE-agent、Runtime Software Evolution ICSE'98、Malleable Software、Conventional Commits/SemVer/Keep a Changelog、TypeSafe System One/Jev、Qoder、橘鸦AI早报（daily.juya.uk）、包云岗（香山/一生一芯）、Rob McCool（NCSA HTTPd非Apache创始人）。
主要纠错：Structured Programming作者顺序Dahl/Dijkstra/Hoare；蒋炎岩博士论文题名；Proof-Carrying Code题名归属；余子濠/崔添翼人名；史一帆/张伟补入Cordis作者；Humanize是论文非插件；Ralph Loop归属Huntley；GPT Store非强推、12306非反面；讲18与GPT总结归属拆分。
查不到/存疑保留：Boys' Life与Hamilton关联、1980-2010 systems约1000篇集、DSH部分插件具体仓库、未来模型版本号、课上未具名叙事（VP≠VNP等2026主张未定论）。

---

[返回课程导读](#books)　·　[查看课件链接](appendix-links.md)　·　[返回系统书房](../README.md)
