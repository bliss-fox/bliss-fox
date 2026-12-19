[Profile](https://github.com/bliss-fox)　/　C++20 and concurrency　·　[中文版](late-result.md)

# When a correct result arrives too late

My favorite assertion in the Genesis double-pendulum test comes after the computation has passed.

```python
assert late_res["applied"] is False
```

The [preceding assertions](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m25_window.py#L323-L331) establish that the computation finished, passed its checks, and belongs to an earlier design. All three facts can hold at once. A verdict about the old part has no place on the new one.

## Let the computation finish

It’s tempting to test stale results by cancelling a job halfway through. If the worker stops promptly, the UI never receives a result. A bug in the receiver can survive every such test.

This [window test](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m25_window.py#L290-L340) waits for `done=True` before releasing the space bar. The computation is complete. The test delays delivery by 1.5 seconds and changes the third part’s thickness from 10 mm to 14 mm in that interval.

| [Recorded event](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.5.md#L27-L28) | What happened | What the UI should show |
| --- | --- | --- |
| 91 | The edit commits and revokes the old run’s permission to update the view. | New geometry, no verdict. |
| 174 | The old run arrives with `completed` and `passed`. | Keep the historical result. Leave the current verdict blank. |
| 305 | A new run on the revised design completes and is accepted. | Show the new result. |

The last row matters. A receiver that rejects every result would pass the first half of the test. Accepting the new result shows that updates still work.

## Two questions about concurrency

**Can the UI safely read a frame the worker has produced?** [`AssemblyTrial`](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/trial.hpp#L93-L143) preallocates an array of frames. A single writer fills it in order and writes each slot once. These are the essential steps for publishing a frame and [reading the count](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/trial.hpp#L183-L198).

```cpp
// Worker
slots.at(next++) = frame;
count.store(next, std::memory_order_release);

// UI
const auto n = count.load(std::memory_order_acquire);
```

When the acquire load observes the worker’s release store, the preceding writes to those slots are visible to the UI. It can read the published prefix. This argument depends on stable storage and on published slots never being overwritten.

Memory usage grows with the number of steps. Switching to a ring buffer would introduce another question. When may the producer safely reuse a slot?

**Does this result still belong to the current design?** A [separate decision at delivery](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/main.cpp#L440-L470) checks the source design, run ID, generation, revocation, and shutdown state. Every byte of an obsolete report can be perfectly visible to the reader.

A stop request to a `std::jthread` can save future work. Once the computation is complete, the [branch that requests a stop](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/apps/world_viewer/main.cpp#L376-L389) doesn’t even run. The receiver still has to decide whether to apply the report.

## One more test

Changing the thickness advances the design revision. A receiver that only checks the revision might pass this test. Remove the edit and start two runs on **the same revision**. Let the second finish first, then deliver the first result.

I’d write down both run IDs and decide which result may update the view before looking at the code. This variant tests whether the receiver can tell two runs of the same design apart.

[Try the variant](https://github.com/bliss-fox/TraceDesk/blob/ee1b0b055b483b4d44412fc419bfcc64a69a3b60/docs/field-notes.md)　·　[Who is doing work after the motor cuts out?](after-cutoff.en.md)
