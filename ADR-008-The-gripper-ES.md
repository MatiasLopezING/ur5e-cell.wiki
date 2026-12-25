# ADR-008 — Una pinza que la celda pueda cerrar de verdad

*Estado: aceptado · 2026-12-25 · [English](ADR-008-The-gripper)*

## Contexto

Todo lo anterior movía un brazo que no tenía nada en la punta. La celda sabía
planificar esquivando una pieza, detenerse encima de ella y descender en línea
recta, pero no podía levantar nada porque no había con qué. Una pinza es lo que
convierte una demostración de movimientos en una celda.

La pinza tiene que hacer dos cosas fáciles de enunciar y no tan fáciles de
conseguir: sostener una pieza contra la gravedad en simulación, y comandarse
por una interfaz que MoveIt ya hable, para que darle el efector final a MoveIt
más adelante no cueste nada.

## Decisión

Una pinza de mordaza paralela propia, en xacro, con dos dedos prismáticos. Un
dedo se comanda y el otro es un `mimic` suyo en el URDF. La maneja
`position_controllers/GripperActionController`, que habla
`control_msgs/action/GripperCommand`.

El valor de la articulación de un dedo es su media apertura en metros, medida
desde la línea central **hasta la cara de agarre**. La apertura es el doble.
Sostener un cubo de 50 mm se comanda entonces como `0.025`, y apretarlo como un
poco menos.

`allow_stalling` está activado.

## Por qué no una Robotiq 2F-85

Era la opción obvia y es la equivocada acá, por dos razones independientes.

`ros2_robotiq_gripper` no tiene release para Jazzy, solo fuente.

Más de fondo: las mordazas de la 2F-85 van con un mecanismo de cuatro barras,
que es una cadena cinemática cerrada. `ros2_control` soporta cadenas en serie
más articulaciones mimic y nada más, así que el mecanismo hay que aproximarlo
igual, se haga lo que se haga. Esas aproximaciones son justamente las que la
hacen famosa en simulación, donde las mordazas tiemblan, atraviesan piezas o no
sostienen nada.

Una mordaza prismática es la simulación honesta de una pinza, en vez de la
imitación pobre de una pinza concreta, y además es lo que son muchísimas pinzas
industriales reales.

## Por qué una articulación comandada y una seguidora

No fue una preferencia. Los dos controladores de pinza que vienen en
`ros2_controllers`, `position_controllers/GripperActionController` y el de
`parallel_gripper_controller`, declaran `joint` como un string suelto, no como
un arreglo. Un controlador maneja una articulación. Una pinza simétrica de dos
dedos tiene que ser entonces una líder y una seguidora, que es para lo que
existe `<mimic>`. La seguidora lleva interfaces de estado y ninguna de comando,
como `ros2_control` exige de una articulación mimic.

## El riesgo que esto trajo, y cómo se resolvió

Las restricciones mimic en Gazebo solo las soporta bullet-featherstone. DART,
que es el motor por defecto de Harmonic, no puede aplicar las fuerzas de
reacción en ambos sentidos y se niega a crear la restricción, imprimiendo un
error al intentarlo. Un mantenedor de `gz_ros2_control` afirma que el plugin
maneja las articulaciones mimic por su cuenta y que ese error se puede ignorar,
pero la discusión nunca lo confirma para esta combinación de versiones.

Así que se midió en vez de suponerlo. Con Jazzy, Harmonic y DART, comandando la
pinza a una media apertura de 0.010:

```
left_finger_joint:  0.0100
right_finger_joint: 0.0100
diferencia: 0.00 mm
```

La seguidora copia a la líder exactamente. `gz_ros2_control` la mueve a nivel
del plugin, la restricción mimic del motor de física no hace falta, y no hay
que cambiar de motor. La alternativa de bullet-featherstone queda documentada
acá por si alguna versión futura mueve el manejo al motor.

## Por qué allow_stalling está activado

Es el parámetro que hace que agarrar funcione, y no es evidente.

Una pinza que cierra sobre una pieza nunca llega a la posición que se le
comandó: la pieza la frena antes. Con `allow_stalling` apagado, la acción
espera una posición que no puede llegar nunca y después reporta fallo sobre un
agarre que en realidad salió bien. Con él encendido, el controlador vigila la
velocidad del dedo, y una vez que el dedo estuvo por debajo de
`stall_velocity_threshold` durante `stall_timeout`, reporta éxito.

Un atascamiento no es una falla en una pinza. Es la evidencia de que hay algo
sujetado.

## Consecuencias

**Se mueve el punto al que apuntan los movimientos.** Todos los movimientos de
esta celda hasta acá se planificaban a `tool0`, lo que era razonable mientras
no había herramienta. Con pinza, el punto que importa es `grasp_link`, el marco
entre las mordazas, 60 mm más allá de la brida. Hay que reapuntar la
aproximación y el descenso, y una vez hecho, el descenso va al **centro** de la
pieza en vez de a su cara superior, porque el centro es donde agarra una
mordaza paralela.

**La celda ya no arranca en singularidad.** Escribir nuestra propia descripción
de nivel superior hizo que los `initial_positions` del brazo pasaran a ser
nuestros. El valor de fábrica en `ur_gz.ros2_control.xacro` deja
`wrist_2_joint` en cero, lo que alinea los ejes de las articulaciones 4 y 6: la
singularidad de muñeca medida en el ADR-005 con un índice de Yoshikawa de
0.00000 y un número de condición de 2.1e11. Ahora la celda arranca en la pose
que eligió el ADR-005. Diagnosticarlo valía la pena; nacer ahí cada vez, no.

**Todavía no es seguro planificar contra esta descripción.** La pinza agrega
eslabones de los que la configuración de MoveIt de fábrica nunca oyó hablar, así
que MoveIt metería los dedos derecho a través de la pieza. La celda necesita su
propio SRDF antes de usar la descripción nueva para planificar. Hasta entonces,
`sim_gazebo.launch.py` y `moveit.launch.py` siguen usando el brazo de fábrica.

## Una trampa que conviene dejar anotada

El primer lanzamiento de la descripción nueva falló con un mensaje sobre
`robot_description` que no se podía leer como YAML, sin nada que indicara dónde
mirar.

La causa eran dos puntos seguidos de un espacio dentro de un comentario XML.
Los launch pasan el URDF expandido directo a un parámetro de nodo, y
`launch_ros` infiere el tipo de ese parámetro intentando leer el valor como
YAML primero. Una línea como `The cell: a UR5e with a gripper` parece el
comienzo de un mapeo YAML, el parseo falla, y el error nombra un parámetro en
vez de un comentario. Las descripciones de fábrica nunca lo pisan porque sus
comentarios, de casualidad, no tienen esa combinación. Dos puntos al final de
la línea lo producen también.

Un doble guión dentro de un comentario XML es ilegal por razones no
relacionadas, y cayó la misma tarde.

`cell_description` ahora corre cuatro chequeos sobre cada `.xacro` en cada
build: XML bien formado, sin doble guión, sin ninguna línea que parezca el
comienzo de un mapeo YAML, y que el archivo sobreviva al mismo sondeo YAML que
hace el launch. Las dos trampas pasaron de ser tardes perdidas a regresiones
que rompen el build.
