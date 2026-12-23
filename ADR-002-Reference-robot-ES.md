# ADR-002 — El UR5e como robot de referencia

> [English version](ADR-002-Reference-robot)

**Estado:** aceptado, 23-12-2026

## Contexto

La celda necesita un robot. Los candidatos eran modelar uno desde cero, reusar
un brazo propio de un proyecto universitario, o tomar el modelo público de un
robot industrial.

No hay hardware físico disponible en ningún momento de este proyecto, así que el
robot existe solo como modelo en cualquiera de los tres casos.

Un presupuesto fijo de unas ocho horas semanales vuelve caro el modelado: una
descripción hecha a mano necesita geometría de links, tensores de inercia,
límites de articulación, mallas y una configuración de MoveIt antes de escribir
una sola línea de aplicación.

## Decisión

El UR5e, a través del paquete `ur_description` que mantiene Universal Robots.

## Consecuencias

Cero tiempo de modelado. La descripción viene con inercias, mallas y límites, y
`ur_moveit_config` trae la configuración de MoveIt. El presupuesto se va a la
capa de tarea, la abstracción de backend y el banco de pruebas, que son las
partes que un lector realmente evalúa.

Universal Robots es un proveedor dominante de manipuladores livianos para la
industria, así que la plataforma no necesita explicación para nadie del rubro.

Además habilita el [ADR-003](ADR-003-Simulation-backends-ES): URSim, el
simulador offline del propio fabricante, corre el mismo software de control que
un UR físico, dentro de un contenedor. Desde el punto de vista del driver de
ROS 2 es equivalente al hardware real. Ningún otro robot candidato ofrecía eso.

Hay un riesgo real y conviene nombrarlo: como ya existe tanto para este robot,
lanzar los paquetes oficiales y llamarlo proyecto sería un tutorial disfrazado
de repositorio. La respuesta es que nada de `ur_description`,
`ur_robot_driver` ni `ur_simulation_gz` se presenta como trabajo propio, y que
el trabajo es lo que está arriba y alrededor de ellos.

Está previsto sumar un segundo robot una vez que la celda funcione, como
evidencia de que la aplicación es agnóstica del robot y no está ajustada a un
brazo en particular.
