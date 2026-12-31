[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　AI 系统

# AI Engineering

**Building Applications with Foundation Models**<br>
Chip Huyen · 2025 年版

> 一个检索问答助手答错了，怎样分辨是没找到材料、读错材料，还是题目本身有歧义？

## 从这里读

先读第 3 章 Evaluation Methodology 和第 4 章 Evaluate AI Systems，给“答得好”定标准。再读第 6 章 RAG and Agents，把错误定位到具体步骤。

- [Chip Huyen · 原书配套仓库与案例](https://github.com/chiphuyen/aie-book)
- [逐章概要 · 可直接跳到第 3、4、6 章](https://github.com/chiphuyen/aie-book/blob/main/chapter-summaries.md)
- [作者长文 · Agents](https://huyenchip.com/2025/01/07/agents.html)

## 试一试 · 做一组能够归因的评估样例

选三道题。一道能从单篇文档回答，一道需要合并两份信息，另一道的答案根本不在资料里。每题先写预期证据和可接受答案。分别测试正常检索、直接提供证据、不给相关材料三种情况。

哪些错误能被补充证据修复？资料不足时，怎样的拒答算通过？把自动评分与人工判断不一致的那一例留下，解释下一次会改题目还是改系统。

## 接着读

读[谁来检查检查者](../../articles/README.md#judgment)中的评估案例，再回到[《修改代码的艺术》](../legacy-code/README.md)，比较可重复的行为测试与带判断成分的评估。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
