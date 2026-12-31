[系统书房](../../README.md)　/　[阅读进度](../README.md)　/　系统边界

# Building Microservices

**Designing Fine-Grained Systems**<br>
Sam Newman · 第 2 版

> 库存和订单能拆成两个服务，值得现在就拆吗？

## 从这里读

从第 1 章了解独立部署和服务边界。接着读服务建模与通信相关章节。对每一个拆分收益，补一个需要长期承担的成本。

- [Sam Newman · 第 2 版与免费首章入口](https://samnewman.io/books/building_microservices_2nd_edition/)
- [作者对新项目是否适合微服务的讨论](https://samnewman.io/blog/2015/04/07/microservices-for-greenfield/)
- [原书目录与预览](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/)

## 试一试 · 让一次需求变化穿过两种架构

需求是“订单创建后保留库存十分钟”。画出同一进程内的两个模块，以及独立部署的两个服务。各标一次调用、一次失败和一次需要同时发版的改动。

哪一种设计真的允许团队独立修改与部署？如果两个服务每次都必须同时上线，你消除了什么耦合，又引入了什么耦合？

## 接着读

与[《领域驱动设计》](../domain-driven-design/README.md)一起确定业务边界。部署边界可以稍后再定。

## 阅读记录

每次追加一条，保留当时的判断。最近的记录放在最下方。

| 日期 | 版本与位置 | 我的理解、实验或疑问 | 下次继续 |
| --- | --- | --- | --- |

---

[更新书签](../README.md) · [AI 共读](../../AGENTS.md) · [回到书架](../../README.md#先读这五本)
