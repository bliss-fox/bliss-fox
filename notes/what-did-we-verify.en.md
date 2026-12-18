[中文原文](what-did-we-verify.md) · [GitHub profile](https://github.com/bliss-fox)

# Both Reports Say “Pass.” What Did We Actually Verify?

Two simulated trajectories can meet in the last frame. Two order books can end up empty after matching different buyers. And a reviewer can have two green test reports in hand and still lack evidence for the build under review.

I ran into versions of this problem in [Genesis](https://github.com/bliss-fox/Genesis), [ReplayDelta](https://github.com/bliss-fox/ReplayDelta), and [TraceDesk](https://github.com/bliss-fox/TraceDesk). Each example gave me a question to ask of the next one.

## Which frame should I check?

Release a plate from rest and let it swing about a fixed pivot. Suppose the simulated motion runs slightly ahead of the reference. At the instant the two angle curves cross, the error is close to zero. A check at that frame alone misses everything that happened on the way there.

In the [Genesis trajectory experiment](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/native/world/README.md), I recorded the angle at each sample and compared it with a reference solution computed by an independent integrator. Over roughly one second of motion, a time step of **0.25 ms** gave a peak angular error of **0.12°**. To interpret that number, I need the initial conditions, units, time step, and observation window.

Could I build an example small enough to work through on paper, where the runs diverge and then agree again?

## Four orders and an empty book

A and B are buy orders. S1 and S2 are sell orders. Each order has a quantity of 10 and a price of 100. The first buy order to arrive takes priority. I wrote all four to a single archive, deliberately giving A, the first order in the file, a later timestamp than B.

| Observation | File order | Log time order |
| --- | --- | --- |
| First input | A | B |
| Total bid quantity after two inputs | 20 | 20 |
| Buyer matched with S1 | A | B |
| Buyer matched with S2 | B | A |
| Outstanding quantity at the end | 0 | 0 |

The [C++20 experiment output](https://github.com/bliss-fox/ReplayDelta/blob/main/experiments/cross-check/result.txt) invites two tempting conclusions.

- **“Both books ended empty, so the runs were equivalent.”** That misses both trades.
- **“The trades differed, so the matching engine is broken.”** That misses the very first input.

Now consider a **hypothetical fault**. Both runs receive exactly the same inputs, but one restores a snapshot with A and B in reverse order. We would see the same two trade sequences and empty books as in the table. I would run that candidate build again from the beginning, skipping the snapshot. Together with the recorded inputs, this control helps narrow the search to the reader, the matcher, or the restore path.

That distinction shapes the [ReplayDelta design](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/engineering-notes.md). Before proposing a cause, a report should show what each run consumed, the order of its outputs, and any gaps in the trace. Existing libraries can handle file I/O and queues. The application still has to define what counts as the same operation and which differences violate its rules.

## Which build did the agent test?

The [Genesis tests](https://github.com/bliss-fox/Genesis/blob/384051188b19a75cca901aeb5f90d4a6f56ba36e/tests/test_m22_ai_lifecycle.py) check cancellation while a job is queued and cancellation while it is running. For the second case, the test must observe the job start and measure how long it takes to acknowledge a stop request.

I used those cases to write a [manual review exercise for TraceDesk](https://github.com/bliss-fox/TraceDesk/blob/main/examples/cancel.md). Suppose build G18 passed the queued case, but the only passing result for the running case came from G17. The next Codex session needs the G18 artifact and a way to run the missing check. Even a full transcript of the previous session can’t tell us how G18 behaves when we cancel a running job.

Here is the shortest handoff I would trust.

> **Expected behavior** — Canceling a running comparison preserves the last valid result.<br>
> **Observed** — On this build, only cancellation while queued has complete evidence.<br>
> **Still to check** — Wait for the job to start, request cancellation, then drain the result queue.<br>
> **Reason to reject** — A result queued before the worker stopped still overwrites the UI afterward.

Those four lines give the reviewer a specific failure to look for. The [handoff template](https://github.com/bliss-fox/TraceDesk/blob/main/templates/handoff.md) has room for the exact artifact, inputs, and observations.

## Turn the same failure into a C++20 exercise

When an AI assistant hands me a complete patch, I can follow every line and still miss the assumption that makes it work. I like to hide the patch and change one condition.

**Two successive jobs run against the same design revision. The first result arrives late. Is checking the revision enough?**

Sketch the sequence on paper. The first job queues its result, the user cancels and starts a new job, then the UI receives the old result. Which of those events can `std::stop_token` influence? Now deliver the new result twice. Does the same acceptance rule still work? [Walk through the cases and compare answers](https://github.com/bliss-fox/TraceDesk/blob/main/docs/field-notes.md).

A test report can be accurate for the previous build. A queued message can hold the correct answer for the previous job. The critical check comes when someone tries to use either one to update the current state.

---

Genesis publishes simulation experiments. ReplayDelta currently includes four standalone experiments and an engine design. TraceDesk provides design notes, templates, and exercises. Automated integration across the three projects remains a proposal.
