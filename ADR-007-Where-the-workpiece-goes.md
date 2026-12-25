> [Versión en castellano](ADR-007-Where-the-workpiece-goes-ES)

# ADR-007: The workpiece goes where the descent is cheap

- **Status**: accepted
- **Date**: 2026-12-25

## Context

The pick-and-place cycle needs something to pick, and somewhere to pick it
from. Where is not a question of taste. The `DESCEND` step is a straight line
in Cartesian space, which is resolved through the inverse Jacobian, so the
joint speeds it asks for depend entirely on the configuration the arm is in
when it starts. Put the object somewhere the arm reaches badly and the motion
is unusable even though the planner found it.

Two scalar measures were already on hand, and they disagreed.

| object at | Yoshikawa | condition number |
|---|---|---|
| 0.35 m | 0.028 | 12.05 |
| 0.45 m | 0.053 | 8.42 |
| 0.55 m | 0.080 | 7.35 |
| 0.60 m | 0.093 | 7.52 |
| 0.70 m | 0.114 | 8.57 |

Yoshikawa's measure rises all the way out. The condition number has a minimum
near 0.55 m and climbs again. They cannot both be the criterion.

## Decision

Neither is. Both are scalar summaries of something directional, and the
question here has a direction: straight down. So the cost was computed rather
than approximated, by solving `q̇ = J⁻¹ν` for a descent of five centimetres per
second and taking the fastest joint, as a fraction of the UR5e's limit of 180
degrees per second.

| object at | descending at 5 cm/s costs |
|---|---|
| 0.35 m | 7.1 % of the limit |
| 0.45 m | 4.9 % |
| 0.55 m | 3.7 % |
| 0.60 m | 3.3 % |
| 0.70 m | 2.8 % |

**The workpiece sits 0.60 m in front of the base, on the floor.** Its cost is
within half a point of the cheapest, and it buys something 0.70 m does not:
0.600 m is exactly where the tool already points at the home pose of ADR-005.
The object ends up under the tool the moment the cell finishes starting, so the
approach is nearly a pure descent and the arm stays well short of full stretch.

For contrast, the same descent asked from the configuration Gazebo boots into
has no exact solution, because the Jacobian has lost rank. The least-squares
answer asks for about 136000 radians per second, some forty-three thousand
times the joint limit. That is the gap homing closes.

## Consequences

- The approach node checks the configuration the planner actually chose, by
  reading the manipulability the kinematics node publishes, and refuses to go
  on below the threshold. The measure stops being an observer.
- **A correction to the glossary.** It said the condition number "is the figure
  that predicts a joint-speed blow-up". The table above shows it is not: it
  turns back up past 0.55 m while the real cost keeps falling. Yoshikawa's
  measure happens to order this slice correctly, but that is luck, not a rule.
  Both are proxies; where the direction of travel is known, compute the cost.
- Moving the object means redoing the sweep. The numbers above are for a
  top-down grasp with a bare flange; a gripper moves the tool centre point and
  all of them shift.
