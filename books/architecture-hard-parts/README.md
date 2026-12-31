[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　架构取舍

# Software Architecture: The Hard Parts

**Modern Trade-Off Analyses for Distributed Architectures**<br>
Neal Ford、Mark Richards、Pramod Sadalage、Zhamak Dehghani · 2021 年版

> 预订成功、扣款成功、出票失败。补偿操作也可能失败时，谁来决定订单的最终状态？

## 从这里读

从第 12 章 Transactional Sagas 入手。对照由单个协调者安排动作和由各服务响应事件的两种方式，记下状态存在何处、失败由谁发现。

- [Neal Ford · 全书介绍与四位作者](https://nealford.com/books/ahp.html)
- [第 12 章 · 章节预览](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/ch12.html)
- [Mark Richards · 用 Saga 处理分布式事务](https://developertoarchitect.com/lessons/lesson53.html)

## 试一试 · 写一张失败与补偿对照表

给锁座、扣款、出票各写一行，列出成功证据、超时后的查询方法、允许的补偿动作。再模拟一次扣款成功但通知迟到的故障。

如果收到超时就立刻退款，会遇到什么竞态？如果改为等待对账，用户会多等多久？写下选择方案所依赖的业务承诺。

## 接着读

先用 [DDIA](../ddia/README.md) 理解一个数据库里的事务，再用 [Building Microservices](../building-microservices/README.md) 判断是否有必要跨越这么多服务。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
