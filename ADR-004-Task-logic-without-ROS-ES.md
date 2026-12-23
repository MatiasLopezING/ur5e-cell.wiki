# ADR-004 — La secuencia de tarea no importa nada de ROS

> [English version](ADR-004-Task-logic-without-ROS)

**Estado:** aceptado, 23-12-2026

## Contexto

La secuencia de pick and place es la parte de este proyecto con más chances de
contener errores: es donde viven el orden, el manejo de fallas y el estado.
También es la parte con más chances de quedar sin testear, porque la forma
obvia de escribirla es como un nodo de ROS que llama a MoveIt, y testear eso
necesita un grafo de ROS y un simulador corriendo.

Un test que necesita que arranque Gazebo tarda un minuto y se corre una vez por
día. Un test que tarda milisegundos se corre en cada guardado. Esa diferencia
decide si los tests llegan a escribirse.

## Decisión

`cell_task/task.py` contiene la secuencia como Python puro, sin un solo import
de ROS. Recibe el resultado de cada paso y decide qué viene después, qué
significa una falla, y si el gripper está sosteniendo el objeto en ese momento.

`cell_task/node.py` es la capa delgada que ejecuta los pasos a través de MoveIt
y reporta los resultados de vuelta.

## Consecuencias

La secuencia se testea con `pytest` pelado en unos 30 milisegundos, sin robot,
sin simulador y sin grafo de ROS. Esos tests corren en CI en cada push y no
cuestan nada.

La misma estructura hace que la secuencia sea reutilizable entre los tres
backends del [ADR-003](ADR-003-Simulation-backends-ES) sin modificación, porque
nunca supo cuál estaba abajo.

El costo es una indirección extra: el nodo traduce entre la secuencia y MoveIt
en lugar de llamar a MoveIt en línea. Es un precio chico y acotado.

Este patrón viene deliberadamente de un proyecto anterior, donde la cinemática
se escribió libre de ROS y de numpy por la misma razón, y donde fue lo único
que hizo verificable la matemática.
