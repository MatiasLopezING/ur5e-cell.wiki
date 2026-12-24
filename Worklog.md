# Worklog

Newest first. One entry per session: what moved, what broke, what was decided.

## 2026-12-23, night — Milestone 3 started: MoveIt plans and executes

MoveIt 2 brought up against the Gazebo simulation with `ur_sim_moveit.launch.py`.
Plan and execute works end to end: OMPL plans with RRTConnect in about 50 ms, the
trajectory goes out as `FollowJointTrajectory`, `scaled_joint_trajectory_controller`
executes it, and Gazebo simulates the result. Live collision checking shows in
RViz, with the allowed collision matrix from the SRDF keeping adjacent links from
reporting false positives.

**`ur_robot_driver` was missing.** The `ur` metapackage does not pull it in, and
`ur_sim_moveit.launch.py` needs it. Added to the Dockerfile. Worth noting that
`cell_bringup/package.xml` already declared the dependency correctly: what drifted
was the hand-written apt list in the Dockerfile. Replacing that list with
`rosdep install --from-paths src` would make this class of error impossible.

CI did not catch it, and could not: the pipeline builds and runs unit tests but
never launches the system, so a package missing only at runtime goes unnoticed.
That is exactly what the integration tests of milestone 4 are for.

**`Execute` pressed separately from `Plan` aborts** with *start point deviates
from current robot state more than 0.01*. The arm settles slightly under gravity
between the two clicks, which invalidates the plan's start state. `Plan & Execute`
closes the window; `trajectory_execution.allowed_start_tolerance` loosens the
check. Not an issue from code, where `MoveGroupInterface` does both in one call.

**Next:** wrap the bring-up in `cell_bringup/launch/moveit.launch.py`, then
publish a collision object to the planning scene from code.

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
