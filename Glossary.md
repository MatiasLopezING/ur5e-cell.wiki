# Glossary

> [Versión en castellano](Glossary-ES)

Defined once, used consistently everywhere in this repository.

| Term | Meaning |
|---|---|
| **URDF** | The XML description of a robot's links and joints. Geometry, limits, inertias |
| **xacro** | A macro layer over URDF, so a description can take parameters |
| **SRDF** | The companion to a URDF that MoveIt needs: joint groups, named poses, which links may legitimately touch |
| **`ros2_control`** | The framework that sits between controllers and hardware. Defines command interfaces (what you ask of a joint) and state interfaces (what it reports) |
| **`controller_manager`** | The process that loads, starts and stops controllers at runtime |
| **hardware interface** | The plugin that implements the interfaces for one particular robot or simulator. The swappable piece |
| **`joint_trajectory_controller`** | The standard controller that takes a timed sequence of joint positions and executes it |
| **`FollowJointTrajectory`** | The ROS action for commanding that sequence. What MoveIt emits and what vendor drivers accept |
| **TCP** | Tool Center Point: the point on the end effector that poses actually refer to |
| **MoveIt 2** | Motion planning: a collision-free path between two poses, with the kinematics and the scene |
| **planning scene** | MoveIt's model of the world: the robot plus whatever obstacles it has been told about |
| **Gazebo Harmonic** | The ROS-native simulator release paired with Jazzy. Physics, sensors, worlds |
| **`ros_gz`** | The bridge that passes topics, services and clock between ROS 2 and Gazebo |
| **MuJoCo** | A physics engine known for stable contact at large timesteps. The usual choice in manipulation research |
| **MJCF** | MuJoCo's own model format, its equivalent of URDF |
| **URSim** | Universal Robots' offline simulator: the real UR control software running on a normal PC |
| **PolyScope** | The UR teach pendant interface. URSim shows the same one, in a browser |
| **colcon** | The build tool for ROS 2 workspaces |
| **vendor package** | A ROS package that builds a third-party library into a private prefix under `/opt/ros/jazzy/opt/`, to avoid clashing with system versions |
