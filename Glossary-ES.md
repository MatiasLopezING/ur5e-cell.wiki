# Glosario

> [English version](Glossary)

Los términos van **en inglés a propósito**. Es el vocabulario que vas a escuchar
en una entrevista y leer en la documentación; nadie habla de "interfaz de
hardware reclamada". Lo que se traduce acá es la explicación, no el término.

| Término | Qué significa |
|---|---|
| **URDF** | La descripción en XML de los links y joints de un robot: geometría, límites, inercias |
| **xacro** | Una capa de macros sobre URDF, para que una descripción pueda tomar parámetros |
| **SRDF** | El complemento del URDF que MoveIt necesita: grupos de joints, poses con nombre, y qué links pueden tocarse legítimamente |
| **link** | Un eslabón rígido del robot |
| **joint** | La articulación que une dos links y define cómo se mueven entre sí |
| **`ros2_control`** | El framework que se ubica entre los controladores y el hardware. Define *command interfaces* (lo que le pedís a un joint) y *state interfaces* (lo que el joint reporta) |
| **`controller_manager`** | El proceso que carga, arranca y detiene controladores en tiempo de ejecución |
| **hardware interface** | El plugin que implementa las interfaces para un robot o simulador concreto. La pieza intercambiable |
| **claimed / unclaimed** | Una *command interface* tomada por un controlador queda `claimed` y ningún otro puede escribirla. Es el mecanismo que impide que dos controladores se peleen por el mismo motor |
| **`joint_trajectory_controller`** | El controlador estándar que recibe una secuencia de posiciones con tiempos y la ejecuta |
| **`FollowJointTrajectory`** | La acción de ROS para comandar esa secuencia. Lo que emite MoveIt y lo que aceptan los drivers de fábrica |
| **broadcaster** | Un controlador que solo lee y publica, sin comandar nada. El `joint_state_broadcaster` es el caso típico |
| **TCP** | *Tool Center Point*: el punto del efector final al que realmente se refieren las poses |
| **MoveIt 2** | Planificación de movimiento: un camino libre de colisiones entre dos poses, con la cinemática y la escena |
| **planning scene** | El modelo del mundo que tiene MoveIt: el robot más los obstáculos que le informaron |
| **Gazebo Harmonic** | La versión del simulador nativo de ROS emparejada con Jazzy. Física, sensores, mundos |
| **`ros_gz`** | El puente que pasa topics, servicios y reloj entre ROS 2 y Gazebo |
| **MuJoCo** | Un motor de física conocido por su estabilidad en contacto con pasos de tiempo grandes. La elección habitual en investigación de manipulación |
| **MJCF** | El formato propio de modelos de MuJoCo, su equivalente al URDF |
| **URSim** | El simulador offline de Universal Robots: el software de control real de un UR corriendo en una PC común |
| **PolyScope** | La interfaz del teach pendant de UR. URSim muestra la misma, en el navegador |
| **colcon** | La herramienta de build de los workspaces de ROS 2 |
| **underlay / overlay** | El *underlay* es `/opt/ros/jazzy`, lo instalado con apt. El *overlay* es tu workspace compilado. Hay que hacer `source` de los dos, en ese orden |
| **vendor package** | Un paquete de ROS que compila una biblioteca de terceros en un prefijo privado bajo `/opt/ros/jazzy/opt/`, para no chocar con versiones del sistema |
| **headless** | Correr sin interfaz gráfica. Lo que hace falta para que la simulación corra en CI, donde no hay pantalla |

## Verbos que vas a leer todo el tiempo

| Inglés | En este contexto |
|---|---|
| *to claim* an interface | Tomarla en exclusiva |
| *to spawn* a controller | Cargarlo y activarlo |
| *to bring up* a system | Levantarlo, arrancarlo completo |
| *to source* a setup file | Cargar su entorno en la terminal actual |
| *to build* a workspace | Compilarlo con colcon |
