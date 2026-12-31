[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　软件演进

# 修改代码的艺术

**Working Effectively with Legacy Code**<br>
Michael Feathers · 原书第 1 版

> 旧系统会做一件看起来很奇怪的事。重构之前，谁能确定它能不能删？

## 从这里读

先看第 13 章 Characterization Tests，英文版第 186 页起。特征测试记录程序今天实际会做什么。要隔离时间、网络或存储等外部依赖，再回看第 4 章的接缝（seam）。

- [原书目录与第 4 章样章 · 可在目录查到第 13 章](https://www.informit.com/content/images/9780131177055/samplepages/0131177052.pdf#page=10)
- [密歇根大学客座课 · 遗留代码与测试](https://web.eecs.umich.edu/~xwangsd/courses/w23/lectures/guest-roscoe-bartlett.pdf#page=25)

## 试一试 · 给一段遗留行为留证据

假设旧程序把 `Alice@EXAMPLE.COM` 变为 `Alice@example.com`。先给当前输出写一条测试，再各写一个支持和反对“整串都改成小写”的业务假设。决定前，列出你希望拿到的调用方、提交记录或需求单。

把“程序实际行为”和“业务认可的行为”分成两列。如果需求方确认当前行为有错，哪些测试该更新，哪些行为还得继续保护？

## 接着读

[南大第 18 讲](https://jyywiki.cn/GSE/2026/lect18.md)举了成绩单末尾逗号的例子。读完 [Feathers 对特征测试的解释](https://michaelfeathers.silvrback.com/characterization-testing)，分别列出仓库里的测试可以告诉你的事，以及需要找表格使用者才能知道的事。

拿[90 次重构实验与旧系统迁移记录](../../articles/README.md#verification)对照自己的假设。先看结果，再区分哪些结论有实验支持。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
