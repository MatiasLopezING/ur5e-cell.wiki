# Worklog

Newest first. One entry per session: what moved, what broke, what was decided.

## 2026-12-23 — Environment and milestone 1

Set up WSL2 with Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic and the UR stack.
Package names verified against the ROS distribution index before installing,
rather than copied from a tutorial: all nine exist for Jazzy, including
`mujoco_ros2_control` 0.1.5, which is what makes the third backend of
[ADR-003](ADR-003-Simulation-backends) feasible.

Scaffolded the repository: Dockerfile, CI that builds the image and then runs
`colcon build` and `colcon test`, two launch files wrapping the official UR
packages, and the pick-and-place sequence as pure Python with seven tests.

**One real problem.** `robot_state_publisher` aborted on startup with
`Failed to load library libsdformat_urdf_plugin.so ... libsdformat14.so.14:
cannot open shared object file`. RViz came up, rendered the grid, and showed no
robot, because without `robot_state_publisher` nothing publishes
`/robot_description`.

The library was installed, but Gazebo vendor packages place their libraries
under `/opt/ros/jazzy/opt/sdformat_vendor/lib`, a path added to the environment
only when `setup.bash` is sourced. The packages had been installed in a terminal
that sourced ROS before they existed, so that shell could not see them. A new
terminal fixed it. Recorded in
[Development environment](Development-environment#troubleshooting).

Milestone 1 done: UR5e rendering in RViz with its six joints driven by the
sliders.

**Next:** milestone 2, the arm in Gazebo under `ros2_control`.
