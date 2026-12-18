[Profile](https://github.com/bliss-fox)　·　[中文版](control-timing.md)

# Verifying control timing in a multirate simulation

**Architecture study** · This example illustrates the proposed integration of Genesis, ReplayDelta, and TraceDesk. The timing parameters and failure scenario are hypothetical.

Consider a scheduler refactor that changes when an actuator switches torque. The mechanical model, controller, and external commands stay fixed. The actuator now switches one physics step early. At the next control scan, both versions may report the same operating mode, even though the load has already absorbed a different amount of energy.

A reviewer needs two independent answers. Did the command take effect on schedule? Did the mechanism meet its physical requirements?

## 01　Genesis defines the timing contract

Take a **0.25 ms** physics step and a **4 ms** PLC scan period. Each scan spans 16 physics steps. Represent scheduling decisions with integer step indices. Assume scan k starts at step 16k and the actuator has a one-step delay.

| Step | Required action | Evidence |
| --- | --- | --- |
| 16k | Latch inputs from committed state and issue a new command | Sample ID, controller state digest, command ID |
| 16k → 16k + 1 | Advance one step with the previous torque | Applied torque and shaft displacement |
| 16k + 1 | Apply the new command | Command ID and actual activation step |
| 16k + 16 | Begin the next scan | Next timestamped observations |

Sampling, command issuance, and actuation each get their own timestamp. Rendering reads committed snapshots. Two controllers can issue identical commands and still drive the mechanism differently if the actuators switch at different times.

## 02　ReplayDelta separates timing from physical consequences

Hold the design revision, initial state, external excitation, load, and clock policy fixed. Repeat each build independently to check reproducibility before aligning runs across builds.

**Compare discrete events exactly.** Match commands by control loop, scan index, and command ID. Compare the activation step as a field. If the activation time were part of the matching key, one early command could appear as two unrelated events, one missing and one new.

**Compare continuous state in physical units.** Check joint angles, angular velocities, and constraint residuals at common physical times. Assign units and absolute and relative tolerances to each quantity. Report gaps in observation coverage. Replaying every sensor reading from the baseline can help isolate controller logic, but in a closed-loop test it would suppress the feedback caused by the altered motion.

### Check the work and energy balance independently

Consider a mechanism with ideal joints. The drive shaft supplies all external work, mechanical energy includes gravitational potential energy, and a linear rotary damper represents the only dissipative load. Let $\tau_d$ and $\omega_d$ denote drive torque and speed, $\omega_L$ the load shaft speed, and $b>0$ the damping coefficient.

$$
r_E(T)=\int_0^T \tau_d(t)\,\omega_d(t)\,dt
-\int_0^T b\,\omega_L(t)^2\,dt
-\bigl[E_{\mathrm{mech}}(T)-E_{\mathrm{mech}}(0)\bigr]
$$

The first integral uses the torque actually applied. The second gives work absorbed by the load. Review the activation step, delivered work, and energy residual against separate criteria. **An early command can still satisfy the energy balance.** Small residuals in both builds leave the timing violation intact. Equally, correct timing alone says little about integration error.

## 03　TraceDesk turns the discrepancy into a regression case

Each criterion points to an artifact digest, model revision, input manifest, numerical settings, and raw traces. Implementation and independent review start from the same case with separate assignments.

| Observation | Review decision |
| --- | --- |
| Initial state or external commands differ | Record the changed conditions and suspend attribution to the build |
| Activation is early and the energy residual is within budget | Keep the timing failure and inspect the command buffer and scheduler |
| Timing agrees but delivered work misses the target | Check applied torque, the load model, and convergence under step refinement |
| The activation record is absent | Mark the criterion unverified and instrument the actuator |

Trace reduction must preserve the history that triggered the command, the scan boundary, and the delay setting. Resume near the failure only if a checkpoint restores the solver, controller, and pending commands together. Otherwise, replay from the shared initial state. After a fix, an independent reviewer reruns the reduced case, the original closed-loop scenario, and neighboring cases with valid timing.

The resulting regression case records where the traces first diverge and which physical consequences the observations actually establish.

---

[Genesis world engine](https://github.com/bliss-fox/Genesis/blob/main/docs/WORLD_ENGINE.md)　·　[ReplayDelta design](https://github.com/bliss-fox/ReplayDelta/blob/main/docs/design.md)　·　[TraceDesk design](https://github.com/bliss-fox/TraceDesk/blob/main/docs/design.md)
