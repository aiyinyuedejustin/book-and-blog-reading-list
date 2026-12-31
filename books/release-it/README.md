[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　生产可靠性

# Release It!

**Design and Deploy Production-Ready Software**<br>
Michael T. Nygard · 第 2 版

> 一个很慢的外部接口，为什么会让本来健康的服务也不可用？

## 从这里读

先看第 4 章 Stability Antipatterns，找出等待如何占满共享资源。再读稳定性模式中的超时、舱壁隔离和断路器（Circuit Breaker）。

- [原书与试读入口](https://store.pragprog.com/titles/mnee2/release-it-second-edition/)
- [第 4 章 · 官方样章](https://media.pragprog.com/titles/mnee2/antipatterns.pdf)
- [Martin Fowler · 断路器示意与例子](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Google SRE · 应对过载](https://sre.google/sre-book/handling-overload/)

## 试一试 · 设计一次故障隔离演练

假设服务共有 20 个工作线程。推荐接口占满了它们，每个请求要等 30 秒，而健康的查询只需 10 毫秒。分别尝试缩短超时、给推荐接口单独的线程池、连续失败后暂时停止调用。

每种措施首先保护的是哪一种资源？服务恢复后，如何避免所有调用方同时涌回？画出一次探测成功和一次失败后的状态变化。

## 接着读

与[《凤凰架构》](../phoenix-architecture/README.md)对读。同一个超时问题，先从调用者看到的结果解释一遍，再从被占用的资源解释一遍。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
