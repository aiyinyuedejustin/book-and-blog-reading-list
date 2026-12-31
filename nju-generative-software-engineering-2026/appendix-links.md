[系统书房](../README.md)　/　[南大《生成式软件工程》](README.md)　/　课件链接

# 课件引用索引 · 447 条

<a name="index"></a>

从[课程主页](https://jyywiki.cn/GSE/2026/)的 18 份课件中提取，按链接地址去重。选讲次，按页码找到课件中的文字，点击右侧域名打开原文。

| 第 1 至 6 讲 | 第 7 至 12 讲 | 第 13 至 18 讲 |
| --- | --- | --- |
| [01 欢迎来到未来](#lecture-01) | [07 需求和架构（2）](#lecture-07) | [13 软件分析工具](#lecture-13) |
| [02 提示词与上下文工程](#lecture-02) | [08 Agent Native 开发](#lecture-08) | [14 软件发布与运维](#lecture-14) |
| [03 版本管理（1）](#lecture-03) | [09 DeepSeek Harness](#lecture-09) | [15 开源软件与生态](#lecture-15) |
| [04 版本管理（2）](#lecture-04) | [10 软件的演化](#lecture-10) | [16 软件工程的未来](#lecture-16) |
| [05 软件工程的来龙去脉](#lecture-05) | [11 软件质量保障（1）](#lecture-11) | [17 人因软件工程](#lecture-17) |
| [06 需求和架构（1）](#lecture-06) | [12 软件质量保障（2）](#lecture-12) | [18 课程总结](#lecture-18) |

<details>
<summary>统计与核对方式</summary>

2026 年 12 月 31 日核对了 544 页课件中的 485 次链接引用，按网址去重得到 447 条。相对地址按课件所在网址解析。同一作品的不同链接分别保留，同一网址在表中只出现一次。页码用于定位引用，外站可用性可能变化。

原始网址共有 447 种写法，解码后为 446 个地址。[第 2 讲第 30 页](#lecture-02)和[第 11 讲第 2 页](#lecture-11)引用了同一篇《自动化的悖论》，DOI 里的括号有两种编码。索引保留两处课件位置，[选读](../articles/README.md#human)只收一次。

初次整理将资料归为论文 98 条、GitHub 25 条、书籍 20 条、博客 73 条、工具 88 条、其他 134 条和基础设施 9 条。原整理稿记录其中 432 条也出现在讲义或实验里。书籍类链接数和书架上的独立作品数分别统计。

</details>

<a name="lecture-01"></a>

## 01　欢迎来到未来

[讲义](https://jyywiki.cn/GSE/2026/lect1.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides1.html)　·　[回目录](#index)　·　16 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 3 | 简历 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/lect/cv.pdf>) |
| 5 | Feynman Lectures | [feynmanlectures.caltech.edu](<https://www.feynmanlectures.caltech.edu/recordings.html>) |
| 7 | 研究 | [doi.org](<https://doi.org/10.1073/pnas.1319030111>) |
| 9 | 我的主页 | [jiangyy.github.io](<https://jiangyy.github.io/>) |
| 13 | Diffusion LM | [chat.inceptionlabs.ai](<https://chat.inceptionlabs.ai/>) |
| 14 | Pi | [pi.dev](<https://pi.dev>) |
| 16 | 装机仙人 | [zhuanlan.zhihu.com](<https://zhuanlan.zhihu.com/p/619237809>) |
| 18 | 讲义 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/lect/OS2026-02.pdf>) |
| 19 | Augmenting Human Intellect | [dougengelbart.org](<https://www.dougengelbart.org/content/view/138/>) |
| 21 | WebRobot | [web.eecs.umich.edu](<https://web.eecs.umich.edu/~xwangsd/pubs/pldi22.pdf>) |
| 21 | ehall | [ehall.nju.edu.cn](<https://ehall.nju.edu.cn/>) |
| 22 | Unix pipe | [s3-us-west-2.amazonaws.com](<https://s3-us-west-2.amazonaws.com/belllabs-microsite-unixhistory/streams.html>) |
| 27 | qrgen.xlsx | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/lect/qrgen.xlsx>) |
| 36 | ICSE 2027 Call for Papers | [conf.researchr.org](<https://conf.researchr.org/track/icse-2027/icse-2027-research-track>) |
| 43 | human computers | [nasa.gov](<https://www.nasa.gov/history/langleys-computers-1935-1970/>) |
| 44 | moral crumple zone | [doi.org](<https://doi.org/10.17351/ESTS2019.260>) |

<a name="lecture-02"></a>

## 02　提示词与上下文工程

[讲义](https://jyywiki.cn/GSE/2026/lect2.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides2.html)　·　[回目录](#index)　·　26 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 3 | GPT-2, 2019 | [openai.com](<https://openai.com/index/better-language-models/>) |
| 3 | prompt programming | [arxiv.org](<https://arxiv.org/abs/2102.07350>) |
| 3 | prompt-based learning | [arxiv.org](<https://arxiv.org/abs/2107.13586>) |
| 7 | retrieval practice | [psychologicalscience.org](<https://www.psychologicalscience.org/journals/psychological-science/j.1467-9280.2006.01693.x/>) |
| 7 | self-explanation | [doi.org](<https://doi.org/10.1207/s15516709cog1302_1>) |
| 9 | Agent approvals & security | [learn.chatgpt.com](<https://learn.chatgpt.com/docs/agent-approvals-security>) |
| 9 | `CVE-2025-54558` | [nvd.nist.gov](<https://nvd.nist.gov/vuln/detail/CVE-2025-54558>) |
| 9 | Codex Rules | [learn.chatgpt.com](<https://learn.chatgpt.com/docs/agent-configuration/rules>) |
| 11 | Longitude Acts 原文转录 | [royalobservatorygreenwich.org](<https://www.royalobservatorygreenwich.org/articles.php?article=1311>) |
| 12 | 一句话生成极品飞车 | [019f6b8d-821e-7c15-98ab-16f3bd7f7409.arena.site](<https://019f6b8d-821e-7c15-98ab-16f3bd7f7409.arena.site/>) |
| 13 | 英国国家陆军博物馆：原始命令 | [collection.nam.ac.uk](<https://collection.nam.ac.uk/detail.php?acc=1962-11-4-3>) |
| 14 | AI 味 | [jm233333.github.io](<https://jm233333.github.io/>) |
| 14 | 我的个人主页 | [jiangyy.github.io](<http://jiangyy.github.io/>) |
| 15 | No Silver Bullet 原始技术报告 | [cs.unc.edu](<https://www.cs.unc.edu/techreports/86-020.pdf>) |
| 21 | Lost in the Middle | [aclanthology.org](<https://aclanthology.org/2024.tacl-1.9/>) |
| 22 | “不要想白熊” | [doi.org](<https://doi.org/10.1037/0022-3514.53.1.5>) |
| 25 | 锚定效应 | [pubmed.ncbi.nlm.nih.gov](<https://pubmed.ncbi.nlm.nih.gov/17835457/>) |
| 27 | Nature, 2017 | [doi.org](<https://doi.org/10.1038/nature24270>) |
| 29 | CodeRAG-Bench | [aclanthology.org](<https://aclanthology.org/2025.findings-naacl.176/>) |
| 29 | RepoCoder | [aclanthology.org](<https://aclanthology.org/2023.emnlp-main.151/>) |
| 30 | Ironies of Automation | [doi.org](<https://doi.org/10.1016/0005-1098(83)90046-8>) |
| 31 | KLEE | [usenix.org](<https://www.usenix.org/conference/osdi-08/presentation/klee-unassisted-and-automatic-generation-high-coverage-tests-complex>) |
| 32 | Toyota Production System | [global.toyota](<https://global.toyota/en/company/vision-and-philosophy/production-system/>) |
| 34 | 满意化 | [nobelprize.org](<https://www.nobelprize.org/prizes/economic-sciences/1978/simon/lecture/>) |
| 36 | Big World Hypothesis | [incompleteideas.net](<http://incompleteideas.net/papers/The_Big_World_Hypothesis.pdf>) |
| 37 | Stanford AI Index 2025 | [hai.stanford.edu](<https://hai.stanford.edu/ai-index/2025-ai-index-report/research-and-development>) |

<a name="lecture-03"></a>

## 03　版本管理（1）

[讲义](https://jyywiki.cn/GSE/2026/lect3.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides3.html)　·　[回目录](#index)　·　29 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 2 | The Structure of Ill Structured Problems | [sciencedirect.com](<https://www.sciencedirect.com/science/article/pii/0004370273900118>) |
| 4 | How People Learn (2000) | [nationalacademies.org](<https://www.nationalacademies.org/read/9853/chapter/5>) |
| 7 | GNU Make | [gnu.org](<https://www.gnu.org/software/make/manual/html_node/Preparing.html>) |
| 7 | Pro Git | [git-scm.com](<https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control>) |
| 9 | Chi et al. (1989) | [onlinelibrary.wiley.com](<https://onlinelibrary.wiley.com/doi/abs/10.1207/s15516709cog1302_1>) |
| 10 | 打开冲突文件，看看 Git 留下了什么 | [git-scm.com](<https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>) |
| 12 | Git 简史 · Pro Git | [git-scm.com](<https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git>) |
| 13 | 快照与提交 · Pro Git | [git-scm.com](<https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F>) |
| 15 | Git 官方说明 | [git-scm.com](<https://git-scm.com/docs/git-add>) |
| 18 | .gitignore | [git-scm.com](<https://git-scm.com/docs/gitignore>) |
| 18 | GitHub 指南 | [docs.github.com](<https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository>) |
| 20 | RFC 8174 | [rfc-editor.org](<https://www.rfc-editor.org/rfc/rfc8174.html>) |
| 22 | Hundhausen 等，2002 | [faculty.cc.gatech.edu](<https://faculty.cc.gatech.edu/~stasko/papers/jvlc02.pdf>) |
| 22 | `https://code.cs61a.org/` | [code.cs61a.org](<https://code.cs61a.org/>) |
| 22 | `https://learngitbranching.js.org/` | [learngitbranching.js.org](<https://learngitbranching.js.org/>) |
| 24 | Conventional Commits | [conventionalcommits.org](<https://www.conventionalcommits.org/en/v1.0.0-beta/>) |
| 25 | best practice | [sethrobertson.github.io](<https://sethrobertson.github.io/GitBestPractices/>) |
| 27 | 任务定义 | [arxiv.org](<https://arxiv.org/abs/2310.06770>) |
| 27 | 评测规则 | [swebench.com](<https://www.swebench.com/SWE-bench/api/harness/>) |
| 28 | Issue #12906 | [github.com](<https://github.com/astropy/astropy/issues/12906>) |
| 28 | PR #12907 | [github.com](<https://github.com/astropy/astropy/pull/12907>) |
| 28 | SWE-bench 任务 | [huggingface.co](<https://huggingface.co/datasets/SWE-bench/SWE-bench>) |
| 28 | 代码改动 | [github.com](<https://github.com/astropy/astropy/pull/12907/files>) |
| 29 | gh | [cli.github.com](<https://cli.github.com/manual/>) |
| 29 | glab | [docs.gitlab.com](<https://docs.gitlab.com/cli/>) |
| 33 | PostgreSQL 并发控制 | [postgresql.org](<https://www.postgresql.org/docs/current/transaction-iso.html>) |
| 34 | First-Class Conflicts | [docs.jj-vcs.dev](<https://docs.jj-vcs.dev/latest/conflicts/>) |
| 34 | Jujutsu Tutorial | [docs.jj-vcs.dev](<https://docs.jj-vcs.dev/latest/tutorial/>) |
| 34 | Operation Log | [docs.jj-vcs.dev](<https://docs.jj-vcs.dev/latest/operation-log/>) |

<a name="lecture-04"></a>

## 04　版本管理（2）

[讲义](https://jyywiki.cn/GSE/2026/lect4.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides4.html)　·　[回目录](#index)　·　15 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | Lab1 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/lab1.md>) |
| 3 | traceability | [dl.acm.org](<https://dl.acm.org/doi/10.1145/2593882.2593891>) |
| 5 | rebase | [git-scm.com](<https://git-scm.com/book/en/v2/Git-Branching-Rebasing>) |
| 8 | Jujutsu—a version control system | [jj-vcs.dev](<https://www.jj-vcs.dev/latest/>) |
| 8 | 设计说明 | [github.com](<https://github.com/jj-vcs/jj/blob/main/docs/tutorial.md>) |
| 9 | 冲突管理 | [jj-vcs.dev](<https://www.jj-vcs.dev/latest/conflicts/>) |
| 9 | 工作副本 | [github.com](<https://github.com/jj-vcs/jj/blob/main/docs/working-copy.md>) |
| 10 | Einstellung effect，2008 年眼动实验 | [pubmed.ncbi.nlm.nih.gov](<https://pubmed.ncbi.nlm.nih.gov/18565505/>) |
| 13 | git worktree | [git-scm.com](<https://git-scm.com/docs/git-worktree>) |
| 14 | NASA 航空安全报告系统 | [asrs.arc.nasa.gov](<https://asrs.arc.nasa.gov/publications/callback/cb_555.html>) |
| 16 | advisory locks | [postgresql.org](<https://www.postgresql.org/docs/17/explicit-locking.html#ADVISORY-LOCKS>) |
| 18 | Brooks《人月神话》 | [cs.virginia.edu](<https://www.cs.virginia.edu/~evans/greatworks/mythical.pdf>) |
| 21 | git notes | [git-scm.com](<https://git-scm.com/docs/git-notes/2.42.0.html>) |
| 23 | 决策记录 | [cognitect.com](<https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>) |
| 24 | Eric Ries：MVP | [leanstartup.co](<https://leanstartup.co/resources/articles/what-is-an-mvp/>) |

<a name="lecture-05"></a>

## 05　软件工程的来龙去脉

[讲义](https://jyywiki.cn/GSE/2026/lect5.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides5.html)　·　[回目录](#index)　·　32 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | AI 进化的速度 | [bilibili.com](<https://www.bilibili.com/video/BV1B6YR6gEyd/>) |
| 1 | Jev | [bilibili.com](<https://www.bilibili.com/video/BV1x1ex6TEFu/>) |
| 1 | Sillcon Valley | [bilibili.com](<https://www.bilibili.com/bangumi/play/ep817870/?share_source=copy_web&t=1374>) |
| 1 | 技术介绍 | [typesafe.ai](<https://typesafe.ai/blog/introducing-system-one-models-and-jev>) |
| 3 | DoReMi | [arxiv.org](<https://arxiv.org/abs/2305.10429>) |
| 3 | The Bitter Lesson | [cs.utexas.edu](<https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf>) |
| 9 | 本人回忆 | [cs.utexas.edu](<https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html>) |
| 10 | Computerized School House，第 24 页 | [books.google.com](<https://books.google.com/books?id=gmA305LImsYC&pg=PA24>) |
| 10 | 封面与原刊 | [books.google.com](<https://books.google.com/books?id=gmA305LImsYC&printsec=frontcover>) |
| 12 | 暴论 | [homepages.cwi.nl](<https://homepages.cwi.nl/~storm/teaching/reader/Dijkstra68.pdf>) |
| 13 | 会议报告，Background | [scrummanager.com](<https://www.scrummanager.com/files/nato1968e.pdf>) |
| 14 | Margaret Hamilton | [technologyreview.com](<https://www.technologyreview.com/2019/08/16/579/>) |
| 14 | NASA／MIT 介绍 | [science.nasa.gov](<https://science.nasa.gov/people/margaret-hamilton/>) |
| 14 | 亲历者解释 | [history.nasa.gov](<https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html>) |
| 17 | Managing the development of large software systems | [dl.acm.org](<https://dl.acm.org/doi/10.5555/41765.41801>) |
| 18 | 101 计划 | [proj101.cn](<https://www.proj101.cn/>) |
| 20 | MVP | [startuplessonslearned.com](<https://www.startuplessonslearned.com/2010/09/good-enough-never-is-or-is-it.html>) |
| 20 | 敏捷原则 | [agilemanifesto.org](<https://agilemanifesto.org/principles>) |
| 25 | ISTQB §4.2.3 | [istqb.org](<https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf>) |
| 25 | NASA | [nasa.gov](<https://www.nasa.gov/reference/6-2-requirements-management/>) |
| 25 | QuickCheck | [cs.tufts.edu](<https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf>) |
| 26 | Applying “design by contract” | [ieeexplore.ieee.org](<https://ieeexplore.ieee.org/document/161279>) |
| 26 | Eiffel 官方介绍 | [eiffel.com](<https://www.eiffel.com/values/design-by-contract/introduction/>) |
| 27 | Dafny | [dafny.org](<https://dafny.org/>) |
| 27 | Verus | [github.com](<https://github.com/verus-lang/verus>) |
| 28 | OMG 历史说明 | [omg.org](<https://www.omg.org/uml/why-uml-is-important.htm>) |
| 32 | UML 2.5.1，§2 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=45>) |
| 33 | 规范 §6.3.3 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=57>) |
| 34 | 交互语义，§17.2.3.1 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=609>) |
| 35 | UML 2.5.1，§11.5.4 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=244>) |
| 36 | seq 是弱序 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=625>) |
| 37 | §15.7.22 的 ObjectFlow 约束 | [omg.org](<https://www.omg.org/spec/UML/2.5.1/PDF#page=471>) |

<a name="lecture-06"></a>

## 06　需求和架构（1）

[讲义](https://jyywiki.cn/GSE/2026/lect6.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides6.html)　·　[回目录](#index)　·　17 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 3 | Wicked Problems（Rittel & Webber, 1973） | [doi.org](<https://doi.org/10.1007/BF01405730>) |
| 11 | Brooks, 1987 | [cgi.csc.liv.ac.uk](<https://cgi.csc.liv.ac.uk/~coopes/comp319/2016/papers/NoSilverBullet-Brooks1987.htm>) |
| 14 | Parnas, 1972 | [ckrybus.com](<https://ckrybus.com/static/papers/decomposing_systems_into_modules_1972.pdf>) |
| 17 | Zhang & Norman, 1994 | [pages.ucsd.edu](<https://pages.ucsd.edu/~scoulson/203/zhang.pdf>) |
| 28 | Nayuki QR Code Generator | [github.com](<https://github.com/nayuki/QR-Code-generator>) |
| 29 | Excel 性能指南 | [learn.microsoft.com](<https://learn.microsoft.com/en-us/office/vba/excel/concepts/excel-performance/excel-improving-calculation-performance>) |
| 29 | LET | [support.microsoft.com](<https://support.microsoft.com/en-us/excel/functions/let-function>) |
| 36 | 南大没系啦 | [mp.weixin.qq.com](<https://mp.weixin.qq.com/s/ibm6hFMc_JaMOWlqg7RF7A>) |
| 39 | event sourcing | [martinfowler.com](<https://martinfowler.com/eaaDev/EventSourcing.html>) |
| 40 | Event Sourcing | [learn.microsoft.com](<https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing>) |
| 42 | CQRS | [martinfowler.com](<https://martinfowler.com/bliki/CQRS.html>) |
| 42 | 实现方式 | [learn.microsoft.com](<https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs>) |
| 43 | 领域模型与语言 | [martinfowler.com](<https://martinfowler.com/bliki/BoundedContext.html>) |
| 44 | 双时态历史 | [martinfowler.com](<https://martinfowler.com/articles/bitemporal-history.html>) |
| 44 | 结果对输入的依赖 | [arxiv.org](<https://arxiv.org/abs/0708.2173>) |
| 45 | Parnas, 1972 | [cs.lafayette.edu](<https://www.cs.lafayette.edu/~gexia/cs301/resources/parnas.html>) |
| 46 | Strangler Fig | [martinfowler.com](<https://martinfowler.com/bliki/StranglerFigApplication.html>) |

<a name="lecture-07"></a>

## 07　需求和架构（2）

[讲义](https://jyywiki.cn/GSE/2026/lect7.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides7.html)　·　[回目录](#index)　·　48 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 6 | 1972 | [research.tue.nl](<https://research.tue.nl/en/publications/structured-programming/>) |
| 7 | 原文：On What We Have Achieved | [cs.utexas.edu](<https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html>) |
| 8 | Part III, §4, pp. 184–185 | [informatik.uni-bremen.de](<https://www.informatik.uni-bremen.de/agbkb/lehre/programmiersprachen/artikel/dahl-hoare-hierarchical.pdf>) |
| 9 | Go 不采用类型继承层次 | [go.dev](<https://go.dev/doc/faq#inheritance>) |
| 9 | Python 协程 | [peps.python.org](<https://peps.python.org/pep-0342/>) |
| 10 | Common Lisp: The Language | [cs.cmu.edu](<https://www.cs.cmu.edu/Groups/AI/html/cltl/cltl2.html>) |
| 10 | Growing a langauge | [langev.com](<https://langev.com/pdf/steele99growing.pdf>) |
| 10 | Scheme | [standards.scheme.org](<https://standards.scheme.org/r7rs-html5/index.html>) |
| 10 | The Java Language Specification | [docs.oracle.com](<https://docs.oracle.com/javase/specs/jls/se8/html/index.html>) |
| 14 | 原始备忘录 | [cm-bell-labs.github.io](<https://cm-bell-labs.github.io/who/dmr/mdmpipe.html>) |
| 15 | GNU 工具实践 | [gnu.org](<https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html>) |
| 15 | POSIX 环境变量 | [pubs.opengroup.org](<https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html>) |
| 15 | Shell | [pubs.opengroup.org](<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html>) |
| 15 | 语法约定 | [pubs.opengroup.org](<https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html>) |
| 15 | 退出状态 | [pubs.opengroup.org](<https://pubs.opengroup.org/onlinepubs/9799919799/xrat/V4_xcu_chap01.html>) |
| 16 | fzf | [github.com](<https://github.com/junegunn/fzf>) |
| 16 | jq | [jqlang.org](<https://jqlang.org/manual/>) |
| 16 | xdotool | [github.com](<https://github.com/jordansissel/xdotool>) |
| 17 | Codd 的数据独立性 | [research.ibm.com](<https://research.ibm.com/publications/a-relational-model-of-data-for-large-shared-data-banks>) |
| 17 | E. F. Codd, 1970 | [dl.acm.org](<https://dl.acm.org/doi/10.1145/362384.362685>) |
| 17 | System R (1976) | [research.ibm.com](<https://research.ibm.com/publications/system-r-relational-approach-to-database-management>) |
| 19 | TCP/IP 分层 | [rfc-editor.org](<https://www.rfc-editor.org/rfc/rfc1122.html>) |
| 20 | RFC 1958 §1 | [rfc-editor.org](<https://www.rfc-editor.org/rfc/rfc1958.html#section-1>) |
| 20 | RFC 1958: Architectural Principles of the Internet | [rfc-editor.org](<https://www.rfc-editor.org/rfc/rfc1958.html>) |
| 21 | Alan Kay | [ics.uci.edu](<https://ics.uci.edu/~jajones/INF102-S18/readings/11_KaySmalltalkHistory.pdf>) |
| 21 | Android | [android-developers.googleblog.com](<https://android-developers.googleblog.com/2008/09/announcing-android-10-sdk-release-1.html>) |
| 21 | CERN | [home.cern](<https://home.cern/science/computing/the-birth-of-the-web/short-history-web/>) |
| 21 | IBM | [ibm.com](<https://www.ibm.com/history/system-360>) |
| 21 | Kubernetes | [kubernetes.io](<https://kubernetes.io/blog/2024/06/06/10-years-of-kubernetes/>) |
| 21 | UNIX 原作者 | [nokia.com](<https://www.nokia.com/bell-labs/about/dennis-m-ritchie/hist.html>) |
| 23 | ASP (1996) | [news.microsoft.com](<https://news.microsoft.com/source/1996/12/10/microsoft-ships-internet-information-server-3-0/>) |
| 23 | JSP 1.0 (1999) | [docs.oracle.com](<https://docs.oracle.com/cd/E13222_01/wls/docs45/classdocs/API_jsp.html>) |
| 23 | JSP 由容器翻译成 Servlet | [docs.oracle.com](<https://docs.oracle.com/cd/B32110_01/web.1013/b28961/genlovw.htm>) |
| 23 | PHP/FI 的前身 (1995) | [php.net](<https://www.php.net/manual/en/history.php.php>) |
| 24 | JSP 2.0 (2003) | [jcp.org](<https://jcp.org/en/jsr/detail?id=152>) |
| 24 | JSTL 1.0 (2002) | [jcp.org](<https://jcp.org/en/jsr/detail?id=52>) |
| 26 | 请求处理 | [docs.spring.io](<https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html>) |
| 27 | Presentation Model (Fowler, 2004) | [martinfowler.com](<https://martinfowler.com/eaaDev/PresentationModel.html>) |
| 28 | `<input v-model="query">` | [vuejs.org](<https://vuejs.org/guide/essentials/forms.html>) |
| 28 | computed | [vuejs.org](<https://vuejs.org/guide/essentials/computed.html>) |
| 29 | setQuery | [react.dev](<https://react.dev/learn/state-as-a-snapshot>) |
| 29 | 受控输入框 | [react.dev](<https://react.dev/reference/react-dom/components/input>) |
| 29 | 派生列表不必另存为 State | [react.dev](<https://react.dev/learn/thinking-in-react>) |
| 30 | Vue 的组件 Props | [vuejs.org](<https://vuejs.org/guide/components/props.html#one-way-data-flow>) |
| 33 | 试算平衡的局限 | [openstax.org](<https://openstax.org/books/principles-financial-accounting/pages/3-6-prepare-a-trial-balance>) |
| 38 | 物化视图 | [postgresql.org](<https://www.postgresql.org/docs/current/rules-materializedviews.html>) |
| 39 | Event Sourcing | [martinfowler.com](<https://martinfowler.com/eaaDev/EventSourcing.html#ExternalQueries>) |
| 39 | 隔离外部副作用 | [martinfowler.com](<https://martinfowler.com/eaaDev/EventSourcing.html#ExternalUpdates>) |

<a name="lecture-08"></a>

## 08　Agent Native 开发

[讲义](https://jyywiki.cn/GSE/2026/lect8.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides8.html)　·　[回目录](#index)　·　25 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 2 | NASA | [grc.nasa.gov](<https://www.grc.nasa.gov/WWW/k-12/airplane/wrights/test1901.html>) |
| 4 | 命名的由来 | [linearb.io](<https://linearb.io/dev-interrupted/podcast/inventing-the-ralph-wiggum-loop>) |
| 5 | Huntley 的原文 | [ghuntley.com](<https://ghuntley.com/ralph/>) |
| 8 | CI 的发展 | [martinfowler.com](<https://martinfowler.com/articles/continuousIntegration.html>) |
| 8 | Fowler / Foemmel 总结 CI | [martinfowler.com](<https://www.martinfowler.com/articles/originalContinuousIntegration.html>) |
| 8 | Thoughtworks 开源 CruiseControl | [thoughtworks.com](<https://www.thoughtworks.com/about-us/history>) |
| 8 | 两种 CD 的区别 | [continuousdelivery.com](<https://continuousdelivery.com/2010/08/continuous-delivery-vs-continuous-deployment/>) |
| 8 | 原作者介绍 | [continuousdelivery.com](<https://continuousdelivery.com/2010/02/continuous-delivery/>) |
| 9 | Git Hooks | [git-scm.com](<https://git-scm.com/docs/githooks#_pre_commit>) |
| 9 | GitHub Actions 事件 | [docs.github.com](<https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request>) |
| 9 | GitHub 分支保护 | [docs.github.com](<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>) |
| 9 | 养 Claude Code | [github.com](<https://github.com/marketplace/actions/claude-code-github-integration>) |
| 10 | merge queue | [docs.github.com](<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-merge-queue>) |
| 10 | 部署并发控制 | [docs.github.com](<https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments>) |
| 11 | GitHub Pages 工作流 | [docs.github.com](<https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages>) |
| 14 | Harness engineering: leveraging Codex in an agent-first worl | [openai.com](<https://openai.com/index/harness-engineering/>) |
| 16 | Minions Blueprint | [stripe.dev](<https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2>) |
| 17 | C 编译器实验 | [anthropic.com](<https://www.anthropic.com/engineering/building-c-compiler>) |
| 18 | Digital Twin Universe | [factory.strongdm.ai](<https://factory.strongdm.ai/techniques/dtu>) |
| 18 | StrongDM 的自述 | [factory.strongdm.ai](<https://factory.strongdm.ai/>) |
| 21 | Dathan Pattishall，2006 | [mysqldba.blogspot.com](<https://mysqldba.blogspot.com/2006/11/unorthodox-approach-to-database-design.html>) |
| 21 | 创始人访谈及背景 | [wired.com](<https://www.wired.com/2007/04/what-i-learned-from-friendster-jonathan-abrams-new-startup/>) |
| 22 | SEC 记录 | [sec.gov](<https://www.sec.gov/litigation/admin/34-50771-o-2.htm>) |
| 22 | 公司年报 | [sec.gov](<https://www.sec.gov/Archives/edgar/data/1092657/000101287001001485/0001012870-01-001485.txt>) |
| 22 | 官方告别信 | [quibi-hq.medium.com](<https://quibi-hq.medium.com/an-open-letter-from-quibi-8af6b415377f>) |

<a name="lecture-09"></a>

## 09　DeepSeek Harness

[讲义](https://jyywiki.cn/GSE/2026/lect9.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides9.html)　·　[回目录](#index)　·　21 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | Mars Climate Orbiter (1999) | [llis.nasa.gov](<https://llis.nasa.gov/lesson/641>) |
| 2 | Brooks (1986) | [worrydream.com](<https://worrydream.com/refs/Brooks_1986_-_No_Silver_Bullet.pdf>) |
| 5 | AWS 的重试设计经验 | [aws.amazon.com](<https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/>) |
| 9 | dsh-bot | [github.com](<https://github.com/Nothing1024/dsh-bot>) |
| 12 | David, 1990 | [gwern.net](<https://gwern.net/doc/economics/automation/1990-david.pdf>) |
| 13 | QJE, 2025 | [academic.oup.com](<https://academic.oup.com/qje/article/140/2/889/7990658>) |
| 14 | 内核文档 | [docs.kernel.org](<https://docs.kernel.org/admin-guide/cgroup-v2.html>) |
| 14 | 工作集与抖动 | [denninginstitute.com](<https://denninginstitute.com/pjd/PUBS/Workingsets.html>) |
| 15 | HotSpot GC 调优 | [docs.oracle.com](<https://docs.oracle.com/en/java/javase/25/gctuning/ergonomics.html>) |
| 16 | Apache 文档 | [httpd.apache.org](<https://httpd.apache.org/docs/2.4/mod/mod_proxy_wstunnel.html>) |
| 16 | PHP-FPM 文档 | [php.net](<https://www.php.net/manual/en/install.fpm.configuration.php>) |
| 18 | MapReduce | [usenix.org](<https://usenix.org/legacy/events/osdi04/tech/full_papers/dean/dean_html/index.html>) |
| 19 | RDD 缓存 | [spark.apache.org](<https://spark.apache.org/docs/latest/rdd-programming-guide.html#rdd-persistence>) |
| 19 | RDD 论文 | [usenix.org](<https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia>) |
| 19 | 时间与水位线 | [nightlies.apache.org](<https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/>) |
| 19 | 有状态流处理 | [nightlies.apache.org](<https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/>) |
| 21 | 历史账簿 | [exhibits.lib.ku.edu](<https://exhibits.lib.ku.edu/exhibits/show/keeping-the-books--the-rubinst/under-the-tuscan-sum---the-ita>) |
| 27 | Feature Interaction | [sciencedirect.com](<https://www.sciencedirect.com/science/article/abs/pii/S1389128613001527>) |
| 28 | 用户创新工具包 | [web.mit.edu](<https://web.mit.edu/people/evhippel/papers/Toolkits%20JPIM%20final.pdf>) |
| 29 | VBA | [learn.microsoft.com](<https://learn.microsoft.com/en-us/office/vba/library-reference/concepts/getting-started-with-vba-in-office/>) |
| 30 | 直接操纵 | [cs.umd.edu](<https://www.cs.umd.edu/~ben/papers/Shneiderman1983Direct.pdf>) |

<a name="lecture-10"></a>

## 10　软件的演化

[讲义](https://jyywiki.cn/GSE/2026/lect10.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides10.html)　·　[回目录](#index)　·　23 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 2 | 分类学 | [ptree.org](<https://ptree.org/#GBIF/>) |
| 4 | Lorenz (1963) | [journals.ametsoc.org](<https://journals.ametsoc.org/view/journals/atsc/20/2/1520-0469_1963_020_0130_dnf_2_0_co_2.xml>) |
| 5 | Spence 的教育信号理论 | [competitionandappropriation.econ.ucla.edu](<https://competitionandappropriation.econ.ucla.edu/wp-content/uploads/sites/95/2017/08/Spence1973.pdf>) |
| 7 | 人力资本投资 | [journals.uchicago.edu](<https://www.journals.uchicago.edu/doi/abs/10.1086/258724>) |
| 8 | USS Langley | [history.navy.mil](<https://www.history.navy.mil/browse-by-topic/ships/aircraft-carriers/uss-langley.html>) |
| 9 | 真正航母的故事 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/p10/ships.html>) |
| 10 | 欢迎加入 | [mp.weixin.qq.com](<https://mp.weixin.qq.com/s/Mlvdtd2LuMTEYxP5P7NPCg>) |
| 12 | CFS (Linux 2.6.23) | [docs.kernel.org](<https://docs.kernel.org/scheduler/sched-design-CFS.html>) |
| 12 | EEVDF (Linux 6.6 起逐步引入) | [docs.kernel.org](<https://docs.kernel.org/scheduler/sched-eevdf.html>) |
| 12 | Python 3.0 (2008) | [docs.python.org](<https://docs.python.org/3/whatsnew/3.0.html>) |
| 12 | 官方回顾 | [python.org](<https://www.python.org/doc/sunset-python-2/>) |
| 13 | CRD + 自定义 controller | [kubernetes.io](<https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/>) |
| 13 | controller | [kubernetes.io](<https://kubernetes.io/docs/concepts/architecture/controller/>) |
| 13 | 历史回顾 | [kubernetes.io](<https://kubernetes.io/blog/2022/05/03/dockershim-historical-context/>) |
| 13 | 迁移说明 | [kubernetes.io](<https://kubernetes.io/blog/2022/02/17/dockershim-faq/>) |
| 16 | Thurstone (1927) | [brocku.ca](<https://brocku.ca/MeadProject/Thurstone/Thurstone_1927f.html>) |
| 16 | 官方记录 | [swebench.com](<https://www.swebench.com/>) |
| 17 | 看一些 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/p10/dsh-commits.html>) |
| 19 | dsh-checks.html | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/p10/dsh-checks.html>) |
| 21 | Solar-Lezama 的 CEGIS 反例 | [people.csail.mit.edu](<https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm>) |
| 21 | unslop | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/p10/unslop.md>) |
| 22 | Luchins（1942） | [doi.org](<https://doi.org/10.1037/h0093502>) |
| 22 | 题目与解法 | [condor.depaul.edu](<https://condor.depaul.edu/dallbrit/extra/360/water-jar-solution.htm>) |

<a name="lecture-11"></a>

## 11　软件质量保障（1）

[讲义](https://jyywiki.cn/GSE/2026/lect11.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides11.html)　·　[回目录](#index)　·　16 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 2 | 自动化的反讽 (Bainbridge, 1983) | [doi.org](<https://doi.org/10.1016/0005-1098%2883%2990046-8>) |
| 4 | `thef**k` | [github.com](<https://github.com/nvbn/thefuck>) |
| 5 | 经典定义 | [drum.lib.umd.edu](<https://drum.lib.umd.edu/items/6b297ffc-373b-404f-be3a-70cc849e21fd>) |
| 6 | 事故调查报告 | [mssl.ucl.ac.uk](<https://www.mssl.ucl.ac.uk/www_plasma/missions/cluster/about_cluster/cluster1/ariane5rep.php>) |
| 8 | npm 文档 | [docs.npmjs.com](<https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json/>) |
| 9 | CHESS（2008） | [microsoft.com](<https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/chess-osdi2008-chess.pdf>) |
| 9 | 伤人性命的并发 bug | [bilibili.com](<https://www.bilibili.com/video/BV1E1NL6xErQ/>) |
| 11 | SWE Agent | [arxiv.org](<https://arxiv.org/pdf/2405.15793>) |
| 12 | NASA 调查报告 | [discovery.larc.nasa.gov](<https://discovery.larc.nasa.gov/discovery/PDF_FILES/mars_climate_orbiter_phaseII.pdf>) |
| 15 | 课件图片 · Reddit 讨论 | [reddit.com](<https://www.reddit.com/r/InformatikumUHH/comments/e2g9bi/witz/>) |
| 19 | 课件图片 · 视频示例 | [bilibili.com](<https://www.bilibili.com/video/BV1SfWHzREvo/?share_source=copy_web&vd_source=a5590aab20e36857a3ef7cab9a147461&t=17>) |
| 20 | FoundationDB | [apple.github.io](<https://apple.github.io/foundationdb/testing.html>) |
| 20 | Stripe 的设计 | [stripe.com](<https://stripe.com/blog/idempotency>) |
| 22 | DiffTest 的做法 | [docs.xiangshan.cc](<https://docs.xiangshan.cc/zh-cn/latest/tools/difftest/>) |
| 24 | AFL 的实现思路 | [github.com](<https://github.com/google/AFL/blob/master/README.md?plain=1>) |
| 24 | 遗传算法 | [github.com](<https://github.com/google/AFL>) |

<a name="lecture-12"></a>

## 12　软件质量保障（2）

[讲义](https://jyywiki.cn/GSE/2026/lect12.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides12.html)　·　[回目录](#index)　·　21 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 4 | CWEB | [www-cs-faculty.stanford.edu](<https://www-cs-faculty.stanford.edu/~knuth/cweb.html>) |
| 5 | 原始报告 | [ias.edu](<https://www.ias.edu/library/ecp>) |
| 5 | 原始档案 | [turingarchive.kings.cam.ac.uk](<https://turingarchive.kings.cam.ac.uk/checking-large-routine>) |
| 5 | 原文 | [www-formal.stanford.edu](<https://www-formal.stanford.edu/jmc/towards/node6.html>) |
| 6 | 论文 | [doi.org](<https://doi.org/10.1090/psapm/019/0235771>) |
| 6 | 论文 | [sites.cs.ucsb.edu](<https://sites.cs.ucsb.edu/~kemm/courses/cs266/acmhoare69.pdf>) |
| 9 | 作者原文 | [cs.utexas.edu](<https://www.cs.utexas.edu/~boyer/mjrty.pdf>) |
| 12 | Burch 等，1990 | [cis.upenn.edu](<https://www.cis.upenn.edu/~lee/04cis700/papers/BCM%2B90.pdf>) |
| 12 | 创始人的回顾 | [doi.org](<https://doi.org/10.1145/1592761.1592781>) |
| 13 | Biere 等，1999 | [cca.informatik.uni-freiburg.de](<https://cca.informatik.uni-freiburg.de/papers/BiereCimattiClarkeZhu-TACAS99.pdf>) |
| 13 | Bradley | [theory.stanford.edu](<https://theory.stanford.edu/~arbrad/papers/IC3.pdf>) |
| 13 | 原论文 | [cs.cmu.edu](<https://www.cs.cmu.edu/~emc/papers/Conference%20Papers/Counterexample-guided%20Abstraction%20Refinement.pdf>) |
| 14 | The existence of refinement mapping | [sciencedirect.com](<https://www.sciencedirect.com/science/article/pii/030439759190224P>) |
| 15 | OSDI'08 | [usenix.org](<https://www.usenix.org/legacy/events/osdi08/tech/full_papers/cadar/cadar_html/index.html>) |
| 16 | 论文 | [gallium.inria.fr](<https://gallium.inria.fr/~xleroy/publi/compcert-CACM.pdf>) |
| 16 | 项目统计 | [trustworthy.systems](<https://trustworthy.systems/projects/OLD/l4.verified/numbers>) |
| 17 | Lean 文档 | [lean-lang.org](<https://lean-lang.org/doc/reference/latest/Tactic-Proofs/>) |
| 23 | Lean 文档 | [lean-lang.org](<https://lean-lang.org/doc/reference/latest/The-Type-System/Functions/>) |
| 25 | 烂尾的博士论文 | [zhuanlan.zhihu.com](<https://zhuanlan.zhihu.com/p/82579410>) |
| 26 | LLMs are making formal software verification feasible at a m | [anthropic.com](<https://www.anthropic.com/research/formal-verification>) |
| 28 | OSDI'96, Best Paper | [usenix.org](<https://www.usenix.org/legacy/publications/library/proceedings/osdi96/opening_remarks/proceedings.html>) |

<a name="lecture-13"></a>

## 13　软件分析工具

[讲义](https://jyywiki.cn/GSE/2026/lect13.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides13.html)　·　[回目录](#index)　·　12 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | Cert C Coding Standard | [cmu-sei.github.io](<https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/>) |
| 2 | 1991 | [dougengelbart.org](<https://dougengelbart.org/pubs/augment-132803-Bootstrapping.html>) |
| 2 | GCC | [gcc.gnu.org](<https://gcc.gnu.org/install/build.html>) |
| 3 | LATM, ICLR 2024 | [proceedings.iclr.cc](<https://proceedings.iclr.cc/paper_files/paper/2024/hash/ed91353f700d113e5d848c7e04a858b0-Abstract-Conference.html>) |
| 9 | Rice, 1953 | [di.ubi.pt](<https://www.di.ubi.pt/~desousa/DLPC/rice.pdf>) |
| 9 | Wiles, 1995 | [annals.math.princeton.edu](<https://annals.math.princeton.edu/1995/141-3/p01>) |
| 11 | QuickCheck, 2000 | [cs.tufts.edu](<https://www.cs.tufts.edu/comp/150FP/archive/john-hughes/quick.pdf>) |
| 12 | seL4 的假设清单 | [sel4.systems](<https://sel4.systems/Verification/assumptions.html>) |
| 17 | On the Naturalness of Software (ICSE'12) | [softwareprocess.es](<https://softwareprocess.es/pubs/hindle2012ICSE.pdf>) |
| 22 | Jim Gray 演讲存档，2006-12-10 | [jimgray.azurewebsites.net](<https://jimgray.azurewebsites.net/jimgraytalks.htm>) |
| 23 | SOSP'09 | [dl.acm.org](<https://dl.acm.org/doi/epdf/10.1145/1629575.1629587>) |
| 24 | SIGPLAN Notices'96 | [dl.acm.org](<https://dl.acm.org/doi/10.1145/249094.249108>) |

<a name="lecture-14"></a>

## 14　软件发布与运维

[讲义](https://jyywiki.cn/GSE/2026/lect14.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides14.html)　·　[回目录](#index)　·　20 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 3 | 独立检验 | [leanprover-community.github.io](<https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>) |
| 4 | 反例 | [arxiv.org](<https://arxiv.org/abs/2608.00222>) |
| 4 | 论文与形式化证明 | [github.com](<https://github.com/tristanbuckmaster/navier-stokes>) |
| 8 | Lab3 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/lab3.md>) |
| 9 | binary | [itbanana.com](<https://itbanana.com/demos/fable-52/fps.html>) |
| 10 | id Software 的 README | [classicdoom.com](<https://www.classicdoom.com/doominfo.htm>) |
| 10 | 史密森尼馆藏 | [si.edu](<https://www.si.edu/object/book-101-basic-computer-games%3Anmah_1465425>) |
| 11 | 回顾 | [learn.microsoft.com](<https://learn.microsoft.com/en-us/archive/msdn-magazine/2000/july/under-the-hood-happy-10th-anniversary-windows>) |
| 13 | Codex 发布记录 | [github.com](<https://github.com/openai/codex/releases>) |
| 13 | 工作流 | [github.com](<https://github.com/openai/codex/actions/runs/44837183549>) |
| 13 | 这个版本的下载清单 | [github.com](<https://github.com/openai/codex/releases/expanded_assets/rust-v0.173.0-alpha.4>) |
| 15 | 真正的理解 | [alpo.ge](<https://alpo.ge/remark.pdf>) |
| 16 | GPT Actions | [help.openai.com](<https://help.openai.com/en/articles/9442513-configuring-actions-in-gpts>) |
| 16 | GPT Store 发布公告 | [openai.com](<https://openai.com/index/introducing-the-gpt-store/>) |
| 16 | 迁移说明 | [help.openai.com](<https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq>) |
| 17 | 南大图书馆书目检索 | [opac.nju.edu.cn](<https://opac.nju.edu.cn/>) |
| 17 | 证书信任链 | [letsencrypt.org](<https://letsencrypt.org/certificates/>) |
| 24 | Amazon 工程师复盘 | [aws.amazon.com](<https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/>) |
| 24 | NGINX 压测 | [f5.com](<https://www.f5.com/company/blog/nginx/thread-pools-boost-performance-9x>) |
| 25 | Site Reliability Engineering | [sre.google](<https://sre.google/sre-book/introduction/>) |

<a name="lecture-15"></a>

## 15　开源软件与生态

[讲义](https://jyywiki.cn/GSE/2026/lect15.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides15.html)　·　[回目录](#index)　·　51 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 3 | ¥693 | [stats.gov.cn](<https://www.stats.gov.cn/sj/ndsj/2012/html/E0412C.HTM>) |
| 4 | 人民网现场报道，好兵摄 | [tech.sina.com.cn](<https://tech.sina.com.cn/it/e/2001-11-07/90828.shtml>) |
| 7 | Debian | [debian.org](<https://www.debian.org/doc/manuals/project-history/detailed.en.html>) |
| 7 | GNU | [gnu.org](<https://www.gnu.org/gnu/thegnuproject.html>) |
| 7 | Mozilla | [mozilla.org](<https://www.mozilla.org/en-US/about/history>) |
| 7 | OSI | [opensource.org](<https://opensource.org/about/history-of-the-open-source-initiative>) |
| 7 | 下载目录 | [mirror.math.princeton.edu](<https://mirror.math.princeton.edu/pub/oldlinux/Linus/Linux.html>) |
| 7 | 诞生 | [httpd.apache.org](<https://httpd.apache.org/ABOUT_APACHE>) |
| 8 | Graham 访谈 | [paulgraham.com](<https://www.paulgraham.com/frinterview.html>) |
| 8 | YC 的由来 | [paulgraham.com](<https://www.paulgraham.com/ycstart.html>) |
| 8 | 上线公告 | [github.blog](<https://github.blog/news-insights/we-launched/>) |
| 8 | 同名文章 | [paulgraham.com](<https://www.paulgraham.com/hp.html>) |
| 8 | 首次提交 | [github.blog](<https://github.blog/news-insights/the-library/github-turns-one/>) |
| 9 | 早期界面 | [blog.google](<https://blog.google/products-and-platforms/products/maps/look-back-15-years-mapping-world/>) |
| 9 | 设计回顾 | [blog.google](<https://blog.google/products-and-platforms/products/maps/never-ending-quest-for-perfect-map/>) |
| 10 | Bootstrap 1.0 的原版示例 | [getbootstrap.com](<https://getbootstrap.com/1.0.0/#grid>) |
| 10 | jQuery 十周年回顾 | [blog.jquery.com](<https://blog.jquery.com/2016/01/14/ten-years-of-jquery-and-beyond/>) |
| 11 | React 的设计 | [legacy.reactjs.org](<https://legacy.reactjs.org/blog/2013/06/05/why-react.html>) |
| 11 | TodoMVC 演示 | [todomvc.com](<https://todomvc.com/>) |
| 11 | 发布公告 | [developers.googleblog.com](<https://developers.googleblog.com/en/better-web-templating-with-angularjs-10/>) |
| 11 | 尤雨溪自述 | [blog.evanyou.me](<https://blog.evanyou.me/2015/10/25/vuejs-re-introduction/>) |
| 12 | LangChain | [docs.langchain.com](<https://docs.langchain.com/oss/python/langchain/overview>) |
| 12 | LangGraph | [docs.langchain.com](<https://docs.langchain.com/oss/python/langgraph/overview>) |
| 12 | MCP 协议 | [modelcontextprotocol.io](<https://modelcontextprotocol.io/docs/getting-started/intro>) |
| 12 | Zed 的实现 | [zed.dev](<https://zed.dev/blog/bring-your-own-agent-to-zed>) |
| 13 | Debian 宪法 | [debian.org](<https://www.debian.org/devel/constitution>) |
| 13 | 《Debian 宣言》 | [sources.debian.org](<https://sources.debian.org/src/debian-history/14.1/docs/debian-manifesto>) |
| 14 | Conventional Commits | [conventionalcommits.org](<https://www.conventionalcommits.org/en/v1.0.0/>) |
| 14 | Keep a Changelog | [keepachangelog.com](<https://keepachangelog.com/zh-CN/1.1.0/>) |
| 14 | MIT 许可证原文 | [opensource.org](<https://opensource.org/license/mit>) |
| 14 | Semantic Versioning | [semver.org](<https://semver.org/lang/zh-CN/>) |
| 15 | Python 打包指南 | [packaging.python.org](<https://packaging.python.org/en/latest/flow/#the-built-distributions-wheels>) |
| 16 | npm 目录规则 | [docs.npmjs.com](<https://docs.npmjs.com/cli/v11/configuring-npm/folders/#cycles-conflicts-and-folder-parsimony>) |
| 17 | Marilyn Strathern，1997 | [cambridge.org](<https://www.cambridge.org/core/journals/european-review/article/improving-ratings-audit-in-the-british-university-system/FC2EE640C0C44E3DB87C29FB666E9AAB>) |
| 17 | 参与、理解 | [blog.igns.top](<https://blog.igns.top/posts/ebpf-promises/>) |
| 20 | Debian 安全公告 | [lists.debian.org](<https://lists.debian.org/debian-security-announce/2024/msg00057.html>) |
| 20 | OSS-Fuzz 维护者复盘 | [github.com](<https://github.com/google/oss-fuzz/pull/10667>) |
| 20 | Red Hat 通报 | [redhat.com](<https://www.redhat.com/en/blog/urgent-security-alert-fedora-40-and-rawhide-users>) |
| 20 | XZ 维护者审查记录 | [tukaani.org](<https://tukaani.org/xz-backdoor/review.html>) |
| 20 | XZ 项目通报 | [tukaani.org](<https://tukaani.org/xz-backdoor/>) |
| 20 | 当时的补丁邮件 | [mail-archive.com](<https://www.mail-archive.com/xz-devel@tukaani.org/msg00512.html>) |
| 20 | 维护者的回信 | [mail-archive.com](<https://www.mail-archive.com/xz-devel@tukaani.org/msg00571.html>) |
| 21 | 发现者的邮件 | [openwall.com](<https://www.openwall.com/lists/oss-security/2024/03/29/4>) |
| 22 | Amazon EKS | [aws.amazon.com](<https://aws.amazon.com/eks/pricing/>) |
| 22 | token 数 | [api-docs.deepseek.com](<https://api-docs.deepseek.com/quick_start/pricing/>) |
| 22 | 服务费 | [support.google.com](<https://support.google.com/googleplay/android-developer/answer/112622>) |
| 22 | 订阅 | [redhat.com](<https://www.redhat.com/en/about/subscription-model-faq>) |
| 23 | 逆向产品设计文档 | [box.nju.edu.cn](<https://box.nju.edu.cn/seafhttp/f/df11bf75938e4efbaa5c/?op=view>) |
| 25 | Need for Speed: Most Wanted | [web.nfsmwo.com](<https://web.nfsmwo.com/zh/>) |
| 25 | Teleoperator | [teleoperator.mindblown.ai](<https://teleoperator.mindblown.ai/>) |
| 27 | How to Make (Almost) Anything | [ocw.mit.edu](<https://ocw.mit.edu/courses/mas-863-how-to-make-almost-anything-fall-2002/>) |

<a name="lecture-16"></a>

## 16　软件工程的未来

[讲义](https://jyywiki.cn/GSE/2026/lect16.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides16.html)　·　[回目录](#index)　·　16 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 2 | CC BY-SA 3.0 | [creativecommons.org](<https://creativecommons.org/licenses/by-sa/3.0/>) |
| 2 | Museum Rotterdam 藏品 78041 | [commons.wikimedia.org](<https://commons.wikimedia.org/wiki/File:Gele_tamagotchi,_objectnr_78041.JPG>) |
| 2 | 万代给初代玩家的答案 | [tamagotchi-official.com](<https://tamagotchi-official.com/us/series/original/faq/>) |
| 2 | 电子宠物 | [bilibili.com](<https://www.bilibili.com/video/BV1hDsGzPEae/>) |
| 6 | OpenJDK HotSpot | [github.com](<https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compilationPolicy.cpp>) |
| 8 | Instagram 联合创始人 Mike Krieger 的回忆 | [nextbigideaclub.com](<https://nextbigideaclub.com/magazine/conversation-do-fewer-things-better-instagram-co-founder-mike-krieger-on-simplicity-and-success/10579/amp/>) |
| 9 | Architecture-Based Runtime Software Evolution, ICSE ’98 | [cs.cmu.edu](<https://www.cs.cmu.edu/~garlan/17811/Readings/oreizy-icse98.pdf>) |
| 10 | The time is here for just-in-time systems: Challenges and op | [arxiv.org](<https://arxiv.org/abs/2605.24096>) |
| 11 | AlphaZero | [deepmind.google](<https://deepmind.google/blog/alphazero-shedding-new-light-on-chess-shogi-and-go/>) |
| 11 | 走向何方 | [inkandswitch.com](<https://www.inkandswitch.com/malleable-software/>) |
| 13 | DDD | [gnu.org](<https://www.gnu.org/software/ddd/>) |
| 13 | Yesterday, my program worked. Today, it does not. Why? | [doi.org](<https://doi.org/10.1145/318774.318946>) |
| 14 | 3,621 个论文标题的词云 | [jyywiki.cn](<https://jyywiki.cn/GSE/2026/p16/icse-review.html>) |
| 14 | Most Influential Papers | [icse-conferences.org](<https://icse-conferences.org/mostinfluential.html>) |
| 16 | 科研劝退信 | [jyywiki.cn](<https://jyywiki.cn/Letter.md>) |
| 17 | unkernel | [unkernel.dev](<https://unkernel.dev>) |

<a name="lecture-17"></a>

## 17　人因软件工程

[讲义](https://jyywiki.cn/GSE/2026/lect17.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides17.html)　·　[回目录](#index)　·　45 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | Keyboard acoustic emanations revisited | [newsarchive.berkeley.edu](<https://newsarchive.berkeley.edu/news/media/releases/2005/09/14_key.shtml>) |
| 1 | 看视频猜字 | [bilibili.com](<https://www.bilibili.com/video/BV1smCkzpEct>) |
| 3 | AI 开始大规模筛查问题论文，已令诺奖得主 David Baker 致歉 | [mp.weixin.qq.com](<https://mp.weixin.qq.com/s/JQJ--vSwP1Z11YLGc9-B_Q>) |
| 5 | 不用退学了 | [jw.nju.edu.cn](<https://jw.nju.edu.cn/f7/49/c26263a849737/page.htm>) |
| 6 | Xia 等人观察了 78 位开发者 | [xin-xia.github.io](<https://xin-xia.github.io/publication/TSE17.pdf>) |
| 7 | Perry 等人的早期 Codex 实验 | [arxiv.org](<https://arxiv.org/abs/2211.03622>) |
| 8 | 张旭豪和室友自己送饭 | [news.sjtu.edu.cn](<https://news.sjtu.edu.cn/zhxw/20180405/25919.html>) |
| 8 | 科斯 (1937) | [onlinelibrary.wiley.com](<https://onlinelibrary.wiley.com/doi/10.1111/j.1468-0335.1937.tb00002.x>) |
| 8 | 饿了么 | [news.sjtu.edu.cn](<https://news.sjtu.edu.cn/zhxw/20180405/36484.html>) |
| 9 | 同一段代码 | [nobelprize.org](<https://www.nobelprize.org/uploads/2018/10/popular-economicsciencesprize2018.pdf#page=3>) |
| 9 | 调整了派单时间 | [meituan.com](<https://www.meituan.com/news/NN25010305301035X>) |
| 11 | 1,000 元补贴 | [ndrc.gov.cn](<https://www.ndrc.gov.cn/xwdt/ztzl/tddgmsbgxhxfpyjhx/dfjy/202410/t20241022_1393847.html>) |
| 11 | 2024 年中央预算 | [mof.gov.cn](<https://www.mof.gov.cn/zhengwuxinxi/caizhengxinwen/202403/t20240312_3930417.htm>) |
| 11 | 一万亿元花在哪儿 | [zwgls.mof.gov.cn](<https://zwgls.mof.gov.cn/gzdt/202511/t20251102_3975538.htm>) |
| 11 | 谁选项目，谁拨款 | [m.mof.gov.cn](<https://m.mof.gov.cn/czxw/202408/t20240830_3942886.htm>) |
| 12 | 12 月 9 日 | [mp.weixin.qq.com](<https://mp.weixin.qq.com/s/rY4HO133m4vRJ0Q1tJGLEQ>) |
| 12 | 7 月 21 日 | [news.caijingmobile.com](<https://news.caijingmobile.com/article/detail/574506?source_id=40>) |
| 14 | 《哥达纲领批判》 | [marxists.org](<https://www.marxists.org/chinese/marx-engels2/03/17.htm>) |
| 15 | 《共同纲领》第 47 条 | [hljzx.gov.cn](<https://www.hljzx.gov.cn/contents/73/7476.html>) |
| 15 | 中学政治课程标准 | [mksxy.hbuas.edu.cn](<https://mksxy.hbuas.edu.cn/info/1010/4555.htm>) |
| 15 | 南京大学 | [dawww.nju.edu.cn](<https://dawww.nju.edu.cn/info/1171/74531.htm>) |
| 15 | 金陵大学 | [dawww.nju.edu.cn](<https://dawww.nju.edu.cn/xswh/ndxs/jldx/jldxdxs/y_jgcqdzdygg.htm>) |
| 16 | 1952 年的全国高校课程规定 | [gxzd.cbpt.cnki.net](<https://gxzd.cbpt.cnki.net/portal/journal/portal/client/paper/1826f0a775af4bad5ae75b0e0d01378e>) |
| 16 | 2007 年秋 | [moe.gov.cn](<https://www.moe.gov.cn/s78/A13/sks_left/s6387/moe_772/tnull_22942.html>) |
| 16 | 2020 年的课程方案 | [hudong.moe.gov.cn](<https://hudong.moe.gov.cn/srcsite/A26/jcj_kcjcgh/202012/t20201231_508361.html>) |
| 17 | John von Neumann | [homepage.math.uiowa.edu](<https://homepage.math.uiowa.edu/~jorgen/vonneumannquotesource.html>) |
| 19 | 三体公司 | [news.qq.com](<https://news.qq.com/rain/a/20251120A04J4W00>) |
| 19 | 嫡系修炼攻略 | [mp.weixin.qq.com](<https://mp.weixin.qq.com/s/5rx0lxihS5LYcWq4Dti52A>) |
| 19 | 比特大陆 | [cj.sina.com.cn](<https://cj.sina.com.cn/articles/view/2822771827/a840147302000sd1r>) |
| 20 | Conway's Law | [melconway.com](<https://melconway.com/Home/Conways_Law.html>) |
| 20 | Tom Cheatham 的修正 | [catb.org](<https://www.catb.org/jargon/html/C/Conways-Law.html>) |
| 20 | 原文 | [melconway.com](<https://melconway.com/research/committees.html>) |
| 22 | 《汉书》里的“曲突徙薪” | [zh.wikisource.org](<https://zh.wikisource.org/zh-hans/漢書/卷068>) |
| 23 | Guido 宣布卸任 BDFL | [mail.python.org](<https://mail.python.org/pipermail/python-committers/2018-July/005664.html>) |
| 23 | Linux 2.6.38 | [kernel.org](<https://kernel.org/doc/html/v6.14/process/2.Process.html#how-patches-get-into-the-kernel>) |
| 23 | 首届五人指导委员会 | [peps.python.org](<https://peps.python.org/pep-8100/#results>) |
| 24 | 4.0 | [nodejs.org](<https://nodejs.org/en/blog/announcements/foundation-v4-announce>) |
| 24 | 今后谁做技术决策 | [nodejs.org](<https://nodejs.org/en/blog/weekly/weekly-update.2015-02-13>) |
| 24 | 合并发布 | [nodejs.org](<https://nodejs.org/en/blog/release/v4.0.0>) |
| 24 | 这回核心组自己就是当事方 | [blog.rust-lang.org](<https://blog.rust-lang.org/inside-rust/2021/12/17/follow-up-on-the-moderation-issue/>) |
| 24 | 集体辞职的 PR #671 | [github.com](<https://github.com/rust-lang/team/pull/671>) |
| 25 | 一项同行评审实验 | [pmc.ncbi.nlm.nih.gov](<https://pmc.ncbi.nlm.nih.gov/articles/PMC9564227/>) |
| 26 | 本科毕业论文抽检 | [moe.gov.cn](<https://www.moe.gov.cn/srcsite/A11/s7057/202101/t20210107_509019.html>) |
| 27 | 23 分钟里 | [atlassian.com](<https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage>) |
| 27 | DORA 的研究 | [dora.dev](<https://dora.dev/capabilities/streamlining-change-approval/>) |

<a name="lecture-18"></a>

## 18　课程总结

[讲义](https://jyywiki.cn/GSE/2026/lect18.md)　·　[课件](https://jyywiki.cn/GSE/2026/slides18.html)　·　[回目录](#index)　·　14 条

| 页 | 课件中的文字 | 打开原文 |
| ---: | --- | --- |
| 1 | MIT + NO CLAUDE Licence | [github.com](<https://github.com/the-shop/mitnc>) |
| 1 | Rattle #27 | [github.com](<https://github.com/anthropics/rattle/pull/27>) |
| 3 | 古法编程死了以后 | [bilibili.com](<https://www.bilibili.com/video/BV1CnULz9Euk/>) |
| 6 | Michael Feathers 修过一个 bug | [michaelfeathers.silvrback.com](<https://michaelfeathers.silvrback.com/characterization-testing>) |
| 8 | Chaos Loop | [claude.dev](<https://claude.dev/blog/chaos-loop-claude-docs-launch/>) |
| 8 | Chaos Monkey | [netflixtechblog.com](<https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116>) |
| 10 | 大造假 | [zhihu.com](<https://www.zhihu.com/question/2118382130946503205>) |
| 11 | 小想法 | [xiaohongshu.com](<https://www.xiaohongshu.com/discovery/item/6b2791ba000000000b006a1b?source=webshare&xhsshare=pc_web&xsec_token=ABcV8y37rm7R4cloAiYds3rxlI-P3cxqhXE7GVjfU-ueo=&xsec_source=pc_share>) |
| 12 | Turning any PyTorch model into fast LLM inference | [arxiv.org](<https://arxiv.org/abs/2612.18018>) |
| 14 | 继续作为碳基生命体存在 | [bilibili.com](<https://www.bilibili.com/video/BV1VxU8zmEXE/>) |
| 15 | 相传 | [catalogimages.wiley.com](<https://catalogimages.wiley.com/images/db/pdf/9781119541769.excerpt.pdf#page=15>) |
| 15 | 这套胸针和耳环 | [cooperhewitt.org](<https://www.cooperhewitt.org/2013/12/31/festive-foil/>) |
| 16 | 1,000 多万美元 | [oberlin.edu](<https://www.oberlin.edu/news/happy-birthday-oberlins-favorite-chemist>) |
| 16 | 铝锭的价格 | [acs.org](<https://www.acs.org/education/whatischemistry/landmarks/aluminumprocess.html>) |

---

[回目录](#index)　·　[课程书单](README.md#books)　·　[返回系统书房](../README.md)
