# ADR-001 — ROS 2 Jazzy sobre Ubuntu 24.04, con Gazebo Harmonic

> [English version](ADR-001-ROS-2-distribution)

**Estado:** aceptado, 23-12-2026

## Contexto

Al momento de escribir esto hay tres distribuciones LTS de ROS 2 con soporte
vigente. Humble llega a fin de vida en mayo de 2027, que cae dentro de la vida
útil de este proyecto. Jazzy corre hasta mayo de 2029. Lyrical Luth, publicada
el 22 de mayo de 2026 sobre Ubuntu 26.04, corre hasta mayo de 2031.

Gazebo publica una versión recomendada por distribución de ROS 2: Fortress con
Humble, Harmonic con Jazzy, Jetty con Lyrical. Combinar un par no oficial exige
paquetes de terceros o compilar de fuente.

La distribución además determina la versión de Ubuntu, así que esta decisión se
toma una vez y es cara de revisar.

## Decisión

Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic.

## Consecuencias

Jazzy tiene el conjunto más amplio de paquetes de terceros efectivamente
migrados, y es a la que apunta la documentación de MoveIt y `ros2_control`.
Todos los paquetes que este proyecto necesita están publicados para ella,
verificados contra el índice de ROS antes de comprometerse con la elección.

Lyrical habría comprado dos años más de soporte. Se descartó porque pelear con
paquetes que todavía no migraron, mientras además se aprende el stack, son dos
problemas desconocidos a la vez en lugar de uno.

Humble se descartó de plano: arrancar un proyecto de un año sobre una
distribución que expira en mayo de 2027 es agendar una migración para el peor
momento posible.

Esta decisión conviene revisarla hacia mediados de 2027, cuando el ecosistema de
Lyrical esté completo.
