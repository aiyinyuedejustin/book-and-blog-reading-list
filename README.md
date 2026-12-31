<p align="center">
  <img src="assets/bookshelf.webp" width="100%" alt="暮色里的系统书房。摊开的书页上是一座由书脊、服务器与电路搭成的城市，一只黑猫守着终端。">
</p>

<h1 align="center">系统书房 · The Systems Bookshelf</h1>

<p align="center">
  <strong>当 AI 写代码越来越快，哪些能力还值得慢慢练？</strong><br>
  <sub>17 本书　 ·　 20 篇文章与访谈　 ·　 每本书一个可以亲手验证的问题</sub>
</p>

<p align="center">
  <a href="#先读这五本"><img src="assets/nav-shelf.svg" width="116" alt="全部书目"></a>
  <a href="SOURCES.md"><img src="assets/nav-book-sites.svg" width="150" alt="找书网站与榜单"></a>
  <a href="articles/README.md"><img src="assets/nav-articles.svg" width="116" alt="文章选读"></a>
  <a href="EDITORIAL.md"><img src="assets/nav-selection.svg" width="116" alt="选书标准"></a>
  <a href="books/README.md"><img src="assets/nav-progress.svg" width="116" alt="阅读进度"></a>
  <a href="AGENTS.md"><img src="assets/nav-together.svg" width="116" alt="共读指南"></a>
</p>

一位工程师[用三分钟生成了一个功能，又花半小时判断能否合并](https://www.fanyamin.com/articles/2026-07-19-philosophy-software-design-ai-dfc2c347/)。另一支团队[打通了自动验证流水线](https://linux.do/t/topic/3438378)，接着发现，最稀缺的资源成了人的注意力。

**系统书房**从这些时刻选书。它关心工程师如何看懂一个陌生系统、说清真正的约束、找出足以推翻方案的证据，以及决定什么事值得亲自过问。这里把这些能力叫作**工程判断力**。

> [!TIP]
> **第一次来，可以只做一道题。** 每人限购四张票，系统也保证同一个座位不会卖两次。有人已经买了三张，同时打开两个窗口，各买一个不同的座位。他能买到第五张吗？<br>
> [先在纸上推一遍](books/ddia/README.md)　→　[再看有人怎样用 Claude 复现它](https://qiita.com/bisketoriba/items/732b2203943f3b92fc32)

## 找书网站与榜单

**[浏览 13 个找书网站 →](SOURCES.md)**　[豆瓣读书](https://book.douban.com/tag/) · [微信读书](https://weread.qq.com/web/category) · [Goodreads](https://www.goodreads.com/choiceawards/) · [Amazon 图书榜](https://www.amazon.com/gp/bestsellers/books) · [HackerBooks](https://hackerbooks.org/top) · [Five Books](https://fivebooks.com/category/technology/)

**[按 10 组主题找书 →](SOURCES.md#topics)**　[算法与数学](SOURCES.md#algorithms) · [证据与统计](SOURCES.md#evidence) · [判断与决策](SOURCES.md#decisions) · [注意力与学习](SOURCES.md#attention) · [写作与沟通](SOURCES.md#communication)

## 先读这五本

序号是建议的阅读顺序。点书名进入导读、原文入口、练习和个人笔记。

| 顺序 | 书名 | 从哪里开始 | 想练的判断 |
| :---: | --- | --- | --- |
| **01** | [软件设计的哲学](books/software-design/README.md) | 第 2、4、5 章 | 一个接口替调用者藏起了多少复杂性？ |
| **02** | [数据密集型应用系统设计 · DDIA](books/ddia/README.md) | 第 2 版第 8 章 | 并发操作怎样绕过一条看似正确的规则？ |
| **03** | [程序员修炼之道](books/pragmatic-programmer/README.md) | 20 周年版 · 曳光弹 | 怎样用最小的可运行功能提早发现错误？ |
| **04** | [修改代码的艺术](books/legacy-code/README.md) | 第 13 章 | 遇到古怪的旧行为，凭什么判断能不能删？ |
| **05** | [系统之美](books/thinking-in-systems/README.md) | 第 1、6 章 | 给一个环节提速，等待会转移到哪里？ |

<details>
<summary><strong>为什么是这五本？</strong>　查看筛选依据</summary>

首轮选书看当下实践、独立口碑、知识复利、长期检验和可读性。工具会换，判断一个抽象是否合适、一个系统会怎样失败、一份证据是否可信的能力仍能反复使用。遇到具体难题，下面的专题书可以提前读。

[完整选书说明](EDITORIAL.md)　·　[怎样读懂不同榜单](SOURCES.md#compare)

</details>

## 按问题查阅

另外十二本各有合适的出场时机。先挑一个眼下解释不清的现象。

| 方向 | 遇到这个问题时 | 翻开这本书 |
| --- | --- | --- |
| 程序运行 | 一行程序怎样变成正在运行的进程？ | [深入理解计算机系统 · CSAPP](books/csapp/README.md) |
| 操作系统 | 总工作量相同，为什么排队体验差这么多？ | [操作系统导论 · OSTEP](books/ostep/README.md) |
| 数据库 | 连续更新同一个键，读写成本落在哪里？ | [Database Internals](books/database-internals/README.md) |
| 分布式系统 | 多层服务同时重试会发生什么？ | [凤凰架构](books/phoenix-architecture/README.md) |
| 故障隔离 | 如何把一次局部故障关在局部？ | [Release It!](books/release-it/README.md) |
| 服务拆分 | 订单和库存值得拆成两个服务吗？ | [Building Microservices](books/building-microservices/README.md) |
| 数据一致性 | 已扣款却没出票，怎样处理部分成功？ | [Software Architecture: The Hard Parts](books/architecture-hard-parts/README.md) |
| 业务建模 | “取消订单”在不同团队里是同一件事吗？ | [领域驱动设计](books/domain-driven-design/README.md) |
| 代码可读性 | 函数越短越容易修改吗？ | [代码整洁之道](books/clean-code/README.md) |
| 团队协作 | 更多人或 Agent 并行工作，谁来保持整体一致？ | [人月神话](books/mythical-man-month/README.md) |
| AI 评测 | 自动评分很高，用户为什么仍拿到错误答案？ | [AI Engineering](books/ai-engineering/README.md) |
| 交付效能 | 提交量翻倍，交付能力也翻倍了吗？ | [Accelerate](books/accelerate/README.md) |

## 也可以从一篇文章开始

| 读一篇 | 带走一个问题 |
| --- | --- |
| [Dik Rana 的 90 次重构实验](articles/README.md#verification) | 保留了所有旧行为，意味着理解业务了吗？ |
| [Ousterhout 与 Martin 的公开争论](articles/README.md#language) | 两位作者意见相反时，能用同一个例子检验吗？ |
| [Addy Osmani 谈 Agent 代码质量](articles/README.md#judgment) | 哪些事交给自动检查，哪些事需要人来判断？ |

**[浏览全部 20 篇 →](articles/README.md)**　·　[继续读作者博客](SOURCES.md#people)　·　[找课程与原文](SOURCES.md#courses)

## 读到哪里，下次就从哪里开始

[阅读进度](books/README.md)保存最近的书签。每本书的目录保留自己的实验、疑问和修改过的判断。读完一节，留下一句自己现在能解释的事、一个还没想通的地方，就足够下次接着读。

支持访问 GitHub 的助手可以从[共读指南](AGENTS.md)和最近一条记录开始。想建立自己的阅读记录，也可以 [Fork 这份书架](https://github.com/aiyinyuedejustin/book-and-blog-reading-list/fork)。

---

<p align="center">
  <sub><a href="EDITORIAL.md">书房的选书原则</a>　 ·　 <a href="SOURCES.md">找书网站与榜单</a>　 ·　 <a href="https://github.com/aiyinyuedejustin/book-and-blog-reading-list/issues/new">推荐一篇值得追下去的原文</a></sub>
</p>
