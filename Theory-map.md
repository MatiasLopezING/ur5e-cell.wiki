> [Versión en castellano](Mapa-de-la-teoria)

# Theory map

Where the formal robotics the course teaches shows up in this repository, what
it predicted that the project had got wrong, and what it covers that this
project deliberately leaves alone.

The course is *Introducción a la Robótica* (E1505 / E0505, Ing. Electrónica and
Ing. en Computación), built on Peter Corke's *Robotics, Vision and Control*,
Siegwart's *Introduction to Autonomous Mobile Robots* and Siciliano's
*Robotics: Modelling, Planning and Control*. References below are to its class
numbers.

## Concept to code

| Course | Concept | Where it is here |
|---|---|---|
| 15 | Links and joints | The URDF; the six rows `ros2 control list_hardware_interfaces` prints |
| 15 | TCP, end effector | The interactive marker in RViz; `forwardKinematics` returns its pose |
| 2, 15 | Homogeneous transforms, SE(3) | TF2, the `world` frame, a collision object's pose; `linkTransform` builds one per link |
| 15 | Denavit-Hartenberg convention | `kUr5eDh` in `cell_kinematics`, derived from `ur_description`'s `default_kinematics.yaml` |
| 15 | Forward kinematics | `forwardKinematics`; MoveIt's own FK service |
| 15 | Inverse kinematics | `kdl_kinematics_plugin`, which the `move_group` log reports loading |
| 15 | Differential kinematics, the Jacobian | `geometricJacobian` |
| 15 | Singularities: arm, wrist, elbow | `yoshikawa`, `conditionNumber`, and the `Singularities` tests |
| 15 | Manipulability ellipsoid, Yoshikawa's measure | `yoshikawa`; published by `manipulability_node` |
| 15 | Damped and pseudo-inverse near a singularity | What MoveIt's IK solvers do internally; considered and deliberately not used at cell level, see ADR-009 |
| 15 | Rated load, part plus tool | Budgeted in the course audit at 0.575 kg of the UR5e's 5 kg |
| 15 | Wrenches, and J transpose mapping them to joint torques | Not implemented; computed by hand in the course audit |
| 15 | Resolved-rate motion control | MoveIt Servo, reachable through the `launch_servo` argument |
| 3 | Path versus trajectory | `AddTimeOptimalParameterization`: OMPL returns the path, the adapter gives it timing |
| 7 | Probabilistic roadmaps, PRM with A* | RRTConnect — the same sampling family, applied to configuration space rather than a floor plan |
| 2 | Configuration space | Why UR halve the elbow's range; see finding 2 |
| 15 §4 | Nested position and velocity loops, PID with feedforward | `scaled_joint_trajectory_controller`; `gz_ros2_control` logs `position_proportional_gain = 0.1`, the outer loop's P gain |
| 15 §5 | τ = M(q)q̈ + C(q,q̇)q̇ + G(q) + F | What Gazebo integrates. Gazebo's *View inertia* draws the M(q) terms |
| 15 §5 | Payload | Milestone 4, when a grasped object changes the inertia the joints see |
| 1 | Motor sizing, gearbox ratios | Not modelled: `gz_ros2_control` commands joint positions directly |

## What the theory caught

### 1. The simulation boots into a singularity

Measured at the configuration `gz_ros2_control` starts the arm in:

| configuration | det(J) | Yoshikawa | cond(J) |
|---|---|---|---|
| boot: `[0, -1.57, 0, -1.57, 0, 0]` | 0.000000 | 0.000000 | > 1e8 |
| same, `wrist_2` moved to -90° | 0.100345 | 0.100345 | 10.4 |
| home pose (ADR-005) | 0.103207 | 0.103207 | 8.69 |
| arm straight, elbow at 0 | 0.000000 | 0.000000 | > 1e8 |
| boot at exactly -π/2 rather than -1.57 | 0.000000 | 0.000000 | infinite, rank 3 of 6 |

Class 15 names three kinds of singularity, and the boot pose is two of them at
once. A wrist singularity is the configuration where axes 4 and 6 line up,
which is axis 5 at zero; on a UR axis 5 is `wrist_2_joint`, and it boots at
zero. An elbow singularity is the arm straight, which is `elbow_joint` at zero,
and it boots at zero too. The fourth row of the table measures that second one
on its own. The first row has both.

Two at once cost more than either alone. At the exact pose, four of the six
joint axes are mutually parallel and the remaining two are parallel to each
other, so six joints span two directions and the Jacobian's rank falls to 3 of
6. Three Cartesian degrees of freedom are gone, not one. The wrist singularity
alone costs rank 5; the elbow singularity alone costs rank 4.

Moving `wrist_2` alone takes the measure from zero to 0.100, which looks like a
complete cure and is not. It lifts the wrist degeneracy and leaves the elbow
one, which is why the home pose ADR-005 chose moves the elbow as well.

The condition number in the first row is large and finite where a true
singularity would give an infinite one. The reason is not the measurement but
the stock description: its initial positions are `-1.57`, which is π/2 rounded
to two decimals. The arm boots **0.0456 degrees** away from the singularity,
close enough for the determinant to vanish to six places and far enough for the
condition number to stay finite.

ADR-005 records what the cell does about it, and its amendment of 2026-12-25
carries these corrections. ADR-009 records why the cell refuses near a
singularity rather than damping through it.

### 2. Configuration space decides a production parameter

`ur_description`'s `joint_limits.yaml` for the UR5e limits `elbow_joint` to half
its mechanical range on purpose. The comment gives the reason: the shoulder lift
joint physically blocks the elbow past roughly ±π, which splits the search space
into two components with no path between them, and planning breaks.

That is class 2's configuration space and class 7's graph connectivity settling a
parameter inside a shipped industrial driver.

### 3. The planner is the course's planner

The log shows OMPL loading RRTConnect. Class 7 teaches PRM: scatter nodes at
random, connect the pairs whose straight line misses every obstacle, then search
the graph with A*. RRTConnect grows trees instead of scattering a roadmap, and
works over the arm's six joint angles instead of a floor plan, but it is the
same answer to the same problem — when the space is too large to grid and no
good heuristic exists, sample it.

### 4. The named states that ship with the robot are singular

`ur_moveit_config`'s SRDF defines two named group states. Measured:

| state | joints | Yoshikawa |
|---|---|---|
| `home` | `[0, -1.5707, 0, 0, 0, 0]` | 0.00000 |
| `up` | `[0, -1.5707, 0, -1.5707, 0, 0]` | 0.00000 |
| `test_configuration` | | 0.07559 |
| ours, ADR-005 | | 0.10321 |

Both are rank deficient. `up` is the configuration the simulation boots into.
`home` is the obvious thing to ask a planner for, and asking for it lands on a
different singularity rather than none. Only `test_configuration` is sound.

## Terms

- **Denavit-Hartenberg** — a four-parameter-per-link convention (d, a, α, θ) for
  describing a serial chain with the fewest numbers that determine it.
- **Jacobian** — the matrix mapping joint velocity to tool linear and angular
  velocity. Rows are Cartesian degrees of freedom, columns are joints.
- **Singularity** — a configuration where the Jacobian loses rank, so some
  Cartesian direction becomes unreachable at any finite joint speed.
- **Manipulability (Yoshikawa)** — √det(J Jᵀ), the volume of the velocity
  ellipsoid. Zero exactly at a singularity.
- **Condition number** — σ_max / σ_min of the Jacobian. How far from a sphere the
  velocity ellipsoid is. Both it and Yoshikawa's measure are scalar proxies
  for something directional, and they can disagree; see ADR-007. Where the
  direction of travel is known, solve for the joint speeds instead.
- **Configuration space** — the space of joint values. A planner searches here,
  not in the workspace.
- **Wrench** — a force and moment packed into one six-vector. Jᵀ maps a wrench
  at the tool to joint torques.

## What the course covers and this project does not

Deliberately, and worth being able to say why in an interview:

- **Dynamics and torque control.** Classes 3, 5 and 15 §5 build up to computed
  torque and feedforward torque control. This cell commands joint *positions*,
  so the manipulator equation is Gazebo's problem. Adding an effort-interface
  controller would be the natural next step, and it would have to be C++.
- **Mobile robots.** Locomotion, odometry, Kalman filtering and obstacle
  avoidance (classes 1, 9, 10) are a different machine. The planning content of
  class 7 carries over; the rest does not.
- **Perception.** Class 9. The `move_group` log already complains that no 3D
  sensor plugin is configured for octomap updates. A depth camera in Gazebo
  feeding the planning scene would close that gap.
- **Lagrangian modelling.** Class 5. `ur_description` ships the inertias, so the
  model is given rather than derived.
