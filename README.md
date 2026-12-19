<p>
  <img src="./assets/orbits.png" width="100%" alt="青金曲线绕成相互交叠的环面 / Interwoven teal and gold curves on a dark background">
</p>

# 一个人能够创造怎样的世界？

*What worlds can one person create?*

我在南京大学攻读软件工程硕士学位。我对人工智能最感兴趣的地方，是它正在改变一个人能够独立探索和创造的边界。

如果我随时可以和 AI 讨论数学、推导物理模型、读懂陌生的代码、设计复杂系统，那么我的想象力与现实之间还隔着多远？

我想亲自探索这个问题。

**我向往这样的创造自由——当一个足够有趣的想法出现时，有能力亲手将它变成现实。**

I’m a master’s student in Software Engineering at Nanjing University. What fascinates me about AI is how it changes what one person can explore and build.

If I can turn to AI at any hour to work through the math, derive a physical model, explore an unfamiliar codebase or design a complex system, how much distance is left between what I imagine and what I can make? I want to find out for myself.

**I want the freedom to create. When an idea captures my imagination, I want to be able to bring it to life with my own hands.**

[工程哲学 / Philosophy](#philosophy)　·　[实践 / Projects](#projects)　·　[札记 / Notes](#notes)　·　[开源 / Open source](#open-source)　·　[愿景 / Vision](#vision)

<a id="philosophy"></a>

## AI 时代的超级个体 · The AI-augmented individual

我把「超级个体」当作一个值得亲自做的长期实验。有些工程，我原以为要学上几年才敢动手。有了 AI，今天就可以开始。可几年以后，那些借来的能力，有多少会变成我自己的知识、直觉与判断力？

我用 Codex 读源码、比较方案、实现功能。关掉对话窗口，代码会留在 Git 里。**至于我学到了多少，我更愿意换一道题来试。**

My work with AI is a long-term experiment in what one person can do. I can start projects today that I once thought would take years of study to attempt. What happens to me over those years? How much of the expertise I borrow will become knowledge, intuition and judgment of my own?

I use Codex to read source code, weigh alternatives and write software. When I close the chat, Git keeps the code. **To find out what I’ve kept, I change the problem.**

## 让问题带我跨越学科 · Following a question across disciplines

**我希望由问题决定我需要学习什么，而不让已有的专业背景决定我能够提出什么问题。**

写两篇工程札记时，我发现自己在两个领域里问了同一个问题。**条件变了，什么必须立刻停下，什么还可以继续？**

[电机断电](notes/after-cutoff.md)，转子可以靠已有的动能继续转，电机输入的功却不能再增加。[设计图改了](notes/late-result.md)，后台可以算完旧任务，结果却不能再写回新设计。

在力学里，我得算清每一份能量的去向。在 C++20 里，我得分清一份结果什么时候可以安全读取，什么时候仍有资格显示。一个学科教会我的提问方式，成了我走进另一个学科的起点。

**I want my questions to guide what I learn, and I want to be free to ask questions well beyond my training.**

Writing two field notes, I found myself asking the same question twice. **When the conditions change, what has to stop immediately? What can carry on?**

[Cut power to a motor](notes/after-cutoff.en.md) and the rotor can keep spinning on stored energy. The motor’s cumulative work must stop increasing. [Edit a design](notes/late-result.en.md) and a worker thread can finish the old calculation. Its result has lost the right to update the new design.

In mechanics, I have to account for where the energy goes. In C++20, I have to distinguish a result that’s safe to read from one that still belongs on screen. A question I learned to ask in one field gives me a way into another.

<a id="projects"></a>

## 工程创造力 · Ideas in practice

我希望自己能够保留科学家的好奇心、工程师的严谨，以及创造者对未知事物的想象力。我喜欢做工程。只要把一个想法做出来，现实就有机会反驳我。

I want to keep a scientist’s curiosity, an engineer’s rigor and an inventor’s imagination. I love engineering because every time I build something, I give reality a chance to prove me wrong.

### [Genesis](https://github.com/bliss-fox/Genesis)　创造复杂系统 · Building complex systems

我和 AI 一起用 C++20 搭建一个可以亲手造机器的物理世界。我给自己留了一道[考题](https://github.com/bliss-fox/Genesis/blob/main/docs/PROJECT_VISION.md)。等引擎定版，关掉 AI，移走样机，我能否从空白工作台造出一台源码里找不到、又能[带载做功](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md)的机器？

With AI as a coding partner, I’m building a physics sandbox in C++20. [My test](https://github.com/bliss-fox/Genesis/blob/main/docs/PROJECT_VISION.md) comes after I freeze the engine. With AI off and the examples gone, can I invent a machine the code never anticipated and [make it work under load](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md)?

### [ReplayDelta](https://github.com/bliss-fox/ReplayDelta)　理解复杂系统 · Understanding complex systems

[四笔订单，两次回放](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/result.txt)。订单簿最后都空了，第一笔成交的买家却换了人。我想从数百万条事件里找到两次运行最早的分歧，把它缩成[几行能用纸笔复核的记录](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/probe.cpp#L70-L121)。

[Four orders, two replays](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/result.txt). Both books end empty, yet the first buyer changes. I want to find the first divergence in millions of events and reduce it to [a case someone else can check by hand](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/probe.cpp#L70-L121).

### [TraceDesk](https://github.com/bliss-fox/TraceDesk)　积累工程判断力 · Developing engineering judgment

几个月后重读一段和 AI 一起写的代码，我还能解释当初为什么这样选吗？我从[让离线原型记住一条反证](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/client.test.mts#L17-L55)开始，想把[做出判断的过程](https://github.com/bliss-fox/TraceDesk/blob/main/docs/product-form.md)也留给未来的自己。

Months after working on a piece of code with AI, could I still explain why I chose that design? I started by [teaching an offline prototype to retain conflicting evidence](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/client.test.mts#L17-L55). I want my future self to be able to [reconstruct the decision](https://github.com/bliss-fox/TraceDesk/blob/main/docs/product-form.md).

<a id="notes"></a>

## 工程札记 · Field notes

| 中文 | English |
| :--- | :--- |
| [断电之后，谁还在做功？](notes/after-cutoff.md)<br>计算力学 · 分段积分与能量核算 | [Who is doing work after the motor cuts out?](notes/after-cutoff.en.md)<br>Mechanics · Piecewise integration and energy balance |
| [一个算对的结果，为什么不能显示？](notes/late-result.md)<br>C++20 · 内存可见性与过期结果 | [When a correct result arrives too late](notes/late-result.en.md)<br>C++20 · Memory visibility and stale results |
| [两份报告都写着「通过」，我还会追问什么？](notes/what-did-we-verify.md)<br>系统验证 · 轨迹、终态与反例 | [Both reports say “pass.” What did we verify?](notes/what-did-we-verify.en.md)<br>Verification · Traces, final states, and counterexamples |
| [多速率仿真中的控制时序与回归验证](notes/control-timing.md)<br>系统设计推演 · 采样与执行延迟 | [Verifying control timing in a multirate simulation](notes/control-timing.en.md)<br>Design study · Sampling and actuation delay |

<details>
<summary>实验记录与源码 · Experiments and source</summary>

- **[Genesis](https://github.com/bliss-fox/Genesis/blob/main/docs/ARCHITECTURE.md#genesis-release)**　[只改验收条件，轨迹会变吗？ / Does changing the goal change the trajectory?](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/tests/m26_contract.cpp#L657-L681)　[断言 / Assertions](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m26_headless.py#L637-L652)
- **[ReplayDelta](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)**　[哪一条输入先变了？ / Which input changed first?](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/result.txt)　[C++20](https://github.com/bliss-fox/ReplayDelta/blob/ca8d5f6bd324b22e748387eb1413e0cad1f8555b/experiments/cross-check/probe.cpp#L70-L121)
- **[TraceDesk](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/monitor.mts#L68-L126)**　[回退清单后，还能找到那次失败吗？ / Does a failure survive a rollback?](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/examples/client/client.test.mts#L17-L55)
- **[AgentLens](https://github.com/bliss-fox/AgentLens)**　[评测器能复现自己的结果吗？ / Can the evaluator reproduce its own results?](https://github.com/bliss-fox/AgentLens/blob/c432c3e93e4412e7f196f08ed91767eedcc66e39/evidence/offline-benchmark.json#L193-L221)

</details>

<a id="open-source"></a>

## 开源与协作 · Open source

**[GraphFlow](https://github.com/Roarpeng/GraphFlow)　[7 个已合并的贡献 / 7 merged pull requests](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged)**

改了 `中文模块.ts`，工具却告诉你没有测试受到影响。Git 输出中的转义路径没能匹配源码索引。我在 [#71](https://github.com/Roarpeng/GraphFlow/pull/71) 中改用 `git status --porcelain -z` 读取路径，并在临时仓库里分别测试了文件修改与重命名。

Editing `中文模块.ts` could silently select zero tests because Git’s escaped path no longer matched the source index. In [#71](https://github.com/Roarpeng/GraphFlow/pull/71), I switched to NUL-delimited paths and added [regression tests](https://github.com/Roarpeng/GraphFlow/blob/de4aa5e8ce68e7253c3b2a70ca846e0e91c7fe04/tests/dehydrator-changed-paths.test.ts#L60-L97) for edits and renames in a temporary repository.

[Unicode 标识符重命名 / Unicode-aware renaming](https://github.com/Roarpeng/GraphFlow/pull/67) · [配置文件原子写入 / Atomic config writes](https://github.com/Roarpeng/GraphFlow/pull/73)

<a id="vision"></a>

## 创造自由 · The freedom to create

我生活在一个非常幸运的时代。

人类正在将过去分散于无数专业领域中的知识与智慧，转化为一个普通人随时可以调用的能力。

我常常在想，如果一个人拥有足够的好奇心，愿意长期学习数学、自然科学与计算机科学，又能够与人工智能深度协作，那么他一生能够探索多少领域，理解多少复杂的事物，创造多少曾经超出自己想象的东西？

我希望能够在不同学科之间自由穿行，从基本原理出发，理解世界如何运行，再通过工程实践，将自己的想象变成现实。

我希望每一次创造，都能够让我成为一个更有能力的创造者。

**也许有一天，我能够独立完成今天的自己甚至不敢设想的工程。**

**而我更期待的是，那时的我，又会产生怎样的想象力。**

---

I feel lucky to be alive at a time like this.

Through AI, the knowledge and wisdom that generations have built up across countless disciplines are coming within reach of anyone with a question.

I often wonder how much ground one person could cover in a lifetime. If I stay curious, spend years studying mathematics, the natural sciences and computer science, and learn to work closely with AI, how much of the world could I come to understand? What might I build that lies beyond my imagination today?

I want to move freely between disciplines, reason from first principles about how the world works, and use engineering to make the things I imagine real.

I hope that everything I make leaves me a little more capable of making the next thing.

**Perhaps one day I’ll be able to build something on my own that I wouldn’t even dare imagine today.**

**What I look forward to most is discovering what I’ll be able to imagine then.**
