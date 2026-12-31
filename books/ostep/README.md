[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　系统基础

# 操作系统导论

**Operating Systems: Three Easy Pieces**<br>
Remzi H. Arpaci-Dusseau、Andrea C. Arpaci-Dusseau · 在线版

> 两个调度策略能跑完相同的工作，为什么操作起来完全不同？

## 从这里读

若没接触过进程，先读第 4 章。接下来依次看第 7 章的周转时间与响应时间、第 8 章的多级反馈队列。在线版按章提供免费 PDF。

- [在线原书与作业](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [第 7 章 · Scheduling: Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf)
- [威斯康星大学 CS537 · 教学安排](https://pages.cs.wisc.edu/~shivaram/cs537-sp19/)

## 试一试 · 手排三个任务

单核，任务 A、B、C 在时刻 0 同时到达，分别需要 20、2、1 秒 CPU 时间，忽略切换开销。先按 A、B、C 顺序运行到结束，再改成时间片为 1 秒的轮转。记录每个任务第一次运行和最后完成的时刻。

分别计算平均响应时间和平均周转时间。哪种策略更适合交互程序？若转到 Agent 工作流，哪些步骤其实无法被安全抢占？

## 接着读

可与[《系统之美》](../thinking-in-systems/README.md)对读。一个问题是先服务谁，另一个是整个队列能否消化流入量。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
