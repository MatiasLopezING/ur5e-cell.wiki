# UR5e manipulation cell

A ROS 2 pick-and-place cell for a Universal Robots UR5e, built so that the same
application runs against three different simulation backends, and so that a test
suite can verify it without a robot, without a screen and without a GPU.

This wiki holds the reasoning. The [repository](../) holds the code.

## Status

| Milestone | State |
|---|---|
| 1 — UR5e model loading in RViz | done |
| 2 — UR5e in Gazebo under `ros2_control` | done |
| 3 — MoveIt 2 planning around an obstacle | done |
| 4 — Task layer executing a full pick and place | in progress |
| 5 — URSim backend: the same app against the UR controller | |
| 6 — Camera, and the object located instead of hard-coded | |
| 7 — MuJoCo backend, and a comparison of the three | |

See [Milestones](Milestones) for what each one means and how it is judged done.

## The idea in one paragraph

`ros2_control` sits between the controllers and whatever moves the joints. Swap
what is underneath and nothing above it changes. That is how a real industrial
robot driver is built, and it is what makes an application testable: the same
pick-and-place sequence can run against physics, against contact-accurate
physics, or against Universal Robots' own controller software, and it cannot
tell the difference.

| Backend | What it gives | Package |
|---|---|---|
| Gazebo Harmonic | Gravity, inertia, contact, simulated sensors | `gz_ros2_control` |
| MuJoCo | Faster, more stable contact, for grasping | `mujoco_ros2_control` |
| URSim | The real UR controller, in a container | `ur_robot_driver` |

[Architecture](Architecture) explains the layering.

## Where to start

- [Development environment](Development-environment) — set up a machine from zero
- [Architecture](Architecture) — how the pieces fit
- [Decisions](ADR-001-ROS-2-distribution) — why things are the way they are
- [Worklog](Worklog) — what happened when
- [Glossary](Glossary) — the vocabulary, defined once

## Scope

This project is simulation-only by design. No physical robot is involved at any
point, and nothing in it depends on hardware being available.
