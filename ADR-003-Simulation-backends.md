# ADR-003 — Three interchangeable backends behind `ros2_control`

> [Versión en castellano](ADR-003-Simulation-backends-ES)

**Status:** accepted, 2026-12-23

## Context

A simulated cell can be built against one simulator. Doing so couples the
application to that simulator's assumptions, and leaves no way to tell which
observed behaviour is the robot and which is the physics engine.

The three candidates each have a different strength. Gazebo is the ROS-native
one, with mature sensor simulation and a first-class bridge. MuJoCo is stable
at large timesteps under contact, which is why it dominates manipulation
research. URSim is not a physics simulator at all: it is Universal Robots'
control software, running the same program a physical UR runs.

Isaac Sim was excluded. Its documented minimum is an RTX GPU with substantial
VRAM, and GPUs without RT cores are unsupported. No such hardware is available
here.

## Decision

The application targets `ros2_control` interfaces only, and three backends are
supported behind them, introduced in this order:

1. `gz_ros2_control` with Gazebo Harmonic
2. `ur_robot_driver` with URSim in Docker
3. `mujoco_ros2_control` with MuJoCo

Switching is a launch argument. No application code is aware of the choice.

## Consequences

The ordering is deliberate. Gazebo first because it is ROS-native and everything
learned there transfers. URSim second because it is the one that is not a
simulation of a robot but the robot's actual software, and it costs little once
the driver is understood. MuJoCo third because `mujoco_ros2_control`, from the
`ros-controls` organisation, is released for Jazzy and runs the same controllers
against an MJCF model, so the physics engine changes and nothing above it does.

This makes a measurement possible that is otherwise out of reach without
hardware: running the same trajectory and the same grasp on all three and
reporting where they disagree. Most published work compares a simulator against
a real robot; comparing simulators against each other under identical
controllers is both cheaper and, for someone choosing a test rig, more useful.

The cost is that three backends is three sets of quirks, and each one can fail
in its own way. This is accepted because the abstraction being exercised is the
point of the project, and a backend that is never swapped is an abstraction
nobody has verified.
