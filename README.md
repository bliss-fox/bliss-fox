<p>
  <img src="./assets/orbits.png" width="100%" alt="青金曲线绕成相互交叠的环面 / Interwoven teal and gold curves on a dark background">
</p>

# 我想造一台源码里找不到的机器

*I want to build a machine you won’t find in the source code.*

我在南京大学读软件工程硕士，和 AI 一起用 C++20 写 [Genesis](https://github.com/bliss-fox/Genesis)，一个可以亲手造机器的物理世界。

第一台机器要干什么，可以先定。比如，让一根轴朝一个方向不停地转，带着另一根轴克服阻力来回摆。

至于用几根杆、支点放哪儿、零件怎么连，我想等这版引擎定下来再动笔。要是太早画好图纸，我怕自己写着写着，顺手就把答案也写进去了。

到那天，我会关掉 AI，移走样机，在空白工作台上画下第一个零件。

**我想让造机器的我，给写引擎的我一个惊喜。**

I’m a master’s student in Software Engineering at Nanjing University. With AI as a coding partner, I’m building [Genesis](https://github.com/bliss-fox/Genesis), a C++20 physics sandbox for inventing machines.

I can give the first machine a job today. Say one shaft spins continuously in one direction. Make a second shaft swing back and forth against a load.

How many links? Where do the pivots go? I’m saving the sketch until I freeze this version of the engine. Draw it too soon and I might slip the answer into the code without noticing.

Then I’ll turn off AI, put the examples away, and draw the first part on an empty workbench. **I want the inventor in me to surprise the engineer who built the simulator.**

[项目 / Projects](#projects)　·　[工程札记 / Notes](#notes)　·　[开源 / Open source](#open-source)　·　[长期愿景 / Vision](#vision)

<a id="projects"></a>

## 我凭什么相信自己的程序？ · What would convince me?

### [Genesis](https://github.com/bliss-fox/Genesis)　一次让我放心的失败 · A reassuring failure

「输出轴的摆幅至少要有 250°。」这句话应该写进程序的哪一部分？

我让同一套四连杆机构[跑了三次](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/tests/m26_contract.cpp#L657-L681)。第一次不设目标。第二次考核输入转角和对负载做的功，通过。第三次换成上面那条要求，没通过。最让我放心的是，[三份轨迹快照逐字节相同](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m26_headless.py#L637-L652)。

OCCT 从几何和密度算出质量与惯量，Project Chrono 根据受力和约束求出运动。目标角度只交给验收程序。**我可以改主意，牛顿不用。**

“The output shaft must swing through at least 250°.” Where in the code should that sentence live?

I ran [the same four-bar linkage three times](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/tests/m26_contract.cpp#L657-L681). First, no target. Next, minimum input rotation and work done against the load. It passed. Then I tried the 250° requirement. It failed. What reassured me was that [all three sets of snapshots were identical down to the last byte](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m26_headless.py#L637-L652).

OCCT computes mass and inertia from geometry and density. Project Chrono solves for motion under forces and constraints. Only the acceptance check needs the target angle. **I changed my mind. Newton didn’t.**

[设计愿景 / Vision](https://github.com/bliss-fox/Genesis/blob/main/docs/PROJECT_VISION.md) · [动力与负载复核 / Power and load review](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md) · [当前进度 / Status](https://github.com/bliss-fox/Genesis/blob/main/docs/ARCHITECTURE.md#genesis-release)

### [ReplayDelta](https://github.com/bliss-fox/ReplayDelta)　空订单簿里看不见的事 · What an empty book can hide

做仿真时，我担心两条轨迹走了不同的路，恰好在最后一帧相遇。为了把这件事看清楚，我换了个能用纸笔算完的例子。

四笔同价订单，同一个撮合器。按文件顺序读，第一笔成交给了 A。按记录时间读，给了 B。最后两边的订单簿都空了。第一笔成交发生在第三条输入，分歧却从第一条就开始了。我想让 ReplayDelta 把这样一段差异从几百万条事件里挑出来，缩成另一个人也能用纸笔复核的几行。

Two trajectories can meet in the last frame after taking different paths. I wanted an example small enough to work through with a pencil.

Four orders, one price, one matching engine. Reading in file order gave the first fill to A. Reading by timestamp gave it to B. Both books ended empty. The first trade happened at event three, but the inputs had already diverged at event one. My goal for ReplayDelta is to take a failure buried in millions of events and shrink it to a few lines someone else can check by hand.

[六行原始输出 / Raw trace](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/result.txt) · [C++20 实验 / C++20 probe](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/probe.cpp#L70-L121) · [开源选型 / Systems survey](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)

### [TraceDesk](https://github.com/bliss-fox/TraceDesk)　写给几个月后的自己 · For my future self

几个月后再打开一个项目，我最希望找回的，可能是当初让我犹豫过的那条失败记录。

在 TraceDesk 的一个合成实验里，执行器本该在第 17 步动作，有一次却在第 16 步就动了。后来清单退回旧版，只剩下准时的那次记录。重新打开用 TypeScript 和 SQLite 写的离线原型，仍能查到那条反证。**我还欠那一步一个解释。**

When I reopen a project months later, the one thing I most want to recover might be the failed run that gave me pause.

In a synthetic test for TraceDesk, an actuator fires at step 16 instead of step 17. Later, the evidence list rolls back to a version that contains only the on-time run. The offline TypeScript and SQLite prototype remembers the conflict across restarts. **I still owe that early step an explanation.**

[产品构想 / Product design](https://github.com/bliss-fox/TraceDesk/blob/main/docs/product-form.md) · [原型 / Prototype](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/monitor.mts#L68-L126) · [反例测试 / Regression tests](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/client.test.mts#L17-L55)

<a id="notes"></a>

## 工程札记 · Field notes

| 中文 | English |
| :--- | :--- |
| [断电之后，谁还在做功？](notes/after-cutoff.md)<br>计算力学 · 分段积分与能量核算 | [Who is doing work after the motor cuts out?](notes/after-cutoff.en.md)<br>Mechanics · Piecewise integration and energy balance |
| [一个算对的结果，为什么不能显示？](notes/late-result.md)<br>C++20 · 内存可见性与过期结果 | [When a correct result arrives too late](notes/late-result.en.md)<br>C++20 · Memory visibility and stale results |
| [两份报告都写着「通过」，我还会追问什么？](notes/what-did-we-verify.md)<br>系统验证 · 轨迹、终态与反例 | [Both reports say “pass.” What did we verify?](notes/what-did-we-verify.en.md)<br>Verification · Traces, final states, and counterexamples |
| [多速率仿真中的控制时序与回归验证](notes/control-timing.md)<br>系统设计推演 · 采样与执行延迟 | [Verifying control timing in a multirate simulation](notes/control-timing.en.md)<br>Design study · Sampling and actuation delay |

<a id="open-source"></a>

## 开源与协作 · Open source

**[GraphFlow](https://github.com/Roarpeng/GraphFlow)　[7 个已合并的贡献 / 7 merged pull requests](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged)**

改了 `中文模块.ts`，工具却告诉你没有测试受到影响。Git 输出中的转义路径没能匹配源码索引。我在 [#71](https://github.com/Roarpeng/GraphFlow/pull/71) 中改用 `git status --porcelain -z` 读取路径，并在临时仓库里分别测试了文件修改与重命名。

Editing `中文模块.ts` could silently select zero tests because Git’s escaped path no longer matched the source index. In [#71](https://github.com/Roarpeng/GraphFlow/pull/71), I switched to NUL-delimited paths and added [regression tests](https://github.com/Roarpeng/GraphFlow/blob/de4aa5e8ce68e7253c3b2a70ca846e0e91c7fe04/tests/dehydrator-changed-paths.test.ts#L60-L97) for edits and renames in a temporary repository.

[Unicode 标识符重命名 / Unicode-aware renaming](https://github.com/Roarpeng/GraphFlow/pull/67) · [配置文件原子写入 / Atomic config writes](https://github.com/Roarpeng/GraphFlow/pull/73)

## 关掉 AI 以后，什么留在我身上？ · What stays with me?

我用 Codex 读源码、比较方案、写实现、构造反例。关掉对话窗口，代码会留在 Git 里。至于我学到了多少，我更愿意换一道题来试。

比如，[上一次](notes/late-result.md)是零件厚度变了，旧计算的结果不能再写回。这次我一毫米也不改，只让同一个设计算两次，第二次先算完。上一版的保护还管用吗？我想先在纸上把两次计算画出来，再去看那几行 C++。

I use Codex to read source, explore designs, write code, and construct counterexamples. When I close the chat, Git keeps the code. To find out what I’ve kept, I change the problem.

In [the original test](notes/late-result.en.md), editing a part made a pending result obsolete. This time, leave every dimension alone. Run the same design twice and let the second run finish first. Will the old safeguard still work? I want to draw both timelines on paper before I look at the C++.

[AgentLens](https://github.com/bliss-fox/AgentLens) 是我研究智能体评测的项目。它的[离线自测](https://github.com/bliss-fox/AgentLens/blob/c432c3e93e4412e7f196f08ed91767eedcc66e39/evidence/offline-benchmark.json#L193-L221)用 120 次脚本运行检验评测过程能否复现。<br>
In [AgentLens](https://github.com/bliss-fox/AgentLens), I study how to evaluate tool-using agents. Its 120 scripted runs check the reproducibility of the evaluator itself.

<a id="vision"></a>

## 探索个体创造力的边界 · The long game

**我希望成为一个能够将想象力转化为复杂工程的人。**

AI 帮我省下的时间，我想花一部分去追究一根轴为什么这样转。从它的运动追到微分方程，追到求解器走过的每一个时间步，最后追到处理器执行的指令。然后再沿这条路走回来，亲手造出那台机器。

人工智能正在改变个人能够完成的事情。我愿意拥抱这种变化，借助它探索过去需要整个团队才能涉足的领域。同时，我希望始终保留独立思考、技术判断和亲手解决问题的能力。

**当一个人拥有扎实的基础科学知识、成熟的软件工程能力，以及能够高效协作的人工智能时，他究竟能够创造出怎样的世界？**

这将是我长期探索的问题。

**I want to turn imagination into complex, working systems.**

I want to spend some of the time AI saves me figuring out why a single shaft turns the way it does. I’d like to follow that motion down to the differential equations, through each time step of the solver, all the way to the instructions a processor executes. Then I want to come back the other way and build the machine.

Artificial intelligence is changing what an individual can accomplish. I want to explore problems that once required entire teams, while cultivating the ability to reason independently, exercise technical judgment, and solve difficult problems firsthand.

**How far can one person go with a deep understanding of science, strong engineering skills, and the amplifying power of AI?**

That is the question I intend to spend years exploring.

---

如果有一天你用 Genesis 造出了一台我没想到的机器，能不能先发我一张静止的图？我想猜猜它会怎么动。

*If you ever build a machine in Genesis that I didn’t see coming, send me a still picture first. I’d love to guess how it moves.*
