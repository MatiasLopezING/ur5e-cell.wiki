# ADR-002 — The UR5e as the reference robot

> [Versión en castellano](ADR-002-Reference-robot-ES)

**Status:** accepted, 2026-12-23

## Context

The cell needs a robot. The candidates were a robot modelled from scratch, an
existing arm of mine carried over from a university project, or a public model
of an industrial robot.

No physical hardware is available at any point in this project, so the robot
exists only as a model either way.

A fixed budget of roughly eight hours a week makes modelling expensive: a
hand-built description needs link geometry, inertia tensors, joint limits,
meshes and a MoveIt configuration before a single line of application code gets
written.

## Decision

The UR5e, through the `ur_description` package maintained by Universal Robots.

## Consequences

Zero modelling time. The description ships with inertias, meshes and limits, and
`ur_moveit_config` ships the MoveIt setup. The budget goes to the task layer,
the backend abstraction and the test harness, which are the parts a reader
actually evaluates.

Universal Robots is a dominant supplier of lightweight industrial manipulators,
so the platform needs no explanation to anyone in the field.

It also unlocks [ADR-003](ADR-003-Simulation-backends): URSim, the vendor's own
offline simulator, runs the same control software as a physical UR, in a
container. From the ROS 2 driver's point of view it is equivalent to real
hardware. No other candidate robot offered that.

The risk is real and worth naming: because so much already exists for this
robot, running the official packages and calling it a project would be a
tutorial wearing a repository's clothes. The answer is that nothing in
`ur_description`, `ur_robot_driver` or `ur_simulation_gz` is claimed as this
project's work, and the work is what sits above and around them.

A second robot is planned once the cell works, as evidence that the application
is robot-agnostic rather than tuned to one arm.
