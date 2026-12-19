[主页](https://github.com/bliss-fox)　/　计算力学　·　[English](after-cutoff.en.md)

# 断电之后，谁还在做功？

给转子施加恒定转矩，转到 0.25 秒时切断驱动。在这个零重力算例中，转子靠已有的动能继续旋转，黏性阻尼让它逐渐慢下来。此时负载还在吸收能量，电机累计输入的功却应该停在断电时的数值。

[Genesis 首轮复核](https://github.com/bliss-fox/Genesis/blob/3a423dab7cf8dca30f224b5a50fd5ddf02499cc9/docs/CURRENT_HANDOFF.md#L22)留下了一条很有意思的反例。断电后的第一帧，输入功率已经是零，累计输入功却又多了约 **11.6 μJ**。另一个四杆算例多了约 **395 μJ**。

我喜欢这道题，因为看一遍运动画面，几乎不可能发现它。拿一张方格纸却能把问题画出来。

## 多出来的三角形

[原来的代码](https://github.com/bliss-fox/Genesis/blob/c198164c9a1ac49f388669d4a2a0f68f91886d0e/native/world/src/dynamics.cpp#L569-L575)用相邻两个采样点的平均功率乘以步长。

```cpp
cum_w_in += 0.5 * (prev_p_in + p_in) * dt;
```

这里有个容易漏掉的约定。断电时刻恰好落在采样点上，[该点记录断电前一侧的转矩](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/dynamics.cpp#L90-L98)。到下一个采样点，转矩已经为零。把这两个点用直线连接，就等于让驱动又花了一整个步长才降到零。

![断电后的一个时间步。旧算法连接两个采样点，额外计算出一块三角形面积。驱动实际在断电后立即归零。](../assets/cutoff-work.svg)

*示意图。纵轴为驱动输入功率，横轴为时间。图中只画了断电后的一个时间步，未使用实测曲线。*

这个三角形的面积就是多算的功。设断电前一瞬间的输入功率为 $P_c$，步长为 $h$，多算的功为 $P_c h / 2$。把步长减半，三角形也会缩小。断电后输入功本该保持不变，这个条件在任意步长下都应该成立。

## 我会怎样检查修复

[分段积分函数](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/world.hpp#L134-L155)只在通电的时间区间内，对角速度做梯形积分，再乘以恒定转矩。整个时间步都在断电之后，新增输入功就直接为零。断点落在步内时，函数用线性插值估计断点的角速度。

有两份输出会用到这段代码，分别是[实时快照](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/dynamics.cpp#L569-L577)和[轨迹汇总](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/trajectory.cpp#L389-L399)。如果两边都调用了同一个函数，同一个错误也可能被算出两次。我的第二把尺子是转角。

在恒定转矩作用下，从通电到切断，输入功可以直接用这段时间的角位移计算，角度取弧度。

$$
W_{\mathrm{in}} = \tau\,\bigl(\theta(t_c)-\theta(0)\bigr)
$$

[回归测试](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m26_headless.py#L655-L697)同时追问三件事。

1. 断电时、下一帧和末帧，累计输入功是否一致？
2. 积分结果能否与恒转矩乘角位移对得上？
3. 转子是否仍在运动？把运动一起冻结，也能让功保持不变。

[修复后的复核记录](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md#L17-L23)覆盖两个算例的主步长和半步长。断电后输入功保持不变，累计输入功与角位移算法的最大差为 **5.92 nJ**。这个数比较的是两种计算方法。文首的两个数描述的是旧版单步多计的功，不能用它们计算改进倍数。

## 这次验证还留下了什么问题？

两个算例的断点都在采样点上。步内插值分支在这轮复核中只做了源码检查。

我还想把断电时刻移到两个采样点之间，固定物理事件发生的时间，改变步长，分别看角速度和输入功怎样收敛。对一个带黏性阻尼的转子，还可以在断点前后分段求解析解。这样才能进一步区分运动求解的误差和能量统计的误差。

[回到主页](https://github.com/bliss-fox)　·　[一个算对的结果，为什么不能显示？](late-result.md)
