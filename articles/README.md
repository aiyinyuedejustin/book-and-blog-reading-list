[系统书房](../README.md)　/　文章与访谈

# 工程现场的 24 篇选读

从一个问题出发，先读一篇，再回书里找能解释它的原理。下列中文标题概括各篇的切入点，链接通往原始文章、论文、访谈或讨论。

[流水线与反馈](#flow)　·　[设计与拆分](#design)　·　[测试与验证](#verification)　·　[建模与协作](#language)　·　[判断与评估](#judgment)　·　[自动化与人](#human)

<a name="flow"></a>

## 01　为什么写得越快，积压越多？

**[01　一个小团队的五层流水线](https://linux.do/t/topic/3438378)**　M1n9X · LINUX DO · 中文

留意两次瓶颈转移。先是合并、集成与回滚赶不上生成，后来轮到人的注意力。文中的提交量和效率是团队自述，适合顺着架构决策去读。

**[02　Coding agents need better systems, not smarter models](https://atfzl.com/coding-agents-need-better-systems/)**　Atif Afzal · 英文 · [原文暂不可用时看摘介](https://rubric.hrih.si/editions/2026-12-18/120/)

作者用 Meadows 的系统思维拆解 Agent 拿到的信息、拥有的权限和收到的反馈。试着找出一条让局部正确的操作损害整体结果的规则。

**[03　当自己做一个工具变得很便宜](https://brad.westness.cc/2026/08/28/rethinking-build-vs-rent-in-the-era-of-coding-agents/)**　Brad Westness · 英文

把队列看成存量，把生产者与消费者看成流入和流出。重试增加负载，自动扩容又有延迟，两者叠在一起会怎样？

**[04　运营 LLM Agent 时真正用上的四本非 AI 书](https://zenn.dev/kotsukotsu/articles/20261209_work-skills-books)**　kotsukotsu · Zenn · 日文

直接看第二本《Accelerate》。作者追问，当代码生成加速，交付指标能否照搬到评估和行为验证环节。

回到书里　[系统之美](../books/thinking-in-systems/README.md) · [Accelerate](../books/accelerate/README.md) · [凤凰架构](../books/phoenix-architecture/README.md)

<a name="design"></a>

## 02　怎么把判断力留在开发过程中？

**[05　重读软件设计的哲学](https://www.fanyamin.com/articles/2026-07-19-philosophy-software-design-ai-dfc2c347/)**　Walter Fan · 中文

给旧服务加功能，生成代码约三分钟，判断能否合并花了半小时。读的时候列一下，哪些判断必须了解其他模块才能做。

**[06　AI Skills with Matt Pocock](https://www.youtube.com/watch?v=4DhcSPkEbwI&t=5641s)**　Gergely Orosz × Matt Pocock · 英文访谈

链接从 1:34:01 的荐书问题开始。对照[访谈提要](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)与[开源工具](https://github.com/mattpocock/skills)，看深模块、统一语言和任务拆分怎样进入实际工作流。

**[07　Tracer Bullets: Keeping AI Slop Under Control](https://www.aihero.dev/tracer-bullets)**　Matt Pocock · 英文

只选一条穿过界面、服务、存储的最小功能，尽早拿到能验证的结果。试着用这个方法重写一条过大的开发任务。

**[08　Agent 已经会写代码，还值得学编程吗？](https://sebastianraschka.com/blog/2026/learning-to-code-with-agents.html)**　Sebastian Raschka · 英文

看作者怎样同时安排基础学习与工具练习。一个检验方法是读完后能否提出一个此前想不到的追问。

回到书里　[软件设计的哲学](../books/software-design/README.md) · [程序员修炼之道](../books/pragmatic-programmer/README.md) · [深入理解计算机系统](../books/csapp/README.md)

<a name="verification"></a>

## 03　测试通过，到底证明了什么？

**[09　The Agent Kept the Fence. It Didn't Know Why.](https://dikrana.dev/blog/characterization-tests-quirks/)**　Dik Rana · 英文实验

作者在 10 个小模块上做了 90 次重构，原有行为都保留下来，包括错误。对刻意保留的特殊逻辑，最终回答说对原因的次数依次为只给代码 0/15、补充调用方 7/15、补充提交历史 14/15。这个小实验区分了“保持行为”和“理解意图”，结果限于该模型与样本。

**[10　从旧系统的真实使用记录反推测试](https://x.com/unclebobmartin/status/2131054828084138064)**　Robert C. Martin · X · 英文短帖 · [公开镜像](https://www.teapawt.net/unclebobmartin/status/2131054828084138064)

作者让 Agent 根据旧应用的使用记录写测试，又亲自修正覆盖范围。拿它和上一个实验对读，想想哪些关键场景在记录中可能一次都没出现。

**[11　手艺会失传吗？AI 时代，程序员的工匠精神何以为继](https://ryu.xin/zh/posts/software-craft-after-ai/)**　Rocky Yu · 中文

在文中搜索“接缝”。先划定需要保护的外部行为，再决定如何隔离依赖。尤其适合准备第一次改动陌生系统的人。

**[12　读 DDIA 后，我做了一个抢票系统](https://qiita.com/bisketoriba/items/732b2203943f3b92fc32)**　bisketoriba · Qiita · 日文实验

读者自己定约束，让 Claude 实现。单座超卖修好以后，同一人同时购买不同座位仍能超过限额。看他怎样为第二条约束构造失败条件。

回到书里　[修改代码的艺术](../books/legacy-code/README.md) · [DDIA](../books/ddia/README.md)

<a name="language"></a>

## 04　谁来决定同一个词、同一段代码的含义？

**[13　Domain-driven design in the age of AI](https://nickneely.dev/writing/domain-driven-design-in-the-age-of-ai)**　Nick Neely · 英文

一个团队花半年共读 Eric Evans。看他们如何把共享术语写进仓库的 `CONTEXT.md`，再读文章虚构的订单取消场景。

**[14　复杂项目里，领域驱动设计还能帮上什么忙？](https://threedots.tech/post/ddd-and-ai-coding/)**　Miłosz Smółka · Three Dots Labs · 英文

先读开头的适用范围。作者讨论长期演化的复杂项目，明确提醒简单应用未必值得引入整套模式。

**[15　两位作者公开讨论函数长度与注释](https://github.com/johnousterhout/aposd-vs-clean-code/blob/main/README.md)**　John Ousterhout × Robert C. Martin · GitHub · 英文

先对文中的代码做自己的拆分，再看两位作者的理由。比较两种写法要求调用者知道多少细节。

**[16　Simon Willison 重读《人月神话》](https://lobste.rs/c/fh6huc)**　Simon Willison · Lobsters · 英文短评

他仍认同概念完整性，同时猜测 Agent 能降低后来者理解项目的成本。作者把后一点限定为经验观察，可以拿自己团队的交接过程检验。

回到书里　[领域驱动设计](../books/domain-driven-design/README.md) · [代码整洁之道](../books/clean-code/README.md) · [人月神话](../books/mythical-man-month/README.md)

<a name="judgment"></a>

## 05　谁来检查检查者？

**[17　Agentic Code Quality](https://addyosmani.com/blog/agentic-code-quality/)**　Addy Osmani · 英文

把代码质量放回 Agent 运行的环境里看。试着挑一条平时靠人提醒的约定，把它改成提交前可以自动检查的条件，再想一个检查仍会漏过的例子。

**[18　What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)**　Gergely Orosz · 英文 · 部分内容需订阅

公开提要列出了几种团队做法，包括按影响范围分配审查精力、审查计划与测试、控制改动大小。哪种做法最依赖团队对风险的正确判断？

**[19　Common pitfalls when building generative AI applications](https://huyenchip.com/2025/01/16/ai-engineering-pitfalls.html)**　Chip Huyen · 英文

先读第 5 节。自动评分器也可能不可靠，值得留下几个人和模型产生分歧的样例，追究分歧来自规则、材料还是理解。

**[20　Cache Consistency](https://newsletter.systemdesign.one/p/cache-consistency)**　Neo Kim · 英文

一份数据有了多个副本，“写入完成”就有了不同含义。把一次更新、一条迟到的通知、一次读取排成时间线，看用户到底会拿到哪个版本。

回到书里　[AI Engineering](../books/ai-engineering/README.md) · [Release It!](../books/release-it/README.md) · [Database Internals](../books/database-internals/README.md)

<a name="human"></a>

## 06　自动化之后，人还需要知道什么？

这四篇来自[南京大学《生成式软件工程》](../nju-generative-software-engineering-2026/README.md)。从操作员、工程团队和最终用户三个角度，看谁有信息、谁能改规则、谁在意外发生后负责。

**[21　Ironies of Automation](https://doi.org/10.1016/0005-1098(83)90046-8)**　Lisanne Bainbridge · 1983 · 英文 · [论文阅读版](https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf) · [第 2 讲](https://jyywiki.cn/GSE/2026/lect2.md) · [第 11 讲](https://jyywiki.cn/GSE/2026/lect11.md)

工业自动化把日常操作交给机器，复杂异常仍会落到人手里。先读讨论手工操作和监控的段落。再想一个很少出错的 Agent，半年都没有亲自操作的人接手时，靠什么重建现场？

**[22　Atlassian 的 2022 年 4 月事故复盘](https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage)**　Atlassian · 2022 · 英文 · [第 17 讲](https://jyywiki.cn/GSE/2026/lect17.md)

一个团队给出站点编号，另一个团队以为收到的是应用编号，删除接口恰好能处理两者。读完原因分析后，画出两种编号第一次可能被混用的地方。权限、类型检查和执行前预览，分别能挡住哪一步？

**[23　Malleable Software](https://www.inkandswitch.com/essay/malleable-software/)**　Geoffrey Litt 等 · Ink & Switch · 2025 · 英文 · [第 16 讲](https://jyywiki.cn/GSE/2026/lect16.md)

想想自己为了适应某个软件而反复做的一件小事。如果使用者可以直接改变工具，哪条规则应该归个人，哪条必须由协作者共同维护？尝试用一个团队共用的表格来回答。

**[24　Harness engineering](https://openai.com/index/harness-engineering/)**　Ryan Lopopolo · OpenAI · 2026 · 英文 · [第 8 讲](https://jyywiki.cn/GSE/2026/lect8.md)

重点读团队怎样缩短 `AGENTS.md`，把具体知识分散到可检索的文档，再自动检查它们有没有过期。找出一条反复提醒 Agent 的规则，判断它适合写在入口页、留在业务文档，还是交给程序直接检查。这是一个团队的实践记录。

回到书里　[Google SRE](../books/site-reliability-engineering/README.md) · [人是如何学习的](../books/how-people-learn/README.md) · [人月神话](../books/mythical-man-month/README.md)

---

[查看全部书目](../README.md#先读这五本)　·　[找书网站与榜单](../SOURCES.md)　·　[记录进度](../books/README.md)
