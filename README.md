![Lishuai Dong — GUI agents and computer systems. An illustrated cursor points into a layered interface.](assets/profile-cover.png)

I’m **Lishuai Dong**, a student at Harbin Institute of Technology, Shenzhen. My research interest is **GUI agents**. I build tools for inspecting agent behavior and experimenting with computer systems.

你好！这里可以复核 GUI Agent 的操作轨迹，也可以在同一组请求上比较大模型推理调度策略。下方两个项目都提供浏览器实验台和命令行入口。

## Agent evaluation and inference systems

**[Trajectory Lens](https://github.com/LIshuaiDong333/trajectory-lens)** · [Inspect a browser recording](https://lishuaidong333.github.io/trajectory-lens/?example=recording)

Can a run take a detour and still satisfy its goal? Compare weighted action alignment with milestones grounded in observed state. The [recorded print-proof example](https://github.com/LIshuaiDong333/trajectory-lens/tree/main/examples/playwright) includes two candidate runs, their reference and a reproducible Playwright capture.

**[KV Serving Lab](https://github.com/LIshuaiDong333/kv-serving-lab)** · [Replay an Azure trace sample](https://lishuaidong333.github.io/kv-serving-lab/?example=azure)

Hold arrivals and token counts fixed while varying the batch policy, page size and per-iteration token budget. Compare simulated first-token latency and throughput, then inspect which requests held the KV pages. The [sample and conversion script](https://github.com/LIshuaiDong333/kv-serving-lab/tree/main/examples/azure) reproduce the input from Microsoft's public request trace.

## Interactive systems lab

| Open a demo | One experiment to try | Source |
| --- | --- | --- |
| [Cache Loom ↗](https://lishuaidong333.github.io/cache-loom/) | Change associativity at fixed capacity. Use reuse distances and a miss-ratio curve to explain the difference. | [Code](https://github.com/LIshuaiDong333/cache-loom) |
| [Join Garden ↗](https://lishuaidong333.github.io/join-garden/) | Give hash join and nested loops the same skewed tables. Compare their work and trace their output back to matching rows. | [Code](https://github.com/LIshuaiDong333/join-garden) |
| [Runqueue Studio ↗](https://lishuaidong333.github.io/runqueue-studio/) | Compare four schedulers on one arrival trace. Inspect where shortest-remaining-time-first preempts a running job. | [Code](https://github.com/LIshuaiDong333/runqueue-studio) |

## Featured project

**[CRaaS · Cyber Range as a Service](https://github.com/LIshuaiDong333/CRaaS)**  
A React and FastAPI platform for editing network topologies, organizing resources and viewing monitoring data. Start with the [illustrative network scenarios](https://github.com/LIshuaiDong333/CRaaS/blob/main/docs/scene-data.md).

## Explore the coursework

| Interest | Repositories |
| --- | --- |
| How processors execute instructions | [Computer organization](https://github.com/LIshuaiDong333/computer-organization-labs) · [Single-cycle and pipelined CPUs](https://github.com/LIshuaiDong333/computer-design-practice-labs) · [Digital design in Vivado](https://github.com/LIshuaiDong333/cpu-design-labs) |
| How systems move and manage data | [Operating systems](https://github.com/LIshuaiDong333/operating-systems-labs) · [Network protocols](https://github.com/LIshuaiDong333/computer-network-labs) · [Database systems](https://github.com/LIshuaiDong333/database-systems-labs) |
| From source code to execution | [Compiler principles](https://github.com/LIshuaiDong333/compiler-principles-labs) · [CS:APP performance labs](https://github.com/LIshuaiDong333/csapp-labs) |
| Building applications | [Aircraft War in Java Swing](https://github.com/LIshuaiDong333/aircraft-war-lab) · [Android and Java exercises](https://github.com/LIshuaiDong333/software-construction-practice-labs) |
