# Architecture

> [Versión en castellano](Architecture-ES)

## The layering

```
Task layer            the pick-and-place sequence, and what to do when a step fails
      |
MoveIt 2              a collision-free path between two poses
      |  control_msgs/FollowJointTrajectory
controller_manager    joint_trajectory_controller + joint_state_broadcaster
      |  command and state interfaces
hardware interface    ONE of: gz_ros2_control | mujoco_ros2_control | ur_robot_driver
      |
backend               Gazebo Harmonic | MuJoCo | URSim
```

Everything above the hardware interface is unaware of what is below it. Changing
backend is a launch argument, not a code change. That property is the product:
it is what lets the same application be tested in three places, and it is how a
real robot driver is structured.

## What kind of architecture this is

Class 6 of the course sorts control architectures by how the three primitives,
SENSE, PLAN and ACT, relate to one another. A hierarchical architecture runs
them in that order. A reactive one runs SENSE-ACT with no plan at all, in
behaviours that fire on stimuli and run asynchronously. A hybrid puts a
deliberative layer over a reactive one.

This cell is purely hierarchical and deliberative, under what the course calls
a closed-world assumption. The workpiece's pose is configured rather than
perceived. Every motion is planned in full before any part of it executes.
Nothing reacts to anything.

The course also names that paradigm's weakness, which is that everything has to
pass through a plan and so the world model has to be right for every change.
That is exactly this cell's exposure. The single `CONTROL_FAILED` observed so
far was a symptom of it: an execution that diverged from its plan, with no
reactive layer underneath to catch the divergence and nothing to do but report
it.

Milestone 6 adds perception, which is what would make this hybrid rather than
hierarchical. Until then the limitation is the shape of the design and not a
defect in it, and it is worth naming so that it reads as a choice.

## Why `FollowJointTrajectory`

It is the interface the vendor drivers for ABB, UR and Fanuc all speak, the one
MoveIt emits, and the one `joint_trajectory_controller` implements. Picking
anything else means writing adapters forever and learning a vocabulary nobody
else uses.

## The packages

### Ours

| Package | Holds | Build type |
|---|---|---|
| `cell_bringup` | Launch files and controller configuration. No logic | `ament_cmake` |
| `cell_task` | The pick-and-place sequence and the node that drives it | `ament_python` |

### Theirs

| Package | Gives us |
|---|---|
| `ur_description` | The UR5e URDF, meshes, inertias and joint limits |
| `ur_robot_driver` | The driver that talks to a UR controller, real or URSim |
| `ur_moveit_config` | MoveIt configuration for the UR family |
| `ur_simulation_gz` | UR in Gazebo with `gz_ros2_control` already wired |
| `moveit` | Motion planning |
| `ros_gz` | The ROS 2 to Gazebo bridge |

Nothing in the second table is rewritten here. Rebuilding a robot description
that Universal Robots already maintains would spend the budget on the part
nobody evaluates.

## The split inside `cell_task`

`cell_task/task.py` imports nothing from ROS. It is the sequence: which step
follows which, what a failure means, whether the gripper is currently holding
something. It runs in milliseconds under plain `pytest`.

`cell_task/node.py` is the thin layer that connects that sequence to MoveIt.

The reason for the split is that the sequence is the part worth testing, and
testing it should never require a running robot, a simulator or a ROS graph. A
test that needs Gazebo to start is a test that gets run once a week. A test that
runs in 30 milliseconds gets run on every save.

See [ADR-004](ADR-004-Task-logic-without-ROS).

## Testing strategy

| Level | What it checks | Needs |
|---|---|---|
| Unit | The sequence, its transitions and its failure handling | Nothing |
| Launch | Every launch file builds its description | ROS, no simulator |
| Integration | A full pick and place, object in randomised positions | A headless backend |

The third level is what runs in CI against Gazebo with `gazebo_gui:=false` and
`launch_rviz:=false`, which is why those arguments exist.
