# ADR-003 — Tres backends intercambiables detrás de `ros2_control`

> [English version](ADR-003-Simulation-backends)

**Estado:** aceptado, 23-12-2026

## Contexto

Una celda simulada puede construirse contra un solo simulador. Hacerlo acopla la
aplicación a los supuestos de ese simulador, y no deja forma de distinguir qué
parte del comportamiento observado es el robot y qué parte es el motor de
física.

Los tres candidatos tienen fortalezas distintas. Gazebo es el nativo de ROS, con
simulación de sensores madura y un puente de primera clase. MuJoCo es estable
con pasos de tiempo grandes bajo contacto, que es la razón por la que domina la
investigación en manipulación. URSim no es un simulador de física en absoluto:
es el software de control de Universal Robots, corriendo el mismo programa que
corre un UR físico.

Isaac Sim quedó excluido. Su mínimo documentado es una GPU RTX con bastante
VRAM, y las GPUs sin RT cores no están soportadas. Acá no hay hardware de ese
tipo.

## Decisión

La aplicación apunta únicamente a interfaces de `ros2_control`, y se soportan
tres backends detrás de ellas, incorporados en este orden:

1. `gz_ros2_control` con Gazebo Harmonic
2. `ur_robot_driver` con URSim en Docker
3. `mujoco_ros2_control` con MuJoCo

Cambiar entre ellos es un argumento de lanzamiento. Ningún código de aplicación
sabe cuál está activo.

## Consecuencias

El orden es deliberado. Gazebo primero porque es el nativo de ROS y todo lo que
se aprende ahí se transfiere. URSim segundo porque no es una simulación de un
robot sino el software real del robot, y cuesta poco una vez entendido el
driver. MuJoCo tercero porque `mujoco_ros2_control`, de la organización
`ros-controls`, está publicado para Jazzy y corre los mismos controladores
contra un modelo MJCF: cambia el motor de física y no cambia nada por encima.

Esto habilita una medición que de otro modo sería inalcanzable sin hardware:
correr la misma trayectoria y el mismo agarre sobre los tres y reportar dónde
difieren. Casi toda la bibliografía publicada compara un simulador contra un
robot real; comparar simuladores entre sí bajo controladores idénticos es a la
vez más barato y, para quien está eligiendo un banco de pruebas, más útil.

El costo es que tres backends son tres conjuntos de rarezas, y cada uno puede
fallar a su manera. Se acepta porque la abstracción que se está ejercitando es
el punto del proyecto, y un backend que nunca se intercambia es una abstracción
que nadie verificó.
