> [English version](ADR-006-Commanding-MoveIt)

# ADR-006: La capa de tarea comanda MoveIt por el action MoveGroup

- **Estado**: aceptada
- **Fecha**: 2026-12-25

## Contexto

El ADR-005 eligió una pose de home por manipulabilidad, y el README dice que la
celda hace homing hacia ella. Hasta ahora no lo hacía nada: el brazo seguía
empezando su vida útil sobre una singularidad de muñeca mientras un nodo lo
avisaba por consola. Cerrar esa brecha exige que la capa de tarea comande
movimiento, y eso abre la pregunta de a través de qué.

Había tres caminos.

**`moveit_py`.** Los bindings de Python vienen dentro del metapaquete `moveit`,
así que ya están instalados. Es el camino más corto: unas pocas líneas fijan un
estado objetivo, planifican y ejecutan.

**`MoveGroupInterface` en C++.** La API más común en el ámbito, y la que dan por
supuesta la mayoría de los avisos de trabajo.

**El action `moveit_msgs/MoveGroup`, a mano.** Más código, y ninguna comodidad.

## Decisión

La capa de tarea envía objetivos `moveit_msgs/MoveGroup` directamente.

El argumento decisivo fue la verificación, no el gusto. Cada mensaje y servicio
con el que habla este proyecto fue chequeado campo por campo contra su
definición en el repositorio original antes de escribir una línea. Las dos
piezas construidas así —el nodo de la escena de planificación y la librería de
cinemática— funcionaron en su primera corrida. La única que no se pudo chequear
de esa forma, el nodo de manipulabilidad, no compiló en el primer intento. La
API de `moveit_py` cambió entre versiones y no se puede verificar igual desde
fuera de una instalación de ROS, así que elegirla habría sido cambiar una
interfaz verificada por una que no lo es.

Dos razones más la sostienen. `cell_task` conserva `moveit_msgs` como su única
dependencia de MoveIt, que ya tenía por la escena de planificación. Y el action
es la interfaz de la que habla la arquitectura: la capa de arriba se escribe una
vez y no se entera de qué brazo hay abajo.

C++ no era acá la pregunta decisiva. Secuenciar una tarea es orquestación, y
Python es la elección habitual y profesional para eso. C++ se gana su lugar
donde no es opcional —dentro del lazo de control—, que hoy es `cell_kinematics`
y más adelante un `hardware_interface`.

## Consecuencias

- El objetivo hay que armarlo a mano, y hay dos detalles fáciles de errar y
  silenciosos cuando se erran. Hay que marcar `start_state.is_diff`, o un estado
  inicial vacío se lee como que el brazo está todo en cero en vez de donde esté.
  Y hay que marcar `planning_scene_diff.is_diff`, o una escena vacía se lee como
  la escena entera y borra de paso todo obstáculo que hubiera. Los dos quedan
  fijados por tests.
- Los códigos de error vuelven como enteros. El nodo los mapea a sus nombres,
  así una falla se lee `GOAL_IN_COLLISION` y no `-12`.
- Los objetivos en espacio articular se expresan con un `JointConstraint` por
  articulación. Los objetivos cartesianos, cuando el milestone 4 los necesite,
  van a requerir restricciones de posición y orientación, que es más trabajo del
  que habría costado un wrapper. Ese costo se aceptó a sabiendas.
- Si un milestone posterior necesita la API C++ completa de MoveIt —task
  constructor, servo, cualquier cosa que planifique dentro de un lazo de
  control—, esta decisión no estorba, porque nada por encima del action depende
  de cómo se arman los objetivos.
