[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　存储引擎

# Database Internals

**A Deep Dive into How Distributed Data Systems Work**<br>
Alex Petrov · 2019 年版

> 更新同一个键一百次，数据库把成本留给了写入、读取，还是后台整理？

## 从这里读

先看第 2 章 B-Tree Basics，再看第 7 章 Log-Structured Storage。先弄清页、排序文件和合并过程，再读读放大、写放大及空间放大。

- [Alex Petrov · 作者导读](https://www.databass.dev/book)
- [详细目录与章节预览](https://www.oreilly.com/library/view/database-internals/9781492040330/)

## 试一试 · 沿着同一个键追踪三个版本

顺序写入 a=1、b=2、a=3，最后删除 a。假设每两次写入生成一个新的有序文件，暂不合并。把两个文件的内容画出来，分别模拟查找 a 和 b。假设合并时还有更老的数据文件未参与。

为什么有时不能直接丢掉删除标记？如果换成原地更新的 B 树，这个例子中哪些成本会转移？说清你对缓存和持久化的假设。

## 接着读

配合 [DDIA](../ddia/README.md) 中的存储章节，回到[缓存一致性的案例](../../articles/README.md#judgment)。先判断问题发生在存储引擎内部，还是引擎之外。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
