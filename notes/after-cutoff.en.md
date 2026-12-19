[Profile](https://github.com/bliss-fox)　/　Computational mechanics　·　[中文版](after-cutoff.md)

# Who is doing work after the motor cuts out?

Drive a rotor at constant torque, then cut power at 0.25 seconds. In this zero-gravity case, the rotor coasts on its stored kinetic energy and viscous damping slows it down. The load keeps absorbing energy. The motor’s cumulative work should stay exactly where it was at cutoff.

The [first Genesis review](https://github.com/bliss-fox/Genesis/blob/3a423dab7cf8dca30f224b5a50fd5ddf02499cc9/docs/CURRENT_HANDOFF.md#L22) caught a curious discrepancy. On the first frame after cutoff, input power read zero, yet the motor had apparently supplied another **11.6 μJ**. A four-bar mechanism gained about **395 μJ** of spurious input work in the same way.

What I like about this bug is that you could watch the mechanism move all day and miss it. You can draw it on graph paper in seconds.

## The extra triangle

The [original calculation](https://github.com/bliss-fox/Genesis/blob/c198164c9a1ac49f388669d4a2a0f68f91886d0e/native/world/src/dynamics.cpp#L569-L575) averaged the two sampled powers and multiplied by the time step.

```cpp
cum_w_in += 0.5 * (prev_p_in + p_in) * dt;
```

One sampling convention matters. The cutoff fell exactly on a sample, and [that sample retained the torque just before cutoff](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/dynamics.cpp#L90-L98). By the next sample, torque was zero. Joining the two points with a straight line gives the drive an extra time step to ramp down.

![Over the first interval after cutoff, a straight line between samples adds a triangular area. Actual drive power drops to zero immediately.](../assets/cutoff-work.svg)

*Illustration of one time step after cutoff. The axes show drive power and time. The lines illustrate the integration rule.*

The area of that triangle is the extra work. For power $P_c$ just before cutoff and step size $h$, the error is $P_c h / 2$. Halving the step shrinks the triangle. The stronger condition holds at any step size. Once power is off, the drive contributes no further work.

## How I would check the fix

The [piecewise integrator](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/world.hpp#L134-L155) integrates angular velocity over the powered portion of the interval and multiplies by the constant torque. A step entirely after cutoff contributes zero. For a cutoff inside a step, the function estimates angular velocity at the boundary by linear interpolation.

Both [live snapshots](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/dynamics.cpp#L569-L577) and the [trajectory summary](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/native/world/src/trajectory.cpp#L389-L399) call that function. They could agree down to the last digit and share the same error. I want a second check based on angle.

For constant torque, the work delivered up to cutoff follows directly from the angular displacement in radians.

$$
W_{\mathrm{in}} = \tau\,\bigl(\theta(t_c)-\theta(0)\bigr)
$$

The [regression test](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/tests/test_m26_headless.py#L655-L697) asks three questions together.

1. Is cumulative input work the same at cutoff, one frame later, and at the end?
2. Does the integral agree with torque times angular displacement?
3. Does the shaft keep turning? Freezing the entire simulation would also keep work constant.

The [follow-up review](https://github.com/bliss-fox/Genesis/blob/89fff2737fff169c8b4dbd5e3be4855c938daabe/docs/reviews/M2.6.md#L17-L23) covered both mechanisms at the original and halved step sizes. Input work stayed constant after cutoff. The largest discrepancy between the two ways of computing cumulative work was **5.92 nJ**. The earlier figures measured excess work in a single step of the old implementation. Dividing those numbers would give a misleading improvement factor.

## The case still open

Both cutoffs landed on sample boundaries. The review covered the interpolation branch by source inspection alone.

I’d like to place the cutoff between samples, hold its physical time fixed, and vary the step size. A rotor with viscous damping also admits a piecewise analytical solution. Comparing angular velocity and work separately would help distinguish motion error from errors in the energy accounting.

[Back to profile](https://github.com/bliss-fox)　·　[When a correct result arrives too late](late-result.en.md)
