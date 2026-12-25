# Auditoría contra la cátedra

*2026-12-25 · [English](Course-audit)*

Todo lo construido hasta acá, contrastado contra las clases de Introducción a
la Robótica. Las que pesan sobre este proyecto son la 2 (pose y espacio de
configuración), la 3 (tiempo y movimiento, construcción de trayectorias), la 6
(arquitecturas de control), la 9 (evitación de obstáculos) y sobre todo la 15
(manipuladores industriales), que cubre cinemática de manipuladores, Jacobiano,
modelo de articulación y control de manipuladores.

El método fue reimplementar la cinemática de la celda por separado en NumPy y
contrastarla contra lo que el proyecto ya tenía registrado. Reproduce el nodo
en C++ exactamente, con cinco decimales, tanto en la pose de casa como en la de
arranque. Todo lo que sigue se apoya en esa coincidencia.

## Lo que se sostiene

**Denavit-Hartenberg, cinemática directa y Jacobiano geométrico.** La clase 15
presenta DH como el procedimiento para obtener una representación mínima de
orientación y traslación en cadenas serie, y el Jacobiano como el mapeo de
velocidad articular a velocidad lineal y angular. Las dos cosas están
implementadas en `cell_kinematics` a partir de los parámetros oficiales del
UR5e, sin ninguna biblioteca detrás.

**La definición de singularidad, demostrada con números.** La clase dice que en
una singularidad, a una velocidad cartesiana finita puede corresponderle una
velocidad articular infinita. El proyecto midió exactamente eso: descender a
5 cm/s desde la pose de arranque no tiene solución exacta, y la de mínimos
cuadrados pide unos 136000 rad/s, cerca de cuarenta mil veces el límite
articular. Es la frase de la clase convertida en un número.

**Las dos medidas de manipulabilidad, y son las correctas.** La clase 15 nombra
exactamente dos escalares que resumen el elipsoide de velocidad: la relación
entre su radio mayor y su radio menor, y la medida de Yoshikawa proporcional a
su volumen. `cell_kinematics` calcula las dos.

**Que el costo de una singularidad es direccional.** El glosario decía que el
número de condición predice una explosión de velocidad articular. Se corrigió
después de medir un caso donde el número de condición sube mientras el costo
real sigue bajando. La clase 15 hace el mismo señalamiento por su cuenta, con
el ejemplo del Puma 560 y la aclaración de que cerca de la singularidad las
velocidades articulares se disparan "pero no para todos los movimientos
posibles". La corrección estaba bien y la cátedra lo dice.

**Resolved-rate motion control.** La clase lo presenta como el método simple
para generar movimientos rectilíneos a partir del Jacobiano inverso. El
descenso es una recta, y el análisis de costo detrás de negarse a iniciarlo por
debajo de un piso de manipulabilidad es el costo exacto de ese método.

**Camino contra trayectoria.** La clase 3 define camino como una secuencia
ordenada de puntos en el espacio y trayectoria como la misma secuencia con una
marca temporal en cada punto, y exige que una trayectoria sea suave.
`/compute_cartesian_path` devuelve un camino, que MoveIt después pone en el
tiempo. La nomenclatura del proyecto respeta la distinción.

## Lo que la auditoría cambia

### 1. La pose de arranque no es una singularidad de muñeca. Son tres alineaciones a la vez

El proyecto registró la pose en la que arranca Gazebo como una singularidad de
muñeca, porque `wrist_2_joint` vale cero y la clase define la singularidad de
muñeca como los ejes 4 y 6 en línea. Es cierto e incompleto.

En la pose exacta, cuatro de los seis ejes articulares son mutuamente
paralelos, y los dos restantes son paralelos entre sí:

```
eje 1: [0, 0, 1]      eje 4: [0, -1, 0]
eje 2: [0, -1, 0]     eje 5: [0, 0, 1]
eje 3: [0, -1, 0]     eje 6: [0, -1, 0]
```

Seis articulaciones colapsan sobre dos direcciones distintas. El rango del
Jacobiano es **3 de 6**, o sea que se pierden tres grados de libertad y no uno.
La configuración cumple a la vez la condición de muñeca de la cátedra, eje 5 en
cero, y la de codo, el brazo estirado con `elbow_joint` en cero. La única que
no se cumple es la de brazo, porque el centro de muñeca queda a 133 mm del
eje 1.

Para comparar: la singularidad de muñeca sola cuesta rango 5, y la de codo sola
cuesta rango 4.

### 2. Por qué el número de condición medido dio 2.1e11 y no infinito

El proyecto registró un índice de Yoshikawa de 0.00000 y un número de condición
de 2.1e11 en el arranque, y nunca explicó el segundo número. Una singularidad
verdadera tiene número de condición infinito.

La explicación está en la descripción de fábrica. `ur_gz.ros2_control.xacro`
fija las posiciones iniciales en **-1.57**, que es pi/2 redondeado a dos
decimales, no pi/2. La diferencia es 0.0008 rad, o sea **0.0456 grados**. El
robot no arranca en la singularidad. Arranca a una veinteava parte de un grado
de ella, lo bastante cerca para que el determinante se anule con cinco
decimales y lo bastante lejos para que el número de condición quede finito y
enorme.

### 3. El ADR-005 se queda corto por 133 mm

El ADR-005 registra que la pose de casa deja la herramienta a 0.600 m adelante
y 0.342 m arriba. La herramienta está además **0.133 m al costado**, que es
exactamente `d4`, el desplazamiento lateral de la muñeca del UR.

Es una propiedad del robot, no un error de la pose. Un UR5e con
`shoulder_pan_joint` en cero no puede poner su herramienta sobre el plano
propio de la base. La pieza está en y igual a cero, así que toda aproximación
incluyó siempre un movimiento lateral que la documentación nunca mencionó.

### 4. Nunca se hizo el presupuesto de carga

La clase 15 dice que la carga nominal está constituida por el peso de la pieza
más el peso propio de la herramienta montada sobre la brida. El proyecto agregó
una pinza y una pieza sin sumar jamás.

```
pinza     palma 0.350 + dos dedos 0.050   0.450 kg
pieza     cubo de 50 mm a 1000 kg/m3      0.125 kg
total en la brida                         0.575 kg
carga nominal del UR5e                    5.000 kg   ->  11.5 % usado
```

Pasa con comodidad. La clase también advierte que la masa agregada cuesta dos
veces, una en inercia y otra en compensación de gravedad, lo que conviene tener
presente antes de que la pinza crezca.

### 5. La relación de fuerzas está en la cátedra y falta en el proyecto

La clase 15 le dedica una sección a los wrenches y dice que la transpuesta del
Jacobiano transforma un wrench aplicado en el extremo en torques y fuerzas en
las articulaciones. El proyecto calcula el Jacobiano y nunca usa su
transpuesta.

Agregado acá como verificación y no como código, en la pose de casa con el cubo
sujetado:

```
shoulder_pan     0.000 Nm   de 150    0.00 %
shoulder_lift    3.311 Nm   de 150    2.21 %
elbow            2.491 Nm   de 150    1.66 %
wrist_1          0.354 Nm   de  28    1.26 %
wrist_2          0.000 Nm   de  28    0.00 %
wrist_3         -0.000 Nm   de  28    0.00 %
```

Diez líneas en `cell_kinematics` convertirían esto en una medición en vivo al
lado de la de manipulabilidad, y responde una pregunta industrial directa.

### 6. Los remedios de la cátedra para la singularidad no son los del proyecto

La clase 15 enumera tres formas estándar de arreglárselas cuando el Jacobiano
no se puede invertir. Amortiguar la inversa sumando una constante pequeña a la
diagonal, lo que impone un piso al determinante a cambio de un error que un
lazo cerrado puede absorber. Usar la pseudo-inversa. O borrar las columnas
linealmente dependientes y tratar al brazo como sub-actuado.

El proyecto no implementa ninguna. Su estrategia es negarse: medir la
manipulabilidad y rehusar iniciar un movimiento rectilíneo por debajo de un
piso.

Para una celda de pick and place eso es defendible, y discutiblemente mejor que
amortiguar, porque una solución amortiguada cerca de una singularidad igual
mueve la herramienta a un lugar distinto del que se le pidió. Pero el
repositorio nunca deja constancia de que los remedios estándar se hayan
considerado, y para cualquiera que venga de esta materia eso se lee como un
olvido y no como una decisión. Hace falta un ADR.

### 7. El suavizado de trayectorias está delegado, y hay que decirlo

La clase 3 enseña polinomios de quinto orden y `lspb` para trayectorias suaves
en una dimensión, y la combinación de interpolación de transformaciones
homogéneas con un polinomio para movimiento cartesiano. El proyecto no escribe
nada de eso porque MoveIt hace la parametrización temporal. Es la decisión
correcta y es invisible en el repositorio, así que se lee como un tema salteado
en vez de uno delegado.

### 8. La cátedra dice TCP, y el repositorio nunca

La clase 15 introduce el Tool Center Point por su nombre. `grasp_link` es el
TCP. La palabra no aparece en ninguna parte del proyecto.

### 9. La arquitectura tiene nombre en la cátedra, y el proyecto no lo usa

La clase 6 organiza las arquitecturas de control en jerárquicas, construidas
sobre SENSE-PLAN-ACT, reactivas, sobre SENSE-ACT, e híbridas. La celda es
puramente jerárquica y deliberativa, bajo supuesto de mundo cerrado: la pose de
la pieza se conoce de antemano, todo movimiento se planifica antes de
ejecutarse, y nada reacciona.

La clase nombra la desventaja de ese paradigma como que todo tiene que pasar
por una planificación. Esa es exactamente la exposición de esta celda, y es de
lo que el único `CONTROL_FAILED` observado fue un síntoma. Decirlo en la página
de arquitectura, con el vocabulario de la cátedra, no cuesta nada y ubica el
diseño.

### 10. El control de articulación acá es una caja negra

La clase 15 dedica una sección al control de articulación, lazos anidados con
un lazo interno de velocidad PI o PID y uno externo de posición, con
feedforward para bajar las ganancias. El proyecto configura
`scaled_joint_trajectory_controller` y nunca mira adentro. Es un límite
razonable para una celda de simulación y conviene enunciarlo como límite en vez
de dejarlo como silencio.

### 11. El proyecto es cinemático, y cruza a la dinámica en el agarre

La ecuación de manipulador de la clase 15 tiene términos de inercia, Coriolis,
gravedad y fricción. Todo en este proyecto hasta la pieza era puramente
cinemático. Las primeras magnitudes dinámicas que aparecen son el tensor de
inercia del cubo, calculado a partir de sus propias dimensiones y densidad, y
los 50 N de esfuerzo de la pinza. El agarre es donde esta celda deja de ser un
ejercicio de cinemática, y vale la pena decirlo en voz alta en vez de dejar que
pase sin que nadie lo note.

## Qué hacer con esto

Corregir el ADR-005 con el desplazamiento lateral. Corregir la afirmación sobre
la singularidad donde diga muñeca, acá, en el mapa de la teoría y en el
glosario. Agregar el presupuesto de carga y la verificación de torques a
`cell_kinematics`. Escribir un ADR por haber elegido negarse en vez de la
inversa amortiguada. Nombrar la arquitectura como jerárquica en la página de
arquitectura. Usar la palabra TCP.

Nada de esto cambia una línea de código que funcione. Todo cambia lo que el
repositorio afirma, que para un portfolio es la parte que se lee.
