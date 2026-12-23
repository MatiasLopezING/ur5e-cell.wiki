# ADR-004 — The task sequence imports nothing from ROS

> [Versión en castellano](ADR-004-Task-logic-without-ROS-ES)

**Status:** accepted, 2026-12-23

## Context

The pick-and-place sequence is the part of this project most likely to contain
bugs: it is where ordering, failure handling and state live. It is also the part
most likely to go untested, because the obvious way to write it is as a ROS node
that calls MoveIt, and testing that needs a ROS graph and a running simulator.

A test that needs Gazebo to start takes a minute and gets run once a day. A test
that runs in milliseconds gets run on every save. The difference decides whether
the tests get written at all.

## Decision

`cell_task/task.py` contains the sequence as plain Python with no ROS import.
It is handed the outcome of each step and decides what comes next, what a
failure means, and whether the gripper is currently holding the object.

`cell_task/node.py` is the thin layer that executes steps through MoveIt and
reports outcomes back.

## Consequences

The sequence is tested with plain `pytest` in about 30 milliseconds, with no
robot, no simulator and no ROS graph. Those tests run in CI on every push and
cost nothing.

The same structure makes the sequence reusable across the three backends of
[ADR-003](ADR-003-Simulation-backends) without modification, because it never
knew which one was underneath in the first place.

The cost is one extra indirection: the node translates between the sequence and
MoveIt rather than calling MoveIt inline. That is a small, bounded price.

This pattern is carried over deliberately from an earlier project, where the
kinematics were written free of ROS and numpy for the same reason, and where it
was the single thing that made the maths verifiable.
