[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　程序推理

# Structured Programming

Ole-Johan Dahl、Edsger W. Dijkstra、C. A. R. Hoare · 1972 年版

> 如果没法在脑子里跟完程序的每一步，凭什么相信它对任意长度的输入都成立？

## 从这里读

选读 Dijkstra 写的第一部分。先读 “On our inability to do much”，再读 “On our mental aids”。留意枚举、数学归纳和抽象各自帮人少记了什么。可以先跳过后面的长程序。

- [得州大学奥斯汀分校 · 作者手稿 EWD249 转录](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html)
- [全书书目](https://research.tue.nl/p/en/research-outputs/structured-programming) · [第一部分在书中的位置](https://research.tue.nl/p/en/research-outputs/notes-on-structured-programming)
- [南大第 7 讲 · 人的理解力有限，怎样检查大程序](https://jyywiki.cn/GSE/2026/lect7.md)

## 试一试 · 检查一台闸机

闸机收到一串票号。同一张票刷多少次都只能放行一次。程序从空集合和计数 0 开始，每遇到一个没见过的票号就记下它，放行人数加一。

先用空序列、A、A A、A B A 试一遍。再把“处理完前 k 次刷票后，集合里有什么，计数是多少”写成一句话。假设这句话已经成立，下一次刷票只有哪两种情况？最后把单闸机换成两台共享数据的闸机，找出原推理悄悄依赖的条件。

## 接着读

对照[《软件设计的哲学》](../software-design/README.md)的接口练习。如果调用者要自己先查再登记，哪条保证就从闸机内部转移到了调用者身上？

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
