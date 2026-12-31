[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　设计争论

# 代码整洁之道

**Clean Code: A Handbook of Agile Software Craftsmanship**<br>
Robert C. Martin · 第 1 版

> 一个长函数拆成八个小函数，读者就更容易改对吗？

## 从这里读

选第 1 版的函数一章，先找出 Robert C. Martin 支持小函数的理由，再看他与 John Ousterhout 对同一段代码的不同判断。

- [第 1 版书目与目录](https://www.informit.com/store/clean-code-a-handbook-of-agile-software-craftsmanship-9780132350884)
- [Robert C. Martin · Schools of Thought](https://www.informit.com/articles/article.aspx?p=1235624&seqNum=4)

## 试一试 · 让两种设计接受同一次修改

拿一个包含优惠券和运费计算的结算函数，写两版。第一版按每个局部步骤拆分，第二版把金额规则集中到一个模块。然后加入“特定商品不参与满减”。

各要改几处？阅读过程中要记住哪些中间状态？如果两版的测试都通过，你仍会怎样说明取舍？

## 接着读

配合两位作者的[公开讨论](../../articles/README.md#language)与[《软件设计的哲学》](../software-design/README.md)第 4 章一起读。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
