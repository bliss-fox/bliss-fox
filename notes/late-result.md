[主页](https://github.com/bliss-fox)　/　C++20 与并发　·　[English](late-result.en.md)

# 一个算对的结果，为什么不能显示？

我在 Genesis 的双摆测试里最喜欢的一行断言，出现在计算通过之后。

```python
assert late_res["applied"] is False
```

[前两行断言](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m25_window.py#L323-L331)刚刚确认这次计算顺利完成、通过检查，而且结果来自上一版设计。这三件事可以同时为真。上一版的物理结论，不能贴在下一版的零件上。

## 先让它算完

想测试旧结果会不会误写，最容易想到的做法是算到一半就取消。可要是后台线程及时停下，根本没有结果送达，接收端的漏洞就能一直藏下去。

这个[实窗测试](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m25_window.py#L290-L340)特意等到 `done=True` 才松开空格。计算已经完成，界面把结果的交付推迟 1.5 秒。趁这个间隔，将第三个零件的厚度从 10 mm 改到 14 mm。

| [记录中的事件](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.5.md#L27-L28) | 发生了什么 | 界面该显示什么 |
| --- | --- | --- |
| 91 | 修改正式生效，撤销旧试算的写回资格 | 新几何，评价留空 |
| 174 | 旧计算交付，状态为 `completed`，评价为 `passed` | 旧记录保留，当前评价仍留空 |
| 305 | 新修订重新计算，结果获准写回 | 展示新结果 |

最后一行很重要。拒绝所有结果也能通过前半段测试。只有新结果成功写回，才能证明界面没有失去更新能力。

## 两个不同的并发问题

**后台写好的帧，界面能安全读取吗？** [`AssemblyTrial`](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/trial.hpp#L93-L143) 预先分配帧数组，一个写入者按顺序填充，每个槽位只写一次。下面摘出[发布与读取](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/trial.hpp#L183-L198)的关键操作。

```cpp
// Worker
slots.at(next++) = frame;
count.store(next, std::memory_order_release);

// UI
const auto n = count.load(std::memory_order_acquire);
```

当界面以 acquire 读到工作线程以 release 发布的计数时，发布之前对这些槽位的写入对界面可见。读者可以取已发布的前缀。这个推理依赖于数组不会在读取期间扩容，已发布的槽位也不会被下一帧覆盖。

代价是存储量随步数增长。换成循环缓冲区以后，写入者还得知道一个槽位什么时候可以安全复用。

**读到的结果，还属于当前作品吗？** 这里要看另一段代码。界面在[采纳最终报告](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/main.cpp#L440-L470)时核对来源设计、运行编号、代次、撤销与关闭状态。即使一份旧报告的每个字节都清晰可见，它也可能早已失效。

`std::jthread` 的停止请求能减少后续工作。对已经完成的计算，[发出停止请求的分支](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/main.cpp#L376-L389)甚至不会执行。真正决定这份报告去向的，是接收时那次检查。

## 下一道题

这次修改了零件厚度，所以只比较设计修订号，也可能通过这个用例。把修改动作拿掉，在**同一修订**上连续发起两次计算，第二次先交付，第一次随后送达。

我会先在纸上写下两份报告的运行编号和各自应有的写回资格，再看代码。这个变体能检验，接收者究竟认得哪一次计算。

[试着推演这个变体](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/docs/field-notes.md)　·　[断电之后，谁还在做功？](after-cutoff.md)
