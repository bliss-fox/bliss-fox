<p>
  <img src="./assets/motion.png" width="100%" alt="镜微尘 · BLISS-FOX — 无声铃鹿与运动轨迹 / Silence Suzuka on a night track with a motion-capture overlay">
</p>

**南京大学 · 软件工程硕士在读**<br>
Master’s student in Software Engineering at Nanjing University

我用 **C++20** 开发刚体仿真系统，用 **Python** 校核数值解、评测智能体。两次运行即使终态相同，过程也可能不同。我追踪的是最早出现差异的那一帧、那笔成交或那次工具调用。

I build rigid-body simulators in **C++20** and use **Python** to check numerical solutions and evaluate AI agents. Two runs can end in the same state and still take different paths. I trace the first divergence to a simulation frame, a trade, or a tool call.

### <img src="./assets/pendulum.svg" width="26" height="26" align="center" alt=""> [Genesis](https://github.com/bliss-fox/Genesis) · 刚体仿真 / Rigid-body simulation

**五组步长都通过了首步测试，只有两组通过整段校验。** 我用 OCCT 计算质量、质心与转动惯量，让 Project Chrono 推演运动，再用独立的 RK4 积分逐帧核对转角。测试里另用 SciPy 的 DOP853 复核误差峰值及其出现时刻。

**All five time steps passed the first-step check. Only two passed the full trajectory test.** I use OCCT for mass properties and Project Chrono for dynamics. An independent RK4 solver checks each frame, and a separate SciPy DOP853 test verifies the peak error and when it occurs.

[![支点右移 60 mm 后摆向反转。Moving the gold pivot 60 mm to the right reverses the initial swing.](./assets/genesis.svg)](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/native/world/README.md#L59-L68)

金色支点越过黑白质心标记，初始摆向随之反转。图中是释放后 **20 ms** 的角速度。固定左图支点，在约 **1 s** 的基准实验中将步长从 16.667 ms 缩至 0.25 ms，最大角度误差从 **9.80° 降至 0.12°**。

Moving the gold pivot past the center of mass reverses the swing. The diagram shows angular velocity **20 ms** after release. In a **one-second** benchmark using the left setup, reducing the step from 16.667 ms to 0.25 ms cut peak angular error from **9.80° to 0.12°**.

[上手试摆 / Demo](https://github.com/bliss-fox/Genesis/blob/main/apps/world_viewer/README.md#m22) · [五组实测 / Results](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/native/world/README.md#L108-L129) · [轨迹测试 / Tests](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/tests/test_world_trajectory.py#L39-L103)

### <img src="./assets/replay.svg" width="26" height="26" align="center" alt=""> [ReplayDelta](https://github.com/bliss-fox/ReplayDelta) · 事件回放 / Event replay

四笔同价订单，两次回放都清空了订单簿，第一笔成交的买方却从 A 变成 B。我只改了 MCAP 的读取顺序。第 1 条输入已经不同，第 3 条才触发成交。设计回放引擎时，我把输入顺序校验放在版本比较之前。

I replayed four orders at the same price. Both runs emptied the book, yet the first buyer changed from A to B. Switching the MCAP read order changed **event 1**. The first trade came at **event 3**. My replay design checks the sequence each build consumed before comparing outputs.

[原始输出 / Trace](https://github.com/bliss-fox/ReplayDelta/blob/main/experiments/cross-check/result.txt) · [四组实验 / Experiments](https://github.com/bliss-fox/ReplayDelta/tree/main/experiments) · [40 个仓库的选型手记 / Survey](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)

### <img src="./assets/lens.svg" width="26" height="26" align="center" alt=""> [AgentLens](https://github.com/bliss-fox/AgentLens) · 智能体评测 / Agent evaluation

固定任务、随机种子与工具响应，逐次对比基线和候选版本的调用记录。离线自测覆盖 **6 个任务 × 10 个种子 × 2 个版本**，共 120 次脚本运行，验证评测器自身能否复现结果。

I compare tool calls across builds with tasks, seeds, and tool responses held fixed. The offline suite replays **120 scripted runs** across six tasks, ten seeds, and two versions. The results measure the reproducibility of the evaluator itself.

[离线自测 / Self-test](https://github.com/bliss-fox/AgentLens#a-offline-evaluator-self-test) · [评测记录 / Evidence](https://github.com/bliss-fox/AgentLens/blob/c432c3e93e4412e7f196f08ed91767eedcc66e39/evidence/offline-benchmark.json)

### <img src="./assets/branch.svg" width="26" height="26" align="center" alt=""> [GraphFlow](https://github.com/Roarpeng/GraphFlow) · 开源贡献 / Open source

[**7 个 PR 已合并 / 7 merged PRs**](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged) · 4 项修复，3 项维护 / 4 fixes, 3 maintenance changes

- [#71](https://github.com/Roarpeng/GraphFlow/pull/71) 改用 NUL 分隔的 Git 输出，修复中文路径导致的漏测。<br>Switched to NUL-delimited Git output so changes to non-ASCII paths trigger the right tests.
- [#73](https://github.com/Roarpeng/GraphFlow/pull/73) 安装器遇到损坏的配置会备份并停止覆盖，正常更新采用原子写入。<br>Preserved malformed configs and made routine installer writes atomic.
- [#67](https://github.com/Roarpeng/GraphFlow/pull/67) 修正标识符边界，重命名 `el` 时保留 `$el`，同时支持中文标识符。<br>Fixed rename boundaries for Unicode identifiers and kept `$el` intact when renaming `el`.

[发布版本 / Release](https://github.com/Roarpeng/GraphFlow/tree/v3.8.0) · [回归测试 / Regression tests](https://github.com/Roarpeng/GraphFlow/tree/v4.0.0/tests)

### <img src="./assets/trace.svg" width="26" height="26" align="center" alt=""> [TraceDesk](https://github.com/bliss-fox/TraceDesk) · AI 研发工作台设计 / AI workbench design

同名测试昨天通过，能否放行今天的构建？我把 Genesis 的取消任务拆成排队中、运行中和旧结果迟到三种情形，整理成 Codex 交接模板与 C++20 推演题。

Can yesterday’s passing test clear today’s build? I turned three cancellation cases from Genesis into a Codex handoff template and C++20 exercises covering queued work, running jobs, and late results.

[验收案例 / Review](https://github.com/bliss-fox/TraceDesk/blob/main/examples/cancel.md) · [交接模板 / Template](https://github.com/bliss-fox/TraceDesk/blob/main/templates/handoff.md) · [推演题 / Exercises](https://github.com/bliss-fox/TraceDesk/blob/main/docs/field-notes.md)

---

**工程札记 · Engineering notes**

[两份报告都写着「通过」，我还会追问什么？](https://github.com/bliss-fox/bliss-fox/blob/main/notes/what-did-we-verify.md)<br>
[Both Reports Say “Pass.” What Did We Actually Verify?](https://github.com/bliss-fox/bliss-fox/blob/main/notes/what-did-we-verify.en.md)
