> [Versión en castellano](ADR-006-Commanding-MoveIt-ES)

# ADR-006: The task layer drives MoveIt through the MoveGroup action

- **Status**: accepted
- **Date**: 2026-12-25

## Context

ADR-005 chose a home pose by manipulability, and the README says the cell homes
to it. Until now nothing did: the arm kept starting its working life on a wrist
singularity while a node said so on the console. Closing that gap needs the task
layer to command motion, which raises the question of what it should command it
through.

Three ways were open.

**`moveit_py`.** The Python bindings ship inside the `moveit` metapackage, so
they are already installed. They are the shortest path: a few lines set a goal
state, plan and execute.

**`MoveGroupInterface` in C++.** The most common API in the field, and the one
most job adverts imply.

**The `moveit_msgs/MoveGroup` action, by hand.** More code, and no convenience.

## Decision

The task layer sends `moveit_msgs/MoveGroup` goals directly.

The deciding argument was verification, not taste. Every message and service
this project talks to has been checked field by field against its definition in
the upstream repository before any code was written. The two pieces built that
way — the planning scene node and the kinematics library — worked on their first
run. The one piece that could not be checked that way, the manipulability node,
failed to compile on its first run. `moveit_py`'s API has changed across
releases and cannot be checked the same way from outside a ROS installation, so
choosing it would have traded a verified interface for an unverifiable one.

Two further reasons hold it up. `cell_task` keeps `moveit_msgs` as its only
MoveIt dependency, which it already had for the planning scene. And the action
is the interface the architecture is about: the layer above it is written once
and does not learn which arm is underneath.

C++ was not the deciding question here. Sequencing a task is orchestration, and
Python is the ordinary and professional choice for it. C++ earns its place where
it is not optional — inside the control loop — which is `cell_kinematics` today
and a `hardware_interface` later.

## Consequences

- The goal has to be built by hand, and two details are easy to get wrong and
  silent when wrong. `start_state.is_diff` must be set, or an empty start state
  is read as the arm being at all zeros instead of wherever it is.
  `planning_scene_diff.is_diff` must be set, or an empty scene is read as the
  whole scene and every obstacle already in it is wiped on the way past. Both
  are pinned by tests.
- Error codes come back as integers. The node maps them to their names, so a
  failure reads as `GOAL_IN_COLLISION` rather than `-12`.
- Joint-space goals are expressed as one `JointConstraint` per joint. Cartesian
  goals, when milestone 4 needs them, will need position and orientation
  constraints instead, which is more work than a wrapper would have been. That
  cost was accepted knowingly.
- If a later milestone needs the full MoveIt C++ API — task constructor, servo,
  anything that plans inside a control loop — this decision does not stand in
  the way, because nothing above the action depends on how goals are built.
