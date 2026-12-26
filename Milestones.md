# Milestones

Each one ends in something that can be shown, and none depends on the next
existing. If the project stops after any of them, what is left still works.

## 1 — The robot exists · done

`ros2 launch cell_bringup view_robot.launch.py`

RViz shows a UR5e with its six joints and the sliders move it.

**Done when:** the model renders and CI is green.

## 2 — The robot has physics · done

`ros2 launch cell_bringup sim_gazebo.launch.py`

Gazebo with the UR5e under `ros2_control`.

**Done when:** `ros2 control list_controllers` shows the trajectory controller
active, `ros2 control list_hardware_interfaces` lists six joints, and the arm
falls under gravity when the controllers are stopped.

## 3 — Planning · done

MoveIt 2 planning and executing a motion with an obstacle in the scene.

**Done when:** a plan around a box succeeds, and an unreachable target is
rejected with a reason rather than silently clamped.

## 4 — The task · in progress

The pick-and-place sequence driving the arm end to end, with the object pose
hard-coded for now.

Running so far: `HOME`, `LOCATE`, `APPROACH`, `DESCEND`, `GRASP`, `LIFT`. The
cube leaves the table and stays in the jaws, measured against Gazebo rather
than against the planner; the numbers are in the worklog entry for the night of
25 December. Missing: `TRANSFER`, `RELEASE`, `RETREAT`, and a reset, since
attaching the workpiece removes it from the planner's world and a second run
then refuses to start.

**Done when:** a full cycle completes, and killing the plan mid-way leaves the
task in `FAILED` with a readable reason instead of a stuck arm.

## 5 — The industrial controller

The same application against URSim through `ur_robot_driver`.

**Done when:** the only thing that changed is a launch argument.

## 6 — Perception

A camera in Gazebo, the object detected, its pose published to the planning
scene.

**Done when:** the object is moved in the world file and the arm still picks it
up without anyone editing a coordinate.

## 7 — The comparison

The MuJoCo backend, and a report of where the three disagree on the same
trajectory and the same grasp.

**Done when:** there are numbers, and a paragraph explaining what they mean for
anyone using simulation as a test rig.

---

## Rules

Milestone 2 is the one that must not be skipped or rushed. Everything after it
assumes the control layer is understood.

If time runs short, cut scope, never tests. Removing the obstacle from milestone
3 is fine. Removing the tests turns the repository back into a demo.
