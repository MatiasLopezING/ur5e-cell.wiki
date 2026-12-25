# Audit of the project

*2026-12-25 · [Español](Project-audit-ES)*

A review of the repository itself rather than of the theory behind it: what is
wired to what, what is tested, what the documents claim and whether the code
agrees with them. Read against the tree at commit `7e1d5c1`.

## What is sound

Dependencies match reality. Every module `cell_task` imports is declared in its
`package.xml`, and nothing is declared that is not imported.

No dead configuration. Every key in `cell.yaml` is read by a node that declares
it, and the parameters that are not in the file have deliberate defaults.

Every pure module has tests. Ten of ten, and the pure logic is genuinely free
of ROS, so the suite runs in milliseconds.

The launch tests cover every launch file without naming any of them. They glob
the directory, so a launch file added tomorrow is tested tomorrow rather than
whenever somebody remembers to list it. This was misread during the audit as
covering nothing, because searching the test for the launch files' names finds
none of them. The design is better than the one that would have passed that
search.

The history reads well. Sixteen commits, each one a thing done, with messages
that explain why rather than what.

## What is broken or missing

### 1. The MoveIt configuration was written and never integrated

`cell_moveit_config` exists as a delivered package and is not in the
repository. Nothing in `src/` carries the cell's own SRDF.

This is not a loose end, it is the load-bearing one. The gripper is in the
robot description and invisible to the planner, which has no collision matrix
for `gripper_palm`, `left_finger` or `right_finger`, and plans to `tool0`
rather than to the frame between the jaws. Until this lands, the gripper
cannot be used for anything MoveIt does.

### 2. The task layer is an orphan

`task.py` holds the pick-and-place state machine, it is tested properly, and
**nothing runs it**. Its entry point in `setup.py` is still commented out, and
the three motions the cell can perform are standalone nodes launched by hand,
one terminal each.

Two details inside it have drifted from the cell around it. Its docstring
refers to `node.py` as the thin layer that connects it to MoveIt; no such file
exists. And its sequence runs IDLE, LOCATE, APPROACH, DESCEND, with **no HOME
step**, in a cell that has a homing node and an entire ADR about which pose to
home to.

Milestone 4 is the task layer driving a full cycle. This is the gap between
having the pieces and having the cell.

### 3. The planning scene and the simulation disagree, in both directions

The obstacle `scene_node` adds is a wall, 0.08 by 0.60 by 0.40 metres at x
equal to 0.45. Nothing spawns it in Gazebo. The planner avoids a wall that is
not there, which was the point in milestone 3 when the demonstration lived in
RViz, and is a divergence now that motions execute against physics.

In the other direction, only `approach_node` adds the workpiece to the planning
scene. `descent_node` does not. Run on its own against a fresh `move_group`,
the descent computes a Cartesian path with `avoid_collisions` set to true
against a scene that does not contain the cube.

That also undermines a justification written into the descent. The clearance of
one centimetre above the top face is documented as necessary because touching
is colliding and collision avoidance would refuse the last step. That reasoning
only holds if the approach ran first and left the workpiece in the scene. The
clearance is still the right number, for the physical reason that a gripper's
flange stops above the part, but the stated reason is conditional in a way the
comment does not admit.

### 4. A quarter of the descent node is a copy of the approach node

Seventy of the two hundred and seventy-one useful lines in `approach_node.py`
appear identically in `descent_node.py`. `_spin_for`, `_describe` and the
error-name table are in all three motion nodes.

This has already cost something. The `_spin_for` bug, where a deadline computed
from the node clock expired instantly under simulated time, had to be fixed in
two files because it existed in two files. A third copy sits in `home_node.py`.

The shape the code is asking for is a small base class, holding the
manipulability gate, the wall-clock spin, the error-name table and the action
result boilerplate, with each motion node left holding only the goal it builds
and the thing it is for.

### 5. The README stopped being true around milestone 3

It does not mention the gripper, the workpiece, `cell_description`,
`cell_gazebo.launch.py`, or ADR-007, ADR-008 and ADR-009. Its milestone table
shows milestone 3 done and milestone 4 next, where the wiki now says milestone
4 is in progress. Its command list ends at `manipulability.launch.py`.

The README is the first and often the only thing a reader of a portfolio
repository sees. It is currently an accurate description of the project as it
stood several days ago.

### 6. Two names for two different boxes, neither of them saying so

`scene_node` works in `box_name`, `box_size` and `box_centre`. The motion nodes
work in `object_name`, `object_size` and `object_centre`. They are genuinely
different things, an obstacle and a workpiece, and nothing in the naming says
which is which. `obstacle_` and `workpiece_` would carry the distinction the
code already makes.

### 7. Lint dependencies that never run

`cell_task/package.xml` declares `ament_copyright`, `ament_flake8` and
`ament_pep257` as test dependencies. No test file invokes any of them, so none
of them runs. The package claims a standard of formatting it does not check.

Either the three small lint tests go in, or the three declarations come out.
Declaring them and not running them is the only option of the three that
misleads.

### 8. Leftovers

`src/cell_bringup/config/.gitkeep` sits beside `cell.yaml` and is no longer
holding an empty directory open. `src/cell_bringup/rviz/.gitkeep` still is, and
the package installs an empty `rviz` directory.

## What to do, in order

Integrate `cell_moveit_config`, because nothing else about the gripper matters
until the planner can see it.

Add the workpiece to the planning scene from the descent as well as the
approach, or better, from a single place that owns the scene, and correct the
comment that justifies the clearance.

Decide what the wall is for. Either spawn it in Gazebo so the two worlds agree,
or move it behind a launch argument that is off by default and say in the
architecture page that it exists for the RViz demonstration.

Pull the shared node behaviour into a base class, which is also the fix for the
next `_spin_for`.

Wire `task.py` to the nodes, give it a HOME step, and delete the reference to
`node.py`. That is milestone 4.

Rewrite the README.

Rename `box_` to `obstacle_`, settle the lint question, remove the stale
`.gitkeep`.
