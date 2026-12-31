[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　工程协作

# 人月神话

**The Mythical Man-Month: Essays on Software Engineering**<br>
Frederick P. Brooks Jr. · 20 周年纪念版

> 把同一份需求交给更多人或更多 Agent，谁来维护系统的一致性？

## 从这里读

先读第 4 章关于概念完整性的讨论，再回到第 2 章的人月估算。读每条判断时，先还原作者所处的项目条件，再判断哪些条件发生了变化。

- [纪念版目录与第 4 章样章入口](https://www.informit.com/store/mythical-man-month-the-essays-on-software-engineering-9780201835953)
- [Hacker News 软件工程书目 · 回看读者讨论](https://hackerbooks.org/topic/software-engineering)

## 试一试 · 把同一个功能交给三组人

假设三个人分别实现“删除账户”的界面、后端与审计记录。各自独立写下“删除完成”的含义，再汇总。记录冲突属于接口、业务语义还是交接成本。

如果 Agent 能瞬间解释所有历史代码，哪些协调成本可能下降？谁仍需决定删除能否撤销、审计记录能保留多久？

## 接着读

[南大第 4 讲课件](https://jyywiki.cn/GSE/2026/slides4.html)第 18 页把协作具体化为沟通关系。十个人两两联系，最多有 45 对。换成各组只通过一个接口交接，哪些沟通可以省掉，哪几对仍得直接商量？

把[Simon Willison 的重读意见](../../articles/README.md#language)当成有待检验的猜想。再用[《领域驱动设计》](../domain-driven-design/README.md)梳理团队共享的定义。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
