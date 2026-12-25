# ADR-009 — Refusing near a singularity instead of damping through it

*Status: accepted · 2026-12-25 · [Español](ADR-009-Refusing-near-a-singularity-ES)*

## Context

Class 15 of the course lists three standard ways to cope when the Jacobian
cannot be inverted.

Damp the inverse, adding a small constant to the diagonal. This imposes a floor
on the determinant and keeps the arm moving through the singularity, at the
cost of an error in the computed joint velocities that a closed position loop
can absorb.

Use the pseudo-inverse, which returns the least-squares solution when no exact
one exists.

Drop the linearly dependent columns, which locks the corresponding joints and
treats the arm as under-actuated.

This cell implements none of them, and until the audit the repository never
said why. That reads as an omission rather than a decision, which is worse than
either.

## Decision

The cell measures its own manipulability and **refuses** to begin a
straight-line motion when the Yoshikawa index is below a configured floor. It
does not damp, it does not fall back to least squares, and it does not lock
joints.

A refusal is reported with the reason and the measured numbers, and the arm
does not move.

## Why

**A damped solution still moves the tool, just not where it was told.** That is
the whole point of damping, and it is the right trade in a task whose path must
continue through a singularity, a continuous weld seam being the classic case.
This cell's tasks are not like that. It descends onto a part, closes on it and
lifts it. A quiet positional error while carrying a part over a workpiece is a
worse outcome than a stop, because nothing downstream notices it.

**The cost here is not marginal, it is four orders of magnitude.** From the
boot configuration a 5 cm/s descent has no exact solution at all, and the
least-squares answer asks for about 136000 rad/s, roughly forty thousand times
the joint limit. There is nothing to rescue there. From the home pose the same
descent costs about 3 % of the fastest joint's limit. The cell is either in a
configuration where the motion is cheap or in one where it is impossible, and
very little of its working range lies in between.

**We do not own the loop that would be damped.** The straight line is solved by
MoveIt's Cartesian path service, waypoint by waypoint, through whichever
kinematics plugin is configured. Damping it would mean replacing the solver,
not adding a term. Refusing is something this cell can do honestly at its own
level.

**A refusal is recoverable and silent failure is not.** The cell knows a pose
that is well conditioned, because ADR-005 chose one and measured it. When a
motion is refused, homing and retrying is a real remedy. Nothing equivalent
exists for a trajectory that executed with an unnoticed error.

## Consequences

The cell cannot execute a motion that requires passing through or very near a
singularity. It will stop and say so. For a pick-and-place cell that is the
intended behaviour, and for a task that genuinely needs to traverse one, this
decision would have to be revisited and damping added.

The floor is a configured number rather than a derived one. It is currently set
well below the values measured anywhere in the working region and well above
zero, which makes it a guard against the degenerate case rather than a tuned
threshold. If the cell's working region ever extends towards the edge of the
workspace, the floor will need measuring rather than guessing.

The gate depends on the manipulability node publishing. When nothing is
publishing, the motion nodes warn and proceed, which is deliberate so that the
cell remains usable without the measurement, but it means the guard is only as
present as the node is.
