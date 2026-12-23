# Worklog

Newest first. One entry per session: what moved, what broke, what was decided.

## 2026-12-23, later — Repository published, milestone 2

Repository and wiki published. CI passed on its first run in 5m 21s: the image
built, both packages compiled and the tests passed on a machine that had never
seen the project. The reproducibility claim is verified now, not asserted.

**One gap found.** `ros2 control` was missing: the verb lives in
`ros2controlcli`, which the `ros2_control` metapackage does not pull in. Added
to the Dockerfile and to [Development environment](Development-environment).

Milestone 2 done. Gazebo runs the UR5e under `gz_ros2_control`, with
`scaled_joint_trajectory_controller` and `joint_state_broadcaster` active. All
six joints expose position, velocity and effort command interfaces, with
position claimed by the trajectory controller and the other two left free, and
all eighteen state interfaces readable. `/joint_states` publishes live positions
from the simulation.

**Next:** milestone 3, MoveIt 2 planning around an obstacle.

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
