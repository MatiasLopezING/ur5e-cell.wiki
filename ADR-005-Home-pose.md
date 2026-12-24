> [Versión en castellano](ADR-005-Home-pose-ES)

# ADR-005: The cell homes to a pose chosen by manipulability

- **Status**: accepted
- **Date**: 2026-12-24

## Context

`gz_ros2_control` boots the arm into the configuration written into Universal
Robots' own `ros2_control` description. The log reports it joint by joint:
`shoulder_lift_joint` and `wrist_1_joint` at -1.57 rad, everything else at zero.

Measuring the geometric Jacobian of the UR5e at that configuration gives a
Yoshikawa manipulability of zero and a condition number above 1e8. It is a
singularity, and specifically a wrist singularity: `wrist_2_joint` is axis 5 of
the arm, it sits at zero, and that puts axes 4 and 6 in line.

This costs nothing while the arm is only tracking joint positions, which is all
the trajectory controller asks of it. It is not free afterwards:

- Dragging the interactive marker in RViz solves inverse kinematics from the
  current state, and the problem is ill-conditioned there.
- Any Cartesian motion is driven through the inverse Jacobian. The `APPROACH`
  and `DESCEND` steps of the pick-and-place sequence are exactly that.
- MoveIt Servo is resolved-rate motion control, which is `q̇ = J⁻¹ν` integrated
  step by step. Started from a singularity it asks for unbounded joint speed.

Sampling-based planning in joint space, which is what OMPL does, is not itself
affected. That is why the arm appears to work.

## Decision

The cell defines its own home pose and homes to it, rather than treating the
simulation's boot configuration as a working pose. It was chosen by sweeping
`shoulder_lift`, `elbow` and `wrist_1` in 2.5-degree steps over the region where
the tool points down and the tool centre point sits 25 to 60 cm in front of the
base at a workable height, then taking the configuration with the highest
Yoshikawa measure. 4302 configurations met the geometric constraints.

```
home_pose  = [0.0, -1.2217, 1.4835, -1.6144, -1.5708, 0.0]   rad
           = [0.0,  -70.0,    85.0,    -92.5,   -90.0, 0.0]  degrees
Yoshikawa  = 0.1032        (boot configuration: 0.0)
cond(J)    = 8.69          (boot configuration: > 1e8)
tool       = 0.600 m in front of the base, 0.342 m up, pointing down
```

Vendor files are not patched. Overriding the initial values would mean carrying
a copy of `ur_gz.ros2_control.xacro`, and the initial values belong to the
simulation rather than to the cell. A real cell homes on start-up; so does this
one.

## Consequences

- `cell_kinematics` exists to measure this, and its tests pin both facts: that
  the boot configuration is singular, and that the home pose is not. A future
  change to the bring-up that lands somewhere singular fails the build.
- `singularity_threshold` is set to 0.02, about a fifth of the home pose's
  value. The task layer refuses to start a Cartesian move below it.
- The home pose is for a bare flange. Mounting a gripper moves the tool centre
  point and the measure has to be recomputed against the new tool frame.
- The search covered `shoulder_pan = 0` and `wrist_3 = 0`. Both rotate about an
  axis that leaves the measure unchanged for a symmetric tool, so widening the
  sweep over them would not have found anything better.
