<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/night.webp">
    <img alt="镜微尘 · @bliss-fox，一只耳边别着铅笔的小刺猬在树下写代码" src="./assets/day.webp" width="100%">
  </picture>
</p>

你好，我是 **镜微尘**。我用 C++ 模拟机械运动，用 Python 评测智能体。

### <img src="./assets/pendulum.svg" width="30" height="30" align="center" alt=""> [Genesis](https://github.com/bliss-fox/Genesis) · 物理仿真工作台

**把支点向右移 60 mm，同一块板会往哪边摆？** 在我正在开发的 Genesis 里，你可以画出零件轮廓，设定厚度和密度，拖动支点，按住空格键试摆。工作台用 OCCT 计算质量、质心和转动惯量，用 Project Chrono 模拟绕轴运动。

[![Genesis 试摆示例。金色支点由左向右越过黑白质心标记后，L 形板从顺时针起摆变为逆时针起摆。](./assets/genesis.svg)](https://github.com/bliss-fox/Genesis/blob/main/native/world/README.md#本机观测)

这个**试摆示例**中，金色支点从质心（黑白圆点）左侧移到右侧，重力矩随之反向。图中读数是从静止释放 **20 ms** 后的角速度。

**仿真有多准？** 我把支点固定在左图的位置，模拟约 1 秒，再用独立积分算出的参考轨迹逐帧核对转角。时间步长从 16.667 ms 缩至 0.25 ms 时，最大角度误差从 **9.80° 降至 0.12°**。

[上手试摆](https://github.com/bliss-fox/Genesis/blob/main/apps/world_viewer/README.md#m22) · [复现实验](https://github.com/bliss-fox/Genesis/blob/main/native/world/README.md#m11) · [轨迹测试代码](https://github.com/bliss-fox/Genesis/blob/main/tests/test_world_trajectory.py)

<img src="./assets/replay.svg" width="30" height="30" align="center" alt=""> **[ReplayDelta](https://github.com/bliss-fox/ReplayDelta)** · C++20 事件回放实验

**两次回放，订单簿最后都空了。第一笔成交给了谁？** 同一份文件，按写入顺序读是 A，按记录时间读是 B。我用四笔合成订单复现了这个差异，正在据此设计逐事件比较的方法。<br>
[查看实验输出](https://github.com/bliss-fox/ReplayDelta/blob/main/experiments/cross-check/result.txt) · [复现四组实验](https://github.com/bliss-fox/ReplayDelta/tree/main/experiments) · [40 个仓库的选型手记](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/research.md)

<img src="./assets/trace.svg" width="30" height="30" align="center" alt=""> **[TraceDesk](https://github.com/bliss-fox/TraceDesk)** · AI 研发工作台设计

**两个测试都通过了，跑的是同一版程序吗？** 从 Genesis 的任务取消场景出发，我把 Codex 窗口之间的交接整理成可复用的验收模板，再把迟到的计算结果改写成一道 C++20 推演题。<br>
[试做一次验收](https://github.com/bliss-fox/TraceDesk/blob/main/examples/cancel.md) · [复制模板](https://github.com/bliss-fox/TraceDesk/blob/main/templates/handoff.md) · [展开 C++20 练习](https://github.com/bliss-fox/TraceDesk/blob/main/docs/field-notes.md)

**工程札记**　[从仿真到 AI 协作，两份报告都写着「通过」，我还会追问什么？](https://github.com/bliss-fox/bliss-fox/blob/main/notes/what-did-we-verify.md)

<img src="./assets/lens.svg" width="30" height="30" align="center" alt=""> **[AgentLens](https://github.com/bliss-fox/AgentLens)** · 智能体评测

换了一个版本，智能体在哪一步开始出错？我固定任务、随机种子和工具环境，逐次对比两个版本的调用记录。离线自测用 **6 个任务、10 个种子**，可重放 120 次脚本运行。<br>
[离线自测](https://github.com/bliss-fox/AgentLens#a-offline-evaluator-self-test) · [评测记录](https://github.com/bliss-fox/AgentLens/blob/main/evidence/offline-benchmark.json)

<img src="./assets/branch.svg" width="30" height="30" align="center" alt=""> **[GraphFlow](https://github.com/Roarpeng/GraphFlow)** · [7 个 PR 已合并](https://github.com/Roarpeng/GraphFlow/pulls?q=is%3Apr+author%3Abliss-fox+is%3Amerged)

我为这款开源代码知识图谱工具提交了 4 个缺陷修复和 3 个维护改动，均已合入 [v3.8.0](https://github.com/Roarpeng/GraphFlow/tree/v3.8.0)。以下三项都带有[回归测试](https://github.com/Roarpeng/GraphFlow/tree/v4.0.0/tests)。

- [#73](https://github.com/Roarpeng/GraphFlow/pull/73) **配置保护**　安装器遇到无法解析的配置时备份原件并拒绝覆盖，正常更新时采用原子写入。
- [#67](https://github.com/Roarpeng/GraphFlow/pull/67) **符号重命名**　重命名 `el` 时不再误改 `$el`，也支持中文标识符。
- [#71](https://github.com/Roarpeng/GraphFlow/pull/71) **测试选择**　修正 Git 路径解析，让中文文件名的变更也能匹配到相关测试。
