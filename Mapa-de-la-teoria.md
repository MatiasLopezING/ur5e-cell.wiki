> [English version](Theory-map)

# Mapa de la teoría

Dónde aparece en este repositorio la robótica formal que enseña la materia, qué
anticipó que el proyecto tenía mal, y qué cubre que este proyecto deja afuera a
propósito.

La materia es *Introducción a la Robótica* (E1505 / E0505, Ing. Electrónica e
Ing. en Computación), apoyada en *Robotics, Vision and Control* de Peter Corke,
*Introduction to Autonomous Mobile Robots* de Siegwart y *Robotics: Modelling,
Planning and Control* de Siciliano. Las referencias de abajo son a sus números
de clase.

## Del concepto al código

| Clase | Concepto | Dónde está acá |
|---|---|---|
| 15 | Eslabones y articulaciones | El URDF; las seis filas que imprime `ros2 control list_hardware_interfaces` |
| 15 | TCP, efector final | El marcador interactivo de RViz; `forwardKinematics` devuelve su pose |
| 2, 15 | Transformaciones homogéneas, SE(3) | TF2, el marco `world`, la pose de un objeto de colisión; `linkTransform` arma una por eslabón |
| 15 | Convención Denavit-Hartenberg | `kUr5eDh` en `cell_kinematics`, derivada del `default_kinematics.yaml` de `ur_description` |
| 15 | Cinemática directa | `forwardKinematics`; también el servicio de FK de MoveIt |
| 15 | Cinemática inversa | `kdl_kinematics_plugin`, que el log de `move_group` muestra cargando |
| 15 | Cinemática diferencial, el Jacobiano | `geometricJacobian` |
| 15 | Singularidades: de brazo, de muñeca, de codo | `yoshikawa`, `conditionNumber` y los tests `Singularities` |
| 15 | Elipsoide de manipulabilidad, medida de Yoshikawa | `yoshikawa`; lo publica `manipulability_node` |
| 15 | Inversa amortiguada y pseudo-inversa cerca de una singularidad | Lo que hacen por dentro los solvers de IK de MoveIt; consideradas y deliberadamente no usadas a nivel de celda, ver ADR-009 |
| 15 | Carga nominal, pieza mas herramienta | Presupuestada en la auditoria en 0,575 kg de los 5 kg del UR5e |
| 15 | Wrenches, y la transpuesta del Jacobiano que los lleva a torques | Sin implementar; calculada a mano en la auditoria |
| 15 | Resolved-rate motion control | MoveIt Servo, accesible por el argumento `launch_servo` |
| 3 | Camino versus trayectoria | `AddTimeOptimalParameterization`: OMPL devuelve el camino, el adaptador le pone tiempo |
| 7 | Hojas de ruta probabilísticas, PRM con A* | RRTConnect: la misma familia de muestreo, sobre el espacio de configuración en vez de un plano de planta |
| 2 | Espacio de configuración | Por qué UR limita el codo a la mitad; ver hallazgo 2 |
| 15 §4 | Lazos anidados de posición y velocidad, PID con feedforward | `scaled_joint_trajectory_controller`; `gz_ros2_control` loguea `position_proportional_gain = 0.1`, la ganancia P del lazo externo |
| 15 §5 | τ = M(q)q̈ + C(q,q̇)q̇ + G(q) + F | Lo que integra Gazebo. *View inertia* de Gazebo dibuja los términos de M(q) |
| 15 §5 | Capacidad de carga | Milestone 4, cuando un objeto agarrado cambia la inercia que ven las articulaciones |
| 1 | Dimensionamiento de motores, relaciones de caja | No se modela: `gz_ros2_control` comanda posiciones articulares directamente |

## Lo que la teoría encontró

### 1. La simulación arranca en una singularidad

Medido en la configuración en la que `gz_ros2_control` arranca el brazo:

| configuración | det(J) | Yoshikawa | cond(J) |
|---|---|---|---|
| arranque: `[0, -1,57, 0, -1,57, 0, 0]` | 0,000000 | 0,000000 | > 1e8 |
| la misma, con `wrist_2` en -90° | 0,100345 | 0,100345 | 10,4 |
| pose de home (ADR-005) | 0,103207 | 0,103207 | 8,69 |
| brazo estirado, codo en 0 | 0,000000 | 0,000000 | > 1e8 |
| arranque en exactamente -π/2 en vez de -1,57 | 0,000000 | 0,000000 | infinito, rango 3 de 6 |

La clase 15 nombra tres tipos de singularidad, y la pose de arranque es dos de
ellas a la vez. Una singularidad de muñeca es la configuración donde se alinean
los ejes 4 y 6, que es el eje 5 en cero; en un UR el eje 5 es `wrist_2_joint`, y
arranca en cero. Una singularidad de codo es el brazo estirado, que es
`elbow_joint` en cero, y también arranca en cero. La cuarta fila de la tabla
mide esa segunda por separado. La primera fila tiene las dos.

Dos a la vez cuestan más que cualquiera de las dos sola. En la pose exacta,
cuatro de los seis ejes articulares son mutuamente paralelos y los dos restantes
son paralelos entre sí, así que seis articulaciones abarcan dos direcciones y el
rango del Jacobiano cae a 3 de 6. Se pierden tres grados de libertad
cartesianos, no uno. La singularidad de muñeca sola cuesta rango 5; la de codo
sola cuesta rango 4.

Mover `wrist_2` sola lleva la medida de cero a 0,100, lo que parece una cura
completa y no lo es. Levanta la degeneración de muñeca y deja la de codo, que es
el motivo por el que la pose de home que eligió el ADR-005 mueve también el
codo.

El número de condición de la primera fila es grande y finito donde una
singularidad verdadera daría infinito. El motivo no está en la medición sino en
la descripción de fábrica: sus posiciones iniciales son `-1,57`, que es π/2
redondeado a dos decimales. El brazo arranca a **0,0456 grados** de la
singularidad, lo bastante cerca para que el determinante se anule con seis
decimales y lo bastante lejos para que el número de condición quede finito.

El ADR-005 registra qué hace la celda al respecto, y su enmienda del 2026-12-25
lleva estas correcciones. El ADR-009 registra por qué la celda se niega cerca de
una singularidad en vez de amortiguar a través de ella.

### 2. El espacio de configuración decide un parámetro de producción

El `joint_limits.yaml` del UR5e en `ur_description` limita `elbow_joint` a la
mitad de su recorrido mecánico a propósito. El comentario da el motivo: el hombro
bloquea físicamente al codo más allá de aproximadamente ±π, lo que parte el
espacio de búsqueda en dos componentes sin camino entre ellos, y la
planificación se rompe.

Eso es el espacio de configuración de la clase 2 y la conectividad de grafos de
la clase 7 fijando un parámetro dentro de un driver industrial publicado.

### 3. El planificador es el planificador de la materia

El log muestra a OMPL cargando RRTConnect. La clase 7 enseña PRM: sembrar nodos
al azar, conectar los pares cuya recta no cruza ningún obstáculo, y después
buscar en el grafo con A*. RRTConnect hace crecer árboles en vez de sembrar una
hoja de ruta, y trabaja sobre los seis ángulos articulares del brazo en vez de un
plano de planta, pero es la misma respuesta al mismo problema: cuando el espacio
es demasiado grande para grillarlo y no hay buena heurística, se lo muestrea.

### 4. Los estados con nombre que trae el robot son singulares

El SRDF de `ur_moveit_config` define dos estados de grupo con nombre. Medidos:

| estado | articulaciones | Yoshikawa |
|---|---|---|
| `home` | `[0, -1,5707, 0, 0, 0, 0]` | 0,00000 |
| `up` | `[0, -1,5707, 0, -1,5707, 0, 0]` | 0,00000 |
| `test_configuration` | | 0,07559 |
| el nuestro, ADR-005 | | 0,10321 |

Los dos tienen rango deficiente. `up` es la configuración en la que arranca la
simulación. `home` es lo obvio para pedirle a un planificador, y pedirlo cae en
una singularidad distinta en vez de en ninguna. Sólo `test_configuration` sirve.

## Términos

- **Denavit-Hartenberg** — convención de cuatro parámetros por eslabón (d, a, α,
  θ) para describir una cadena serie con la menor cantidad de números que la
  determinan.
- **Jacobiano** — la matriz que mapea velocidad articular a velocidad lineal y
  angular de la herramienta. Las filas son grados de libertad cartesianos, las
  columnas son articulaciones.
- **Singularidad** — configuración donde el Jacobiano pierde rango, con lo que
  alguna dirección cartesiana se vuelve inalcanzable a velocidad articular
  finita.
- **Manipulabilidad (Yoshikawa)** — √det(J Jᵀ), el volumen del elipsoide de
  velocidad. Cero exactamente en una singularidad.
- **Número de condición** — σ_max / σ_min del Jacobiano. Cuán lejos de una esfera
  está el elipsoide de velocidad. Tanto él como la medida de Yoshikawa son
  aproximaciones escalares de algo direccional, y pueden discrepar; ver el
  ADR-007. Cuando se conoce la dirección del movimiento, se resuelven las
  velocidades articulares en vez de aproximar.
- **Espacio de configuración** — el espacio de los valores articulares. Un
  planificador busca acá, no en el espacio de trabajo.
- **Wrench** — una fuerza y un momento en un solo vector de seis componentes. Jᵀ
  mapea un wrench en la herramienta a pares en las articulaciones.

## Lo que la materia cubre y este proyecto no

A propósito, y conviene poder explicar por qué en una entrevista:

- **Dinámica y control por par.** Las clases 3, 5 y 15 §5 construyen hasta
  computed torque y feedforward torque control. Esta celda comanda *posiciones*
  articulares, así que la ecuación del manipulador es problema de Gazebo. Agregar
  un controlador sobre la interfaz de esfuerzo sería el paso natural, y tendría
  que ser en C++.
- **Robots móviles.** Locomoción, odometría, filtro de Kalman y evitación de
  obstáculos (clases 1, 9, 10) son otra máquina. El contenido de planificación de
  la clase 7 sí se traslada; el resto no.
- **Percepción.** Clase 9. El log de `move_group` ya se queja de que no hay
  plugin de sensor 3D configurado para actualizar el octomap. Una cámara de
  profundidad en Gazebo alimentando la escena de planificación cerraría esa
  brecha.
- **Modelado por Lagrange.** Clase 5. `ur_description` trae las inercias, así que
  el modelo viene dado en vez de derivado.
