[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　业务建模

# 领域驱动设计

**Domain-Driven Design: Tackling Complexity in the Heart of Software**<br>
Eric Evans · 原书 2003 年版

> 一句“允许用户取消订单”，在结算和仓库里能共用一个定义吗？

## 从这里读

从 Eric Evans 原书前 3 章入手，尤其是第 2 章里团队如何用同一套语言交流。想理解模型在何处失效时，再查限界上下文（Bounded Context）。

- [DDD 社区 · Eric Evans 原作](https://www.dddcommunity.org/book/evans_2003/)
- [Matt Pocock 的工具集 · 共享领域词汇](https://github.com/mattpocock/skills)

## 试一试 · 给三个团队写一张词汇表

给购物车、支付、仓储三个场景各写一行。谁能取消？取消的对象叫什么？已经发生的动作能否撤销？为每个场景写一个会被拒绝的请求。

把三个场景分别交给同一位同伴或 Agent，检查它能否说清“撤销付款”和“拦截发货”是否需要联动。哪句话仍有两种解释？

## 接着读

看[团队共读与订单示例](../../articles/README.md#language)。区分作者真实使用的词汇表与文章为了说明问题构造的订单场景。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
