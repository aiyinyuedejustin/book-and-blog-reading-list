[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　服务可靠性

# Google SRE

**Site Reliability Engineering: How Google Runs Production Systems**<br>
Betsy Beyer、Chris Jones、Jennifer Petoff、Niall Richard Murphy 主编 · 2016 年第 1 版

> 一条告警值得把人叫醒吗？

## 从这里读

先看第 4 章，分清用户实际得到的服务、用什么指标衡量，以及团队承诺做到什么程度。再看第 6 章，把用户已经遇到的症状与机器内部的异常分开。以下章号对应课程引用的第 1 版。

- [Google 免费原书目录](https://sre.google/sre-book/table-of-contents/) · [版本入口](https://sre.google/books/)
- [第 4 章 · Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) · [第 6 章 · Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [南大第 14 讲 · 软件发布与运维](https://jyywiki.cn/GSE/2026/lect14.md) · [第 25 页的书籍链接](../../nju-generative-software-engineering-2026/appendix-links.md#lecture-14)

## 试一试 · 谁还没拿到票

过去 24 小时的一万次有效购票请求里，所有接口都返回了成功。其中 80 次在 30 秒后仍查不到票。团队的目标是让 99.5% 的有效请求在 30 秒内拿到可查询的票。分别用接口响应和实际出票算一次成功率。两份报表会让值班员做出相同决定吗？

接着区分两种情况。80 次失败全部发生在昨夜，现在已恢复。或者，它们全部发生在最近一分钟，且还在增加。给出每种情形下能立即采取的动作，再决定是否需要打断人。

## 接着读

对照[《Release It!》](../release-it/README.md)和[自动化与人的判断](../../articles/README.md#human)。发现用户受影响之后，值班员手里还有哪些能真正改变结果的操作？

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
