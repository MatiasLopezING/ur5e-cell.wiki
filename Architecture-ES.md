# Arquitectura

> [English version](Architecture)

## Las capas

```
Task layer            la secuencia de pick and place, y qué hacer cuando un paso falla
      |
MoveIt 2              un camino libre de colisiones entre dos poses
      |  control_msgs/FollowJointTrajectory
controller_manager    joint_trajectory_controller + joint_state_broadcaster
      |  command interfaces y state interfaces
hardware interface    UNA de: gz_ros2_control | mujoco_ros2_control | ur_robot_driver
      |
backend               Gazebo Harmonic | MuJoCo | URSim
```

Todo lo que está arriba del *hardware interface* no sabe qué hay abajo. Cambiar
de backend es un argumento de lanzamiento, no un cambio de código.

Esa propiedad **es** el producto: es lo que permite probar la misma aplicación
en tres lugares, y es cómo está estructurado el software de un robot industrial
de verdad.

## Qué tipo de arquitectura es esta

La clase 6 de la materia ordena las arquitecturas de control según cómo se
relacionan las tres primitivas, SENSE, PLAN y ACT. Una arquitectura jerárquica
las corre en ese orden. Una reactiva corre SENSE-ACT sin ningún plan, con
comportamientos que se disparan por estímulos y corren de forma asincrónica.
Una híbrida pone una capa deliberativa sobre una reactiva.

Esta celda es puramente jerárquica y deliberativa, bajo lo que la cátedra llama
supuesto de mundo cerrado. La pose de la pieza se configura en vez de
percibirse. Todo movimiento se planifica entero antes de que se ejecute
cualquier parte de él. Nada reacciona a nada.

La cátedra también nombra la debilidad de ese paradigma, que es que todo tiene
que pasar por una planificación y por lo tanto el modelo del mundo tiene que
estar bien para cada cambio. Esa es exactamente la exposición de esta celda. El
único `CONTROL_FAILED` observado hasta ahora fue un síntoma de eso: una
ejecución que se apartó de su plan, sin capa reactiva abajo que atajara el
desvío y sin nada que hacer más que reportarlo.

El hito 6 agrega percepción, que es lo que haría a esto híbrido en vez de
jerárquico. Hasta entonces la limitación es la forma del diseño y no un defecto
en él, y vale la pena nombrarla para que se lea como una decisión.

## Por qué `FollowJointTrajectory`

Es la interfaz que hablan los drivers de ABB, UR y Fanuc, la que emite MoveIt, y
la que implementa el `joint_trajectory_controller`. Elegir otra cosa significa
escribir adaptadores para siempre y aprender un vocabulario que no usa nadie
más.

## Los paquetes

### Nuestros

| Paquete | Qué contiene | Tipo de build |
|---|---|---|
| `cell_bringup` | Launch files y configuración de controladores. Sin lógica | `ament_cmake` |
| `cell_task` | La secuencia de pick and place y el nodo que la ejecuta | `ament_python` |

### De terceros

| Paquete | Qué nos da |
|---|---|
| `ur_description` | El URDF del UR5e, mallas, inercias y límites de articulación |
| `ur_robot_driver` | El driver que habla con un controlador UR, real o URSim |
| `ur_moveit_config` | La configuración de MoveIt para la familia UR |
| `ur_simulation_gz` | El UR en Gazebo con `gz_ros2_control` ya conectado |
| `moveit` | Planificación de movimiento |
| `ros_gz` | El puente entre ROS 2 y Gazebo |

Nada de la segunda tabla se reescribe acá. Rehacer una descripción de robot que
Universal Robots ya mantiene sería gastar el presupuesto en la parte que nadie
evalúa.

## La división dentro de `cell_task`

`cell_task/task.py` no importa nada de ROS. Es la secuencia: qué paso sigue a
cuál, qué significa una falla, si el gripper está sosteniendo algo en este
momento. Corre en milisegundos bajo `pytest` pelado.

`cell_task/node.py` es la capa delgada que conecta esa secuencia con MoveIt.

El motivo de la división es que la secuencia es la parte que vale la pena
testear, y testearla nunca debería requerir un robot andando, un simulador ni un
grafo de ROS. Un test que necesita que arranque Gazebo es un test que se corre
una vez por semana. Uno que tarda 30 milisegundos se corre en cada guardado.

Ver [ADR-004](ADR-004-Task-logic-without-ROS-ES).

## Estrategia de testing

| Nivel | Qué verifica | Necesita |
|---|---|---|
| Unitario | La secuencia, sus transiciones y su manejo de fallas | Nada |
| Launch | Que cada launch file construya su descripción | ROS, sin simulador |
| Integración | Un pick and place completo, objeto en posiciones aleatorias | Un backend sin interfaz gráfica |

El tercer nivel es el que corre en CI contra Gazebo con `gazebo_gui:=false` y
`launch_rviz:=false`. Por eso existen esos argumentos.
