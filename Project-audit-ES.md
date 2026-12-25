# Auditoría del proyecto

*2026-12-25 · [English](Project-audit)*

Una revisión del repositorio en sí y no de la teoría detrás: qué está conectado
con qué, qué está testeado, qué afirman los documentos y si el código les da la
razón. Leído contra el árbol en el commit `7e1d5c1`.

## Lo que está sano

Las dependencias coinciden con la realidad. Todo módulo que `cell_task`
importa está declarado en su `package.xml`, y no hay nada declarado que no se
importe.

No hay configuración muerta. Toda clave de `cell.yaml` la lee un nodo que la
declara, y los parámetros que no están en el archivo tienen defaults
deliberados.

Todo módulo puro tiene tests. Diez de diez, y la lógica pura está realmente
libre de ROS, así que la suite corre en milisegundos.

Los tests de launch cubren todos los archivos sin nombrar ninguno. Recorren el
directorio con un glob, así que un launch agregado mañana queda testeado
mañana y no cuando alguien se acuerde de listarlo. Durante esta auditoría lo
leí mal y lo di por vacío, porque buscar los nombres de los launch dentro del
test no encuentra ninguno. El diseño es mejor que el que habría pasado esa
búsqueda.

El historial se lee bien. Dieciséis commits, cada uno una cosa hecha, con
mensajes que explican por qué y no qué.

## Lo que está roto o falta

### 1. La configuración de MoveIt se escribió y nunca se integró

`cell_moveit_config` existe como paquete entregado y no está en el
repositorio. Nada en `src/` lleva el SRDF propio de la celda.

Esto no es un cabo suelto, es el que sostiene todo lo demás. La pinza está en
la descripción del robot y es invisible para el planificador, que no tiene
matriz de colisiones para `gripper_palm`, `left_finger` ni `right_finger`, y
planifica a `tool0` en vez de al marco entre las mordazas. Hasta que esto
entre, la pinza no sirve para nada de lo que hace MoveIt.

### 2. La capa de tarea es huérfana

`task.py` tiene la máquina de estados del pick and place, está bien testeada, y
**nada la ejecuta**. Su entry point en `setup.py` sigue comentado, y los tres
movimientos que la celda sabe hacer son nodos sueltos que se lanzan a mano, uno
por terminal.

Dos detalles de adentro se despegaron de la celda de afuera. Su docstring
remite a `node.py` como la capa fina que la conecta con MoveIt; ese archivo no
existe. Y su secuencia va IDLE, LOCATE, APPROACH, DESCEND, **sin paso de
HOME**, en una celda que tiene nodo de homing y un ADR entero sobre a qué pose
ir.

El hito 4 es la capa de tarea manejando un ciclo completo. Esta es la distancia
entre tener las piezas y tener la celda.

### 3. La escena de planificación y la simulación no coinciden, en los dos sentidos

El obstáculo que agrega `scene_node` es una pared de 0,08 por 0,60 por 0,40
metros en x igual a 0,45. Nada la spawnea en Gazebo. El planificador esquiva
una pared que no está, lo que era el punto en el hito 3 cuando la demostración
vivía en RViz, y es una divergencia ahora que los movimientos se ejecutan
contra física.

En el otro sentido, solo `approach_node` agrega la pieza a la escena de
planificación. `descent_node` no. Corrido solo contra un `move_group` recién
levantado, el descenso calcula un camino cartesiano con `avoid_collisions` en
verdadero contra una escena que no contiene el cubo.

Eso además socava una justificación escrita dentro del descenso. El centímetro
de holgura sobre la cara superior está documentado como necesario porque tocar
es colisionar y la evitación de colisiones rechazaría el último paso. Ese
razonamiento solo vale si la aproximación corrió antes y dejó la pieza en la
escena. La holgura sigue siendo el número correcto, por la razón física de que
la brida de una pinza se detiene por encima de la pieza, pero el motivo
enunciado es condicional de un modo que el comentario no admite.

### 4. Un cuarto del nodo de descenso es copia del de aproximación

Setenta de las doscientas setenta y una líneas útiles de `approach_node.py`
aparecen idénticas en `descent_node.py`. `_spin_for`, `_describe` y la tabla de
nombres de error están en los tres nodos de movimiento.

Esto ya costó algo. El bug de `_spin_for`, donde un plazo calculado con el
reloj del nodo vencía al instante bajo tiempo simulado, hubo que arreglarlo en
dos archivos porque existía en dos archivos. Una tercera copia está en
`home_node.py`.

La forma que el código está pidiendo es una clase base chica, con la guarda de
manipulabilidad, la espera por reloj de pared, la tabla de errores y el
andamiaje de resultados de acción, dejando a cada nodo de movimiento solo con
la meta que arma y aquello para lo que existe.

### 5. El README dejó de ser cierto alrededor del hito 3

No menciona la pinza, la pieza, `cell_description`, `cell_gazebo.launch.py`, ni
los ADR-007, ADR-008 y ADR-009. Su tabla de hitos muestra el 3 hecho y el 4
como próximo, donde la wiki ya dice que el 4 está en progreso. Su lista de
comandos termina en `manipulability.launch.py`.

El README es lo primero y muchas veces lo único que ve quien abre un
repositorio de portfolio. Hoy es una descripción exacta del proyecto tal como
estaba hace varios días.

### 6. Dos nombres para dos cajas distintas, y ninguno lo dice

`scene_node` trabaja con `box_name`, `box_size` y `box_centre`. Los nodos de
movimiento trabajan con `object_name`, `object_size` y `object_centre`. Son
cosas genuinamente distintas, un obstáculo y una pieza, y nada en los nombres
dice cuál es cuál. `obstacle_` y `workpiece_` llevarían la distinción que el
código ya hace.

### 7. Dependencias de lint que nunca corren

`cell_task/package.xml` declara `ament_copyright`, `ament_flake8` y
`ament_pep257` como dependencias de test. Ningún archivo de test invoca a
ninguna, así que ninguna corre. El paquete declara un estándar de formato que
no verifica.

O entran los tres tests de lint, o salen las tres declaraciones. Declararlas y
no correrlas es la única de las tres opciones que engaña.

### 8. Sobras

`src/cell_bringup/config/.gitkeep` está al lado de `cell.yaml` y ya no sostiene
ningún directorio vacío. `src/cell_bringup/rviz/.gitkeep` todavía sí, y el
paquete instala un directorio `rviz` vacío.

## Qué hacer, en orden

Integrar `cell_moveit_config`, porque nada de lo demás sobre la pinza importa
hasta que el planificador pueda verla.

Agregar la pieza a la escena de planificación también desde el descenso, o
mejor, desde un solo lugar que sea dueño de la escena, y corregir el comentario
que justifica la holgura.

Decidir para qué está la pared. O spawnearla en Gazebo para que los dos mundos
coincidan, o moverla detrás de un argumento de launch apagado por defecto y
decir en la página de arquitectura que existe para la demostración en RViz.

Sacar el comportamiento compartido a una clase base, que es además el arreglo
del próximo `_spin_for`.

Conectar `task.py` a los nodos, darle un paso de HOME y borrar la referencia a
`node.py`. Eso es el hito 4.

Reescribir el README.

Renombrar `box_` a `obstacle_`, resolver la cuestión del lint, sacar los
`.gitkeep` que sobran.
