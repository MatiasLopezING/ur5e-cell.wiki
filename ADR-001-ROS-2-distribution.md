# ADR-001 — ROS 2 Jazzy on Ubuntu 24.04, with Gazebo Harmonic

> [Versión en castellano](ADR-001-ROS-2-distribution-ES)

**Status:** accepted, 2026-12-23

## Context

Three ROS 2 LTS distributions are supported at the time of writing. Humble
reaches end of life in May 2027, which is inside this project's lifetime. Jazzy
runs to May 2029. Lyrical Luth, released 22 May 2026 on Ubuntu 26.04, runs to
May 2031.

Gazebo publishes one recommended release per ROS 2 distribution: Fortress with
Humble, Harmonic with Jazzy, Jetty with Lyrical. Combining a non-default pairing
needs third-party packages or source builds.

The distribution also decides the Ubuntu version, so this choice is made once
and is expensive to revisit.

## Decision

Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic.

## Consequences

Jazzy has the widest set of third-party packages that have actually migrated,
and it is what the MoveIt and `ros2_control` documentation targets. Every
package this project needs is released for it, verified against the ROS index
before committing to the choice.

Lyrical would have bought two more years of support. It was rejected because
fighting packages that have not migrated yet, while also learning the stack, is
two unfamiliar problems at once rather than one.

Humble was rejected outright: starting a year-long project on a distribution
that expires in May 2027 is a migration scheduled for the worst moment.

This decision should be revisited around mid-2027, when the Lyrical ecosystem
has filled in.
