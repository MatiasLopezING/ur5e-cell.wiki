# Audit against the course

*2026-12-25 · [Español](Course-audit-ES)*

Everything built so far, checked line by line against the Introducción a la
Robótica slides. The classes that bear on this project are 2 (pose and
configuration space), 3 (time and motion, trajectory construction), 6 (control
architectures), 9 (obstacle avoidance) and above all 15 (industrial
manipulators), which covers manipulator kinematics, the Jacobian, the joint
model and manipulator control.

The method was to reimplement the cell's kinematics independently in NumPy and
check it against what the project had already recorded. It reproduces the C++
node exactly, to five decimal places, at the home pose and at the boot pose.
Everything below rests on that agreement.

## What holds up

**Denavit-Hartenberg, forward kinematics and the geometric Jacobian.** Class 15
presents DH as the procedure for a minimal representation of orientation and
translation in serial chains, and the Jacobian as the map from joint velocity
to linear and angular velocity. Both are implemented in `cell_kinematics` from
the official UR5e parameters, with no library behind them.

**The definition of a singularity, demonstrated numerically.** The class states
that at a singularity a finite Cartesian velocity can correspond to an infinite
joint velocity. The project measured exactly that: descending at 5 cm/s from
the boot pose has no exact solution, and the least-squares answer asks for
about 136000 rad/s, roughly forty thousand times the joint limit. That is the
class's sentence turned into a number.

**Both manipulability measures, and the right two.** Class 15 names exactly two
scalars that summarise the velocity ellipsoid, the ratio of its largest to its
smallest radius and Yoshikawa's measure proportional to its volume.
`cell_kinematics` computes both.

**That the cost of a singularity is directional.** The glossary used to say the
condition number predicts a joint-speed blow-up. That was corrected after
measuring a case where the condition number rises while the real cost keeps
falling. Class 15 makes the same point independently, with the Puma 560 example
and the remark that near a singularity joint speeds shoot up, "but not for
every possible movement". The correction was right and the course says so.

**Resolved-rate motion control.** The class presents it as the simple method
for generating straight-line motion from the inverse Jacobian. The descent is a
straight line, and the cost analysis behind refusing to start it below a
manipulability floor is the cost of exactly that method.

**Path against trajectory.** Class 3 defines a path as an ordered sequence of
points in space and a trajectory as the same sequence with a time stamp on each
point, and requires a trajectory to be smooth. `/compute_cartesian_path`
returns a path, which MoveIt then puts in time. The project's naming matches
the distinction.

## What the audit changes

### 1. The boot pose is not a wrist singularity. It is three alignments at once

The project recorded the pose Gazebo boots into as a wrist singularity, on the
grounds that `wrist_2_joint` is zero and the course defines a wrist singularity
as axes 4 and 6 in line. That is true and incomplete.

At the exact pose, four of the six joint axes are mutually parallel, and the
remaining two are parallel to each other:

```
eje 1: [0, 0, 1]      eje 4: [0, -1, 0]
eje 2: [0, -1, 0]     eje 5: [0, 0, 1]
eje 3: [0, -1, 0]     eje 6: [0, -1, 0]
```

Six joints collapse onto two distinct directions. The Jacobian's rank is **3 of
6**, so three degrees of freedom are lost rather than one. The configuration
satisfies the course's wrist condition, axis 5 at zero, and its elbow
condition, the arm straight with `elbow_joint` at zero, simultaneously. Only
the arm condition fails, since the wrist centre sits 133 mm off axis 1.

For comparison, the wrist singularity on its own costs rank 5, and the elbow
singularity on its own costs rank 4.

### 2. Why the measured condition number was 2.1e11 and not infinity

The project recorded a Yoshikawa index of 0.00000 and a condition number of
2.1e11 at boot, and never accounted for the second number. A true singularity
has an infinite condition number.

The explanation is in the stock description. `ur_gz.ros2_control.xacro` sets
the initial positions to **-1.57**, which is pi/2 rounded to two decimals, not
pi/2. The difference is 0.0008 rad, or **0.0456 degrees**. The robot does not
boot in the singularity. It boots a twentieth of a degree away from it, which
is close enough for the determinant to vanish to five places and far enough for
the condition number to stay finite and enormous.

### 3. ADR-005 understates the home pose by 133 mm

ADR-005 records the home pose as putting the tool 0.600 m forward and 0.342 m
up. The tool is also **0.133 m to the side**, which is exactly `d4`, the UR's
wrist offset.

This is a property of the robot, not a mistake in the pose. A UR5e with
`shoulder_pan_joint` at zero cannot place its tool on the base's own plane. The
workpiece sits at y equal to zero, so every approach has always included a
lateral move that the documentation never mentioned.

### 4. The payload was never budgeted

Class 15 states that the rated load is the weight of the part plus the weight
of the tool on the flange. The project added a gripper and a workpiece without
once checking the sum.

```
gripper   palm 0.350 + two fingers 0.050   0.450 kg
workpiece 50 mm cube at 1000 kg/m3         0.125 kg
total at the flange                        0.575 kg
UR5e rated load                            5.000 kg   ->  11.5 % used
```

It passes comfortably. The class also notes that added mass costs twice, once
in inertia and once in gravity compensation, which is worth remembering before
the gripper grows.

### 5. The force relation is in the course and missing from the project

Class 15 devotes a section to wrenches and states that the transpose of the
Jacobian maps a wrench at the end effector to torques and forces at the joints.
The project computes the Jacobian and never uses its transpose.

Added here as a check rather than as code, at the home pose with the cube held:

```
shoulder_pan     0.000 Nm   of 150    0.00 %
shoulder_lift    3.311 Nm   of 150    2.21 %
elbow            2.491 Nm   of 150    1.66 %
wrist_1          0.354 Nm   of  28    1.26 %
wrist_2          0.000 Nm   of  28    0.00 %
wrist_3         -0.000 Nm   of  28    0.00 %
```

Ten lines in `cell_kinematics` would make this a live measurement beside the
manipulability one, and it answers an industrial question directly.

### 6. The course's remedies for singularity are not the project's

Class 15 lists three standard ways to cope when the Jacobian cannot be
inverted. Damp the inverse by adding a small constant to the diagonal, which
imposes a floor on the determinant at the cost of an error that a closed loop
can absorb. Use the pseudo-inverse. Or drop the linearly dependent columns and
treat the arm as under-actuated.

The project implements none of them. Its strategy is refusal: measure the
manipulability, and decline to start a straight-line motion below a floor.

For a pick-and-place cell that is defensible, arguably better than damping,
because a damped solution near a singularity still moves the tool somewhere
other than where it was told. But the repository never records that the
standard remedies were considered, which to anyone from this course reads as an
omission rather than a decision. It needs an ADR.

### 7. Trajectory smoothing is delegated, and should say so

Class 3 teaches fifth-order polynomials and `lspb` for smooth one-dimensional
trajectories, and the combination of homogeneous-transform interpolation with a
polynomial for Cartesian motion. The project writes none of this because MoveIt
does the time parameterization. That is the right call and it is invisible in
the repository, so it reads as a topic skipped rather than delegated.

### 8. The course says TCP, and the repository never does

Class 15 introduces the Tool Center Point by name. `grasp_link` is the TCP. The
word does not appear anywhere in the project.

### 9. The architecture has a name in the course, and the project does not use it

Class 6 organises control architectures as hierarchical, built on
SENSE-PLAN-ACT, reactive, built on SENSE-ACT, and hybrid. The cell is purely
hierarchical and deliberative, under a closed-world assumption: the workpiece
pose is known in advance, every motion is planned before it is executed, and
nothing reacts.

The class names that paradigm's disadvantage as everything having to pass
through a plan. That is precisely this cell's exposure, and it is what the one
observed `CONTROL_FAILED` was a symptom of. Saying so in the architecture page,
in the course's own vocabulary, costs nothing and places the design.

### 10. Joint control is a black box here

Class 15 spends a section on joint control, nested loops with an inner velocity
PI or PID and an outer position loop, with feedforward to cut the gains. The
project configures `scaled_joint_trajectory_controller` and never looks
inside it. That is a reasonable boundary for a simulation cell and it should be
stated as a boundary rather than left as a silence.

### 11. The project is kinematic, and crosses into dynamics at the grasp

Class 15's manipulator equation has inertia, Coriolis, gravity and friction
terms. Everything in this project until the workpiece was purely kinematic. The
first dynamic quantities to appear are the cube's inertia tensor, computed from
its own dimensions and density, and the gripper's 50 N of effort. The grasp is
where this cell stops being a kinematics exercise, and that is worth saying out
loud rather than letting it happen quietly.

## What to do about it

Correct ADR-005 with the lateral offset. Correct the singularity claim wherever
it says wrist, here and in the theory map and the glossary. Add the payload
budget and the joint-torque check to `cell_kinematics`. Write an ADR for
choosing refusal over the damped inverse. Name the architecture as hierarchical
in the architecture page. Use the word TCP.

None of this changes a line of working code. All of it changes what the
repository claims, which for a portfolio is the part that gets read.
