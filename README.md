<p>
  <img src="./assets/orbits.png" width="100%" alt="青金曲线绕成相互交叠的环面 / Interwoven teal and gold curves on a dark background">
</p>

**南京大学 · 软件工程硕士在读**<br>
Master’s student in Software Engineering at Nanjing University

我的方向是**计算力学与系统软件**。我用 C++20 构建多体仿真内核，结合确定性回放与 AI 辅助验证，分析机械设计、控制逻辑和数值求解器的改动如何影响系统行为。

My work spans **computational mechanics and systems software**. I use C++20 simulation, deterministic replay, and AI-assisted verification to study how changes in geometry, control logic, and numerical solvers affect machine behavior.

## 系统蓝图 · Target architecture

### [Genesis](https://github.com/bliss-fox/Genesis)　机械系统设计与仿真 / Mechanical simulation

从零件到整条产线，设计者用几何、运动副、驱动和控制逻辑构建可运行的机械系统。**C++20 世界内核**从同一设计版本生成 OCCT 几何与 Chrono 多体动力学模型，协调物理步进和 PLC 扫描周期。AI 在隔离副本中探索方案，仿真器独立核算负载吸收的功、能量收支与约束残差。

Designers compose parts, joints, actuators, and controllers into machines and production lines. A **C++20 simulation kernel** derives OCCT geometry and Chrono multibody models from one design revision and coordinates physics steps with PLC scans. AI explores design alternatives in isolation. The simulator independently checks work delivered to the load, energy balance, and constraint residuals.

[世界引擎 / World engine](https://github.com/bliss-fox/Genesis/blob/main/docs/WORLD_ENGINE.md)　·　[实现进度 / Implementation](https://github.com/bliss-fox/Genesis/blob/main/docs/ARCHITECTURE.md#genesis-release)

### [ReplayDelta](https://github.com/bliss-fox/ReplayDelta)　确定性回放与差分验证 / Deterministic replay

**C++20 回放引擎**在独立进程中对照不同版本，核对实际输入与事件顺序，验证快照恢复前后的行为一致性。领域适配器定义撮合规则与仿真容差。引擎定位首个出现差异的字段，在保留事件依赖和原故障条件的前提下，将长轨迹缩减为可执行的回归用例。

The C++20 engine isolates builds, verifies their input streams, and compares uninterrupted execution with checkpoint recovery. Domain adapters define invariants and numerical tolerances for mechanical systems and order matching. The engine locates the first divergent field and reduces the trace to a runnable regression case that preserves the original failure.

[架构设计 / Design](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/design.md)　·　[技术选型 / Systems survey](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)

### [TraceDesk](https://github.com/bliss-fox/TraceDesk)　AI 协同研发与独立验证 / AI-assisted engineering

**本地研发工作台**将架构决策、代码变更和验收依据关联到具体构建，通过 MCP 为 Codex 的设计、实现与独立复验会话分别提供上下文。构建或规则变更后，工作台标出失效的验证记录，将 ReplayDelta 生成的反例交给开发者，修复后再复验原始场景和相邻用例。

TraceDesk links design decisions, code changes, and test evidence to specific builds. A local MCP service supplies separate contexts for design, implementation, and independent review in Codex. When a build or rule changes, the workbench flags stale results, routes a reproducer from ReplayDelta to the developer, and schedules regression checks after the fix.

[工作台设计 / Design](https://github.com/bliss-fox/TraceDesk/blob/main/docs/design.md)　·　[验收协议 / Review template](https://github.com/bliss-fox/TraceDesk/blob/main/templates/handoff.md)

**联合设计推演 · Architecture study**<br>
[多速率仿真中的控制时序与回归验证](https://github.com/bliss-fox/bliss-fox/blob/main/notes/control-timing.md)　·　[Verifying control timing in a multirate simulation](https://github.com/bliss-fox/bliss-fox/blob/main/notes/control-timing.en.md)

## 工程实践 · Engineering & open source

**[AgentLens](https://github.com/bliss-fox/AgentLens)　智能体评测 / Agent evaluation**<br>
基于 HTTP/SSE 采集工具调用轨迹，在相同任务、种子和工具环境下做配对实验，用配对 Bootstrap 估计版本间成功率差异的置信区间。<br>
I capture tool calls over HTTP/SSE, pair runs by task and seed in a fixed environment, and use a paired bootstrap to estimate confidence intervals for the difference in success rates.

**[GraphFlow](https://github.com/Roarpeng/GraphFlow)　开源贡献 / [7 merged PRs](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged)**<br>
为代码知识图谱工具改进[增量测试选择](https://github.com/Roarpeng/GraphFlow/pull/71)、[Unicode 标识符重命名](https://github.com/Roarpeng/GraphFlow/pull/67)和[配置文件原子写入](https://github.com/Roarpeng/GraphFlow/pull/73)。<br>
My contributions cover test selection for non-ASCII paths, Unicode-aware symbol renaming, and atomic configuration updates.

<details>
<summary><strong>验证资料与工程札记 · Experiments, tests &amp; notes</strong></summary>

#### Genesis · 数值校验 / Numerical verification

[![支点右移 60 mm 后摆向反转。Moving the gold pivot 60 mm to the right reverses the initial swing.](./assets/genesis-pivot.svg)](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/native/world/README.md#L59-L68)

上图是释放后 20 ms 的角速度。固定左侧支点，在约 1 s 的基准中把步长从 16.667 ms 缩至 0.25 ms，最大角度误差从 9.80° 降至 0.12°。原生 RK4 参照与 SciPy DOP853 测试分别校验轨迹和误差峰值。

The diagram shows angular velocity 20 ms after release. In a separate one-second benchmark with the left pivot, reducing the step from 16.667 ms to 0.25 ms cut peak angular error from 9.80° to 0.12°. Independent RK4 and SciPy DOP853 checks cover the trajectory and peak error.

[演示 / Demo](https://github.com/bliss-fox/Genesis/blob/main/apps/world_viewer/README.md#m22)　·　[五组实测 / Results](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/native/world/README.md#L108-L129)　·　[轨迹测试 / Tests](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/tests/test_world_trajectory.py#L39-L103)

#### 项目记录 / Project artifacts

- **ReplayDelta**　[四组独立实验 / Four experiments](https://github.com/bliss-fox/ReplayDelta/tree/main/experiments) · [读取顺序对照 / Input-order trace](https://github.com/bliss-fox/ReplayDelta/blob/main/experiments/cross-check/result.txt)
- **TraceDesk**　[异步取消验收 / Cancellation review](https://github.com/bliss-fox/TraceDesk/blob/main/examples/cancel.md) · [C++20 推演 / Exercises](https://github.com/bliss-fox/TraceDesk/blob/main/docs/field-notes.md)
- **AgentLens**　[离线自测 / Evaluator self-test](https://github.com/bliss-fox/AgentLens#a-offline-evaluator-self-test) · [120 次脚本运行 / 120 scripted runs](https://github.com/bliss-fox/AgentLens/blob/c432c3e93e4412e7f196f08ed91767eedcc66e39/evidence/offline-benchmark.json)
- **GraphFlow**　[发布版本 / Release](https://github.com/Roarpeng/GraphFlow/tree/v3.8.0) · [回归测试 / Regression tests](https://github.com/Roarpeng/GraphFlow/tree/v4.0.0/tests)

[两份报告都写着「通过」，我还会追问什么？](https://github.com/bliss-fox/bliss-fox/blob/main/notes/what-did-we-verify.md)　·　[Both Reports Say “Pass.” What Did We Actually Verify?](https://github.com/bliss-fox/bliss-fox/blob/main/notes/what-did-we-verify.en.md)

</details>
