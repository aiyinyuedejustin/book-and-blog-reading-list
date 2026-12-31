[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　系统基础

# 深入理解计算机系统

**Computer Systems: A Programmer’s Perspective**<br>
Randal E. Bryant、David R. O’Hallaron · 第 3 版

> 敲下回车到屏幕上出现 hello，中间谁在做什么？

## 从这里读

第 1 章跟着一个 C 程序走完编译和运行。对链接器感到陌生时跳到第 7 章，关心缓存性能时看第 6 章。把章节作为地图，后面配合实验再读。

- [作者主页 · 课件、实验与勘误](https://csapp.cs.cmu.edu/3e/home.html)
- [配套代码与图例](https://csapp.cs.cmu.edu/3e/figures.html)
- [CMU 15-213 · 课程大纲](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/syllabus/syllabus.pdf)

## 试一试 · 拆开一次构建

对一个只打印 hello 的小程序，分别停在预处理、生成汇编、产生目标文件、链接四个阶段。可以用本机 C 编译器的 `-E`、`-S`、`-c` 选项。只看产物类型、大小和能否直接执行。

把打印函数的声明、目标文件里的外部符号、最终运行时调用的位置区分开。哪一步能成功，但下一步仍可能失败？

## 接着读

接着读 [OSTEP](../ostep/README.md)，把“一个程序怎样跑起来”延伸到“多个进程如何共享一台机器”。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
