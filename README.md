![Lishuai Dong · GUI agents and computer systems. Two action traces diverge and return to the same final state.](assets/profile-cover.png)

I’m **Lishuai Dong**, a student at Harbin Institute of Technology, Shenzhen. I study GUI agents and build small, inspectable experiments in computer systems.

我关心两个问题：怎样从屏幕和操作记录判断一个智能体完成了任务，以及它能否从一次失败中学会改进下一次尝试。

## GUI agents & paper reproductions

**Hyperagents Transfer Lab**

把解题程序和负责改进它的程序拆开迁移。对照论文中五次奥数评分实验，再用可以在笔记本上运行的检索任务，沿着同一棵谱系查看改进策略如何改变。

[四组迁移实验](https://lishuaidong333.github.io/hyperagents-transfer-lab/) · [论文表 4 复算](https://lishuaidong333.github.io/hyperagents-transfer-lab/paper-replay/) · [源码与运行说明](https://github.com/LIshuaiDong333/hyperagents-transfer-lab)

**GUI Harvest Lab**

从同一版桌面操作策略出发，比较原版与更新后的改进器。先读两轮实验如何分叉，再对照预算、失败证据和留出任务的表现。

[交互实验](https://lishuaidong333.github.io/gui-harvest-lab/) · [复现与运行说明](https://github.com/LIshuaiDong333/gui-harvest-lab) · [GUI-HARVEST 论文](https://arxiv.org/abs/2610.00948) · [MetaRSI 论文](https://arxiv.org/abs/2609.06396)

**Trajectory Lens**

Can a keyboard shortcut complete every milestone while following a different path? Compare actions and screen-state evidence in two recorded browser runs.

[Inspect the recording](https://lishuaidong333.github.io/trajectory-lens/?example=recording) · [Evaluator & CLI](https://github.com/LIshuaiDong333/trajectory-lens) · [Capture the example](https://github.com/LIshuaiDong333/trajectory-lens/tree/main/examples/playwright)

**Paper Replay Lab**

四篇论文，四个可运行的实验。从多视角 GUI 定位、视觉数学推理读到差分注意力和分词，逐项核对论文数值、公开数据与实测差异。

[中文交互讲解](https://lishuaidong333.github.io/paper-replay-lab/) · [代码与复现指南](https://github.com/LIshuaiDong333/paper-replay-lab)

## Interactive systems

| Experiment | What to try | Source |
| --- | --- | --- |
| [KV Serving Lab](https://lishuaidong333.github.io/kv-serving-lab/?example=azure) | Hold arrivals fixed. Compare first-token latency and throughput while tracing KV page ownership. | [Code](https://github.com/LIshuaiDong333/kv-serving-lab) · [Azure sample](https://github.com/LIshuaiDong333/kv-serving-lab/tree/main/examples/azure) |
| [Cache Loom](https://lishuaidong333.github.io/cache-loom/) | Vary associativity at equal capacity, then explain the misses using reuse distances. | [Code](https://github.com/LIshuaiDong333/cache-loom) |
| [Runqueue Studio](https://lishuaidong333.github.io/runqueue-studio/) | Give four schedulers the same arrivals and locate the preemptions on a timeline. | [Code](https://github.com/LIshuaiDong333/runqueue-studio) |
| [Join Garden](https://lishuaidong333.github.io/join-garden/) | Give a hash join and a nested-loop join the same skewed tables. Trace the output to its source rows. | [Code](https://github.com/LIshuaiDong333/join-garden) |

## Systems projects & coursework

**[CRaaS · Cyber Range as a Service](https://github.com/LIshuaiDong333/CRaaS)** is a React and FastAPI platform for editing network topologies, organizing resources and viewing monitoring data. [Illustrative network scenarios](https://github.com/LIshuaiDong333/CRaaS/blob/main/docs/scene-data.md)

<details>
<summary>Browse the course projects</summary>

| Interest | Repositories |
| --- | --- |
| Processor design | [Computer organization](https://github.com/LIshuaiDong333/computer-organization-labs) · [Single-cycle and pipelined CPUs](https://github.com/LIshuaiDong333/computer-design-practice-labs) · [Digital design in Vivado](https://github.com/LIshuaiDong333/cpu-design-labs) |
| Systems and data | [Operating systems](https://github.com/LIshuaiDong333/operating-systems-labs) · [Network protocols](https://github.com/LIshuaiDong333/computer-network-labs) · [Database systems](https://github.com/LIshuaiDong333/database-systems-labs) |
| From source to execution | [Compiler principles](https://github.com/LIshuaiDong333/compiler-principles-labs) · [CS:APP performance labs](https://github.com/LIshuaiDong333/csapp-labs) |
| Applications | [Aircraft War in Java Swing](https://github.com/LIshuaiDong333/aircraft-war-lab) · [Android and Java exercises](https://github.com/LIshuaiDong333/software-construction-practice-labs) |

</details>
