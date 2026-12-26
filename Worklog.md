# Worklog

Newest first. One entry per session: what moved, what broke, what was decided.

## 2026-12-25, late night — The lift

The cube left the table, which means the cell now does the first half of a pick
and place with physics underneath it rather than only inside the planner.

**Attaching before lifting.** MoveIt was read before anything was written. In
`planning_scene.cpp`, `processAttachedCollisionObjectMsg` with `ADD` and empty
primitives looks the object up in the world, takes its shapes, computes its
pose relative to the link from the robot state it is reporting at that moment,
and removes it from the world itself. So the message carries no geometry and no
pose: supplying either would mean computing that transform here, from a pose
this cell assumes, instead of the one the robot reports. The gripper links go
in `touch_links`, because once the cube is part of the robot the closed fingers
would otherwise read as a self-collision.

**One line, travelled in either direction.** The lift is the same straight
Cartesian path as the descent, so `Descent` became `StraightLine`,
`is_vertical` stopped caring about direction, and `_descend` and `_lift` are
now two lines each calling the same `_straight`. Duplicating that geometry
would have repeated the mistake the audit found between the approach and
descent nodes.

**The measurement.** Run twice, headless, with the cube's pose read from Gazebo
rather than from the planner — the planner believes the cube is held from the
moment it is attached and would report success either way.

| | before | after `LIFT` |
|---|---|---|
| cube z | 0.024999 | 0.124996 |
| cube x | 0.600000 | 0.600017 |
| cube y | -0.000000 | 0.001999 |
| cube roll, pitch, yaw | 0, 0, 0 | 1e-6, 0, 0 |

The cube rose 99.997 mm against the 100 mm asked for. `grasp_link` finished at
z = 0.160 and the cube's centre at 0.124996, a gap of 35.004 mm, which is the
designed distance between the tool centre point and the centre of a grasped
cube — unchanged by the lift to within four micrometres. The cube is held, not
resting on anything and not merely tracked by the planner. The only physical
slip is 2.0 mm sideways in y.

**A prediction that was wrong.** This step was chosen because either outcome
was useful: a cube that stayed in the jaws closes the first half of the cycle,
and a cube that slipped would have been the first hard number behind milestone
7's thesis that DART's contact is not good enough for grasping. It held 125 g
without complaint. The argument for the MuJoCo backend will have to be made
from something else.

**An accidental proof.** Running the sequence twice in a row fails the second
time, at `LOCATE`, saying the planning scene does not hold the workpiece. That
is exactly what MoveIt's source says should happen, since attaching removed the
object from the world. The failure confirms the attach worked — and it is also
a real gap: there is no way to reset the cell between runs, and the error's
advice to run `scene_builder` does not help, because the object is not lost but
attached.

**Gazebo's window.** It opened as a tiny frame titled `[WARN:COPY MODE]`, then
stopped appearing at all, while RViz rendered normally at OpenGL 4.5. Two
things were changed together — `~/.gz/sim/8/gui.config` was deleted, and the
window was started separately with `gz sim -g` against a headless server — and
the window came back. Which of the two fixed it is not known, and is recorded
here as not known. The split is worth keeping either way: a window that dies
now costs a window rather than a run. The development-environment page has the
procedure.

Two things learned the expensive way. `colcon build` with `--symlink-install`
while the simulation is running replaces files underneath a live process and
takes Gazebo down with it, leaving orphan processes that make the next launch
fail. And Gazebo writes its screenshots to `~/.gz/gui/pictures/`, not
`~/.gz/sim/pictures/`.

**Still open.** `TRANSFER`, `RELEASE` and `RETREAT`; a reset that detaches the
workpiece and puts it back in the world; and `move_group` segfaulting on Ctrl+C
inside `CallbackGroup::~CallbackGroup()` during teardown, after the work is
done and with no effect on any result.

## 2026-12-25, night — Two audits

The day ended by checking the work rather than adding to it. Two audits, one
against the course and one against the repository, both written up in the wiki.

**Against the course.** The cell's kinematics were reimplemented independently
in NumPy and reproduced the C++ node exactly, which is what made the rest of
the audit worth trusting. Most of the core holds up: DH, the Jacobian, both of
the manipulability measures class 15 names, resolved-rate motion control, and
the path-against-trajectory distinction from class 3. The course even confirms,
on its own, the correction made earlier to the claim that the condition number
predicts a joint-speed blow-up.

Three things changed. The boot configuration had been recorded as a wrist
singularity; it is a wrist **and** an elbow singularity at once, and at the
exact pose four of six joint axes are mutually parallel, so the Jacobian's rank
falls to 3 of 6 rather than 5. The condition number measured there was large
and finite where a singularity gives an infinite one, and the reason turned out
to be that the stock initial positions are `-1.57`, which is pi/2 rounded, so
the arm boots 0.0456 degrees away from the singularity instead of in it. And
ADR-005's description of the home pose omitted 133 mm of lateral offset, which
is exactly `d4`, the UR's wrist offset.

Three gaps were filled or named. The payload was budgeted for the first time,
0.575 kg of the UR5e's 5 kg. The joint torques were computed through the
transpose of the Jacobian, which class 15 teaches and the project had never
used; the worst joint carries 2.21 % of its limit. And ADR-009 now records why
this cell refuses near a singularity rather than damping through it, which the
course lists as the standard remedy.

**Against the repository.** Dependencies match imports exactly, there is no
dead configuration, all ten pure modules are tested and the launch tests cover
every launch file by globbing the directory rather than listing it.

What it found: `cell_moveit_config` was written and never integrated, so the
gripper is invisible to the planner. `task.py` is an orphan, tested but run by
nothing, with no HOME step and a docstring pointing at a file that does not
exist. The planning scene and Gazebo disagree in both directions, since the
wall obstacle exists only in the planner and only the approach puts the
workpiece in the scene. A quarter of the descent node is a copy of the approach
node, which is why the `_spin_for` bug had to be fixed twice. And the README
stopped being true around milestone 3.

Closing the day: `cell_moveit_config` integrated, the orphan docstring
corrected, and the rest of the findings queued in the project audit page in
priority order.

## 2026-12-25, evening — The gripper

The cell got a gripper, and with it the first thing in the project that can
hold something.

It is a parallel-jaw gripper of our own rather than a Robotiq 2F-85, for two
reasons that turned out to be independent: `ros2_robotiq_gripper` has no Jazzy
release, and the 2F-85's four-bar linkage is a closed kinematic chain that
`ros2_control` cannot represent without approximating it. ADR-008 has the
reasoning.

The open risk going in was whether a `mimic` joint would work under DART, which
is Harmonic's default physics engine and does not support mimic constraints.
It does work: `gz_ros2_control` drives the follower at the plugin level, and
both fingers read 0.0100 against a command of 0.010, a difference of 0.00 mm.
No engine change was needed. The bullet-featherstone fallback stays documented
in case that changes.

Writing a top-level description had a consequence worth more than the gripper
itself. The arm's `initial_positions` became ours to set, so **the cell no
longer boots into the wrist singularity** diagnosed back in ADR-005 at a
Yoshikawa index of 0.00000 and a condition number of 2.1e11.

Two afternoons' worth of traps got turned into build failures. A colon followed
by a space inside an XML comment makes `launch_ros` fail to read the expanded
URDF as a node parameter, with an error that names the parameter and never the
comment. A double hyphen inside an XML comment is illegal outright.
`cell_description` now checks every description on every build for both, plus
well-formed XML and the same YAML sniff that launch performs.

Not done yet: the cell cannot grasp. The stock MoveIt configuration has never
heard of the gripper's links, so it has no collision matrix for them and would
plan the fingers through the workpiece. The cell needs its own SRDF, and with
it the planning tip moves from `tool0` to `grasp_link`, 60 mm beyond the
flange, which re-aims the approach and the descent at the centre of the
workpiece rather than its top face.

## 2026-12-25 (later) — The workpiece, and the first Cartesian goal

The approach is the first motion commanded as a pose rather than a set of joint
angles: position and orientation constraints on `tool0`, configuration left to
the planner. Which is the point, because the same point is reachable in
configurations that are not equally good.

[ADR-007](ADR-007-Where-the-workpiece-goes) chose where the workpiece goes by
computing what a straight descent costs there. The two scalar measures already
on hand disagreed -- Yoshikawa rises all the way out, the condition number turns
back up past 0.55 m -- so neither was used. Solving `q̇ = J⁻¹ν` for a descent of
5 cm/s settles it: 0.60 m costs 3.3 % of the fastest joint's limit, and is also
exactly where the tool already points at home.

Predicted 0.094 from the offline model; the running robot reported 0.09568, and
a condition number of 7.7 against 7.6 predicted. Two implementations in two
languages, agreeing to within 1.5 %.

Also measured, and worth knowing: both named states in UR's own SRDF, `home` and
`up`, are singular.

**Open.** The workpiece is a planning scene object, so it exists for the planner
and shows in RViz but not in Gazebo. The descent will look like the arm
reaching for nothing until the object is spawned in the simulation too.

**Next:** the descent, and the grasp.

## 2026-12-25 — The cell homes

The repository promised something the code did not do: ADR-005 chose a home pose
by manipulability and the README said the cell goes there, while the arm kept
starting on the wrist singularity with a node narrating it.

`cell_task` now drives MoveIt through the `moveit_msgs/MoveGroup` action, one
`JointConstraint` per joint. [ADR-006](ADR-006-Commanding-MoveIt) records why
that rather than `moveit_py`: every interface this project talks to has been
checked field by field against its upstream definition first, and the one piece
that could not be checked that way is the only one that failed on its first run.

From the boot configuration the worst joint sits 1.5708 rad from home, which is
`wrist_2`'s ninety degrees exactly. The arm arrives within 0.0099 rad, against a
goal tolerance of 0.01.

**Open question for milestone 4.** Landing at the edge of the tolerance band is
not a coincidence. Either OMPL samples the goal state inside the band rather
than at its centre, or the position loop, which `gz_ros2_control` reports as
proportional only with a gain of 0.1, leaves that as steady-state error. A run
with the tolerance at 0.001 separates the two. It matters: 0.01 rad at the
shoulder with the tool 0.6 m out is close to 6 mm at the tool, which is enough
to miss a grasp.

**Next:** the object, and the approach and descent that reach it.

## 2026-12-24 — Milestone 3, and the course catches a bug

Obstacles in the planning scene, through the `/apply_planning_scene` service
rather than the topic, which drops the object when `move_group` has not
subscribed yet. 44 tests green across the three packages.

Then read the course transparencies against the project. Measuring the UR5e
Jacobian showed that the configuration `gz_ros2_control` boots the arm into is a
wrist singularity: `wrist_2` is axis 5, it starts at zero, and that aligns axes
4 and 6 exactly as class 15 describes. Nothing is wrong while the trajectory
controller only tracks joint positions, but the `APPROACH` and `DESCEND` steps
of the task are Cartesian and go through the inverse Jacobian.

Added `cell_kinematics` in C++ to measure it. Its maths depends on nothing but
the standard library, and its expected values are cross-checked against Peter
Corke's Robotics Toolbox driven with the same DH table; the two agree to 5e-10.
[ADR-005](ADR-005-Home-pose) records the home pose the cell uses instead, chosen
by sweeping the tool-down region of the workspace for the highest manipulability.

Confirmed on the running simulation. At the boot configuration the node reports
a manipulability of 0.00000 and a condition number of 2.1e11; after a planned
move, 0.02050 and 14.2. That second pose clears the 0.02 threshold by 2.5%,
which is worth remembering: MoveIt found a valid solution on the elbow-down
branch that is barely usable. Whether 0.02 is the right floor is a question for
milestone 4, once the full cycle gives a distribution to look at.

The theory-to-code mapping is on the [Theory map](Theory-map) page.

**Next:** milestone 4, the task driving the arm, homing first.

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
