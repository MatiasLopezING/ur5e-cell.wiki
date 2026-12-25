# ADR-008 — A gripper the cell can actually close

*Status: accepted · 2026-12-25 · [Español](ADR-008-The-gripper-ES)*

## Context

Everything up to here moved an arm with nothing on the end of it. The cell
could plan around a workpiece, stop above it and descend onto it in a straight
line, but it could not pick anything up, because there was nothing to pick it
up with. A gripper is what turns a motion demonstration into a cell.

The gripper has to do two things that are easy to state and not easy to get: it
has to hold a part against gravity in simulation, and it has to be commanded
through an interface that MoveIt already speaks, so that giving MoveIt the end
effector later costs nothing.

## Decision

A parallel-jaw gripper of our own, in xacro, with two prismatic fingers. One
finger is commanded; the other is a URDF `mimic` of it. It is driven by
`position_controllers/GripperActionController`, which speaks
`control_msgs/action/GripperCommand`.

A finger's joint value is its half-opening in metres, measured from the centre
line **to the gripping face**. The aperture is twice it. Holding a 50 mm cube
is therefore commanded as `0.025`, and squeezing it as slightly less.

`allow_stalling` is on.

## Why not a Robotiq 2F-85

It was the obvious choice and it is the wrong one here, for two independent
reasons.

`ros2_robotiq_gripper` has no Jazzy release at all, only source.

More fundamentally, the 2F-85's jaws are driven by a four-bar linkage, which is
a closed kinematic chain. `ros2_control` supports serial chains plus mimic
joints and nothing else, so the linkage has to be approximated whatever one
does. Those approximations are exactly what make the 2F-85 notorious in
simulation, where the jaws jitter, pass through parts, or hold nothing.

A prismatic parallel jaw is the honest simulation of a gripper rather than a
poor imitation of a specific one, and it is also what a large share of real
industrial grippers are.

## Why one commanded joint and one follower

This was not a preference. Both gripper controllers that ship in
`ros2_controllers`, `position_controllers/GripperActionController` and
`parallel_gripper_controller`'s, declare `joint` as a single string, not an
array. One controller drives one joint. A symmetric two-finger gripper
therefore has to be a leader and a follower, which is what `<mimic>` is for.
The follower carries state interfaces and no command interface, as
`ros2_control` requires of a mimic joint.

## The risk this took, and how it was settled

Mimic constraints in Gazebo are supported only by bullet-featherstone. DART,
which is Harmonic's default engine, cannot apply the reaction forces in both
directions and refuses to create the constraint, printing an error when it
tries. One maintainer of `gz_ros2_control` states that the plugin handles mimic
joints itself and the engine's error can therefore be ignored, but the
discussion never confirms it for this combination of versions.

So it was measured rather than assumed. On Jazzy, Harmonic and DART, with the
gripper commanded to a half-opening of 0.010:

```
left_finger_joint:  0.0100
right_finger_joint: 0.0100
difference: 0.00 mm
```

The follower tracks the leader exactly. `gz_ros2_control` drives it at the
plugin level, the physics engine's own mimic constraint is not needed, and the
engine does not have to be changed. The fallback to bullet-featherstone stays
documented here in case a future version moves the handling into the engine.

## Why allow_stalling is on

It is the parameter that makes grasping work at all, and it is not obvious.

A gripper closing on a part never reaches the position it was commanded to:
the part stops it short. With `allow_stalling` off, the action waits for a
position that can never arrive and then reports failure on a grasp that
actually succeeded. With it on, the controller watches the finger's velocity,
and once the finger has been below `stall_velocity_threshold` for
`stall_timeout` it reports success.

A stall is not a fault in a gripper. It is the evidence that something is being
held.

## Consequences

**The point that motions aim at moves.** Every motion in this cell so far was
planned to `tool0`, which was reasonable while there was no tool. With a
gripper the point that matters is `grasp_link`, the frame between the jaws,
60 mm beyond the flange. The approach and the descent have to be re-aimed, and
once they are, the descent goes to the **centre** of the workpiece rather than
its top face, because the centre is where a parallel jaw grips.

**The cell no longer boots in a singularity.** Writing our own top-level
description made the arm's `initial_positions` ours to set. The stock value in
`ur_gz.ros2_control.xacro` puts `wrist_2_joint` at zero, which aligns the axes
of joints 4 and 6 — the wrist singularity measured in ADR-005 at a Yoshikawa
index of 0.00000 and a condition number of 2.1e11. The cell now starts at the
pose ADR-005 chose. The diagnosis was worth making; booting into it every time
was not.

**Planning is not safe against this description yet.** The gripper adds links
that the stock MoveIt configuration has never heard of, so MoveIt would plan
the fingers straight through the workpiece. The cell needs its own SRDF before
the new description is used for planning. Until then `sim_gazebo.launch.py` and
`moveit.launch.py` keep using the stock arm.

## A trap worth recording

The first launch of the new description failed with a message about
`robot_description` not being parseable as YAML, with nothing to suggest where
to look.

The cause was a colon followed by a space inside an XML comment. The launch
files pass the expanded URDF straight into a node parameter, and `launch_ros`
infers that parameter's type by trying to read the value as YAML first. A line
such as `The cell: a UR5e with a gripper` looks like the start of a YAML
mapping, the parse fails, and the error names a parameter rather than a
comment. The stock descriptions never hit it because their comments happen not
to contain the pattern. A colon ending a line does it too.

A double hyphen inside an XML comment is illegal for unrelated reasons and was
hit on the same afternoon.

`cell_description` now runs four checks over every `.xacro` on each build:
well-formed XML, no double hyphen, no line that looks like the start of a YAML
mapping, and the file surviving the same YAML sniff that launch performs. Both
traps are now regressions that fail the build instead of evenings that
disappear.
