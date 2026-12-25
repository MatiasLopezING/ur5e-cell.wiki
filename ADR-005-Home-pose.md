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

## Amendment, 2026-12-25

Three statements above are incomplete or unexplained. They are corrected here
rather than edited in place, because this file is a record of a decision and
the decision itself still stands.

**The boot configuration is not only a wrist singularity.** The text says
specifically a wrist singularity, on the grounds that `wrist_2_joint` is axis 5
and sits at zero, which is the course's condition for one. That is true. It is
also, at the same time, an elbow singularity, since `elbow_joint` is zero and
the arm is straight, which is the course's condition for that.

Measured on the exact pose, four of the six joint axes are mutually parallel
and the remaining two are parallel to each other, so six joints span two
directions:

```
axis 1: [0, 0, 1]      axis 4: [0, -1, 0]
axis 2: [0, -1, 0]     axis 5: [0, 0, 1]
axis 3: [0, -1, 0]     axis 6: [0, -1, 0]
```

The Jacobian's rank there is **3 of 6**. Three degrees of freedom are lost, not
one. For comparison, the wrist singularity alone costs rank 5 and the elbow
singularity alone costs rank 4.

**The condition number of 2.1e11 was recorded without explanation.** A true
singularity has an infinite condition number, so a large finite one needs
accounting for. The reason is in the stock description rather than in the
measurement. `ur_gz.ros2_control.xacro` sets the initial positions to `-1.57`,
which is pi/2 rounded to two decimals. The difference is 0.0008 rad, or
**0.0456 degrees**. The robot does not boot in the singularity; it boots a
twentieth of a degree away from it. That is close enough for the determinant to
vanish to five places and far enough for the condition number to stay finite.

**The tool pose omits 133 mm.** The line reading `0.600 m in front of the base,
0.342 m up` is right about both numbers and silent about the third. The tool is
also **0.133 m to the side**, which is exactly `d4` in the UR5e's DH table, the
wrist offset.

This is a property of the robot and not a fault in the pose. A UR5e with
`shoulder_pan_joint` at zero cannot place its tool on the base's own plane. The
workpiece sits at y equal to zero, so every approach has included a lateral
move that this document never mentioned.

The pose itself, its manipulability of 0.10321 and its condition number of
8.69, are unchanged and still measured correctly.
