<p>
  <img src="./assets/orbits.png" width="100%" alt="青金曲线绕成相互交叠的环面 / Interwoven teal and gold curves on a dark background">
</p>

# 一个人能创造什么？　What can one person build?

**南京大学 · 软件工程硕士在读**<br>
Master’s student in Software Engineering at Nanjing University

**我希望成为一个能够将想象力转化为复杂工程的人。** 我对机器如何运动、计算机如何运行、复杂系统如何演化始终抱有好奇。我用 C++20 做多体仿真，研究事件顺序怎样改变系统行为。我也想知道，有了 AI 的帮助，一个人究竟能走多远？

**I want to turn imagination into complex, working systems.** I’m curious about how machines move, how computers work, and how complex systems evolve. I build multibody simulations in C++20, study how the order of events shapes system behavior, and explore how far one engineer can go with AI.

[工程札记 / Notes](#notes)　·　[项目 / Projects](#projects)　·　[开源 / Open source](#open-source)　·　[长期愿景 / Vision](#vision)

## 工程哲学 · How I think

我给自己的仿真平台出了一道考题。**拿走样机，关掉 AI，只留一张空白工作台，创作者能不能造出一台我从未预设过的机器，让它带着负载运转？**

Here’s the test I’ve set for my simulator. **Take away the examples, turn off AI, and start with an empty workbench. Can someone build a machine I never anticipated and make it run under load?**

我想把选择机构的自由留给创作者，把决定它能不能动的权力交给物理规律。动力不足时，一台停下来的机器可能正是仿真器算对了的证据。

The designer gets to choose the mechanism. Physics gets to decide whether it moves. When the motor is too weak, a machine that stalls can be evidence that the simulation got it right.

<a id="notes"></a>

## 工程札记 · Field notes

| 中文 | English |
| :--- | :--- |
| [断电之后，谁还在做功？](notes/after-cutoff.md)<br>计算力学 · 分段积分与能量核算 | [Who is doing work after the motor cuts out?](notes/after-cutoff.en.md)<br>Mechanics · Piecewise integration and energy balance |
| [一个算对的结果，为什么不能显示？](notes/late-result.md)<br>C++20 · 内存可见性与过期结果 | [When a correct result arrives too late](notes/late-result.en.md)<br>C++20 · Memory visibility and stale results |
| [两份报告都写着「通过」，我还会追问什么？](notes/what-did-we-verify.md)<br>系统验证 · 轨迹、终态与反例 | [Both reports say “pass.” What did we verify?](notes/what-did-we-verify.en.md)<br>Verification · Traces, final states, and counterexamples |
| [多速率仿真中的控制时序与回归验证](notes/control-timing.md)<br>系统设计推演 · 采样与执行延迟 | [Verifying control timing in a multirate simulation](notes/control-timing.en.md)<br>Design study · Sampling and actuation delay |

<a id="projects"></a>

## 三个项目 · What I’m building

### [Genesis](https://github.com/bliss-fox/Genesis)　从几何到运动 · From geometry to motion

一根连杆改了长度，哪些连接还成立？上一次仿真的结论还能用吗？我用 OCCT 计算几何与质量特性，用 Project Chrono 求解多体动力学，在 C++20 内核里把每次试验和约束关联到具体的设计版本。现在可以给平面机构施加有限转矩和阻尼负载。下一步，我要亲手从空台造一台机器。

Change the length of a link. Which joints are still valid? Can the last simulation tell us anything about the new design? I use OCCT for geometry and mass properties and Project Chrono for dynamics. The C++20 kernel ties each experiment and its constraints to a design revision. Planar mechanisms can now run under finite torque against a damping load. The blank-workbench challenge is my next test.

[设计愿景 / Vision](https://github.com/bliss-fox/Genesis/blob/main/docs/PROJECT_VISION.md) · [动力与负载复核 / Power and load review](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md) · [当前进度 / Status](https://github.com/bliss-fox/Genesis/blob/main/docs/ARCHITECTURE.md#genesis-release)

### [ReplayDelta](https://github.com/bliss-fox/ReplayDelta)　从结果追到事件 · Tracing an outcome back to an event

同一份订单记录，同一套撮合代码，只换读取顺序，两次都清空了订单簿，第一笔成交的买方却变了。第一条输入就已不同，第三条才触发成交。我用四组独立实验研究确定性回放。目标是从一条长轨迹里提取出能复现原故障的短用例，交给另一位工程师独立验证。

Same order log, same matching code, two empty books at the end. Changing only the read order gave the first trade to a different buyer. The inputs diverged at event one and the first trade occurred at event three. Four standalone experiments are the starting point for a replay engine that turns behavioral differences into regression tests another engineer can run.

[六行原始输出 / Raw trace](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/result.txt) · [C++20 实验 / C++20 probe](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/probe.cpp#L70-L121) · [开源选型 / Systems survey](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)

### [TraceDesk](https://github.com/bliss-fox/TraceDesk)　当证据发生变化 · When the evidence changes

如果一条反驳旧结论的记录从清单里消失了，争议就解决了吗？我在做一个可以独立于 AI 运行的工程复核客户端。现有的 TypeScript 与 SQLite 离线原型用合成案例验证，重启或清单回退后，过去的反证仍然可查。

If a record contradicting a decision disappears from a file listing, is the dispute settled? I’m building a local review tool that can work with every AI session closed. The offline TypeScript and SQLite prototype uses synthetic cases to check that conflicting evidence survives a restart or a rollback of the source list.

[产品构想 / Product design](https://github.com/bliss-fox/TraceDesk/blob/main/docs/product-form.md) · [原型 / Prototype](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/monitor.mts#L68-L126) · [反例测试 / Regression tests](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/client.test.mts#L17-L55)

<a id="open-source"></a>

## 开源与协作 · Open source

**[GraphFlow](https://github.com/Roarpeng/GraphFlow)　[7 个已合并的贡献 / 7 merged pull requests](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged)**

改了 `中文模块.ts`，工具却告诉你没有测试受到影响。Git 输出中的转义路径没能匹配源码索引。我在 [#71](https://github.com/Roarpeng/GraphFlow/pull/71) 中改用 `git status --porcelain -z` 读取路径，并在临时仓库里分别测试了文件修改与重命名。

Editing `中文模块.ts` could silently select zero tests because Git’s escaped path no longer matched the source index. In [#71](https://github.com/Roarpeng/GraphFlow/pull/71), I switched to NUL-delimited paths and added [regression tests](https://github.com/Roarpeng/GraphFlow/blob/de4aa5e8ce68e7253c3b2a70ca846e0e91c7fe04/tests/dehydrator-changed-paths.test.ts#L60-L97) for edits and renames in a temporary repository.

[Unicode 标识符重命名 / Unicode-aware renaming](https://github.com/Roarpeng/GraphFlow/pull/67) · [配置文件原子写入 / Atomic config writes](https://github.com/Roarpeng/GraphFlow/pull/73)

## 我怎样与 AI 协作 · How I work with AI

我用 Codex 读代码、比较方案、写实现和构造测试。面对一个看似正确的补丁，我最想保留的是那个能让旧代码失败的输入。如果测试连错误版本也能放过，我就得重新想想自己究竟在验证什么。

I use Codex to read code, compare designs, implement changes, and build tests. The part of a fix I most want to keep is the input that makes the old code fail. If the broken version passes too, I need to rethink what I’m testing.

**我也把开头那道考题留给自己。** 关掉 AI，换一个没见过的例子，我还能在纸上推导关键一步，预判程序会在哪里出错，再亲手改动代码验证它吗？

**I set myself a version of that opening challenge, too.** With AI switched off and an unfamiliar case in front of me, can I work through the key step on paper, predict where the program will fail, and change the code to test my prediction?

[AgentLens](https://github.com/bliss-fox/AgentLens) 是我研究智能体评测的项目。它的[离线自测](https://github.com/bliss-fox/AgentLens/blob/c432c3e93e4412e7f196f08ed91767eedcc66e39/evidence/offline-benchmark.json#L193-L221)用 120 次脚本运行检验评测过程能否复现。<br>
In [AgentLens](https://github.com/bliss-fox/AgentLens), I study how to evaluate tool-using agents. Its 120 scripted runs check the reproducibility of the evaluator itself.

<a id="vision"></a>

## 探索个体创造力的边界 · The long game

我喜欢追问一台机器为什么会这样运动，也想知道，描述这段运动的方程是怎样变成计算机里一条条指令的。我希望深入理解背后的数学、物理与计算原理，也希望拥有亲手构建这些系统的能力。

人工智能正在改变个人能够完成的事情。我愿意拥抱这种变化，借助它探索过去需要整个团队才能涉足的领域。同时，我希望始终保留独立思考、技术判断和亲手解决问题的能力。

**当一个人拥有扎实的基础科学知识、成熟的软件工程能力，以及能够高效协作的人工智能时，他究竟能够创造出怎样的世界？**

这将是我长期探索的问题。

I want to follow the motion of a machine all the way from the equations that describe it to the instructions a computer executes. I want to understand the mathematics, physics, and computation behind these systems and develop the ability to build them myself.

Artificial intelligence is changing what an individual can accomplish. I want to explore problems that once required entire teams, while cultivating the ability to reason independently, exercise technical judgment, and solve difficult problems firsthand.

**How far can one person go with a deep understanding of science, strong engineering skills, and the amplifying power of AI?**

That is the question I intend to spend years exploring.
