# ADR-009 — Negarse cerca de una singularidad en vez de amortiguar a través de ella

*Estado: aceptado · 2026-12-25 · [English](ADR-009-Refusing-near-a-singularity)*

## Contexto

La clase 15 de la materia enumera tres formas estándar de arreglárselas cuando
el Jacobiano no se puede invertir.

Amortiguar la inversa, sumando una constante pequeña a la diagonal. Eso impone
un piso al determinante y mantiene al brazo moviéndose a través de la
singularidad, a cambio de un error en las velocidades articulares calculadas
que un lazo cerrado de posición puede absorber.

Usar la pseudo-inversa, que devuelve la solución de mínimos cuadrados cuando no
existe una exacta.

Borrar las columnas linealmente dependientes, lo que bloquea las articulaciones
correspondientes y trata al brazo como sub-actuado.

Esta celda no implementa ninguna, y hasta la auditoría el repositorio nunca
dijo por qué. Eso se lee como un olvido en vez de una decisión, que es peor que
cualquiera de las dos.

## Decisión

La celda mide su propia manipulabilidad y **se niega** a iniciar un movimiento
rectilíneo cuando el índice de Yoshikawa está por debajo de un piso
configurado. No amortigua, no cae a mínimos cuadrados y no bloquea
articulaciones.

Una negativa se reporta con el motivo y los números medidos, y el brazo no se
mueve.

## Por qué

**Una solución amortiguada igual mueve la herramienta, solo que no a donde se
le dijo.** Ese es justamente el punto de amortiguar, y es el intercambio
correcto en una tarea cuyo camino tiene que continuar a través de una
singularidad; un cordón de soldadura continuo es el caso clásico. Las tareas de
esta celda no son así. Desciende sobre una pieza, cierra sobre ella y la
levanta. Un error de posición silencioso mientras se transporta una pieza sobre
el área de trabajo es un desenlace peor que una parada, porque nada aguas abajo
lo nota.

**El costo acá no es marginal, son cuatro órdenes de magnitud.** Desde la
configuración de arranque, un descenso a 5 cm/s no tiene solución exacta, y la
de mínimos cuadrados pide unos 136000 rad/s, cerca de cuarenta mil veces el
límite articular. Ahí no hay nada que rescatar. Desde la pose de casa el mismo
descenso cuesta alrededor del 3 % del límite de la articulación más rápida. La
celda está o en una configuración donde el movimiento es barato o en una donde
es imposible, y muy poco de su rango útil queda en el medio.

**El lazo que habría que amortiguar no es nuestro.** La recta la resuelve el
servicio de camino cartesiano de MoveIt, punto por punto, a través del plugin
de cinemática que esté configurado. Amortiguarlo significaría reemplazar el
solver, no agregar un término. Negarse es algo que esta celda puede hacer con
honestidad en su propio nivel.

**Una negativa es recuperable y una falla silenciosa no.** La celda conoce una
pose bien condicionada, porque el ADR-005 eligió una y la midió. Cuando un
movimiento se rechaza, ir a casa y reintentar es un remedio real. No existe
nada equivalente para una trayectoria que se ejecutó con un error que nadie
advirtió.

## Consecuencias

La celda no puede ejecutar un movimiento que requiera pasar por una
singularidad o muy cerca de ella. Va a detenerse y decirlo. Para una celda de
pick and place ese es el comportamiento buscado, y para una tarea que
genuinamente necesite atravesar una, esta decisión habría que revisarla y
agregar amortiguamiento.

El piso es un número configurado y no uno derivado. Hoy está bastante por
debajo de los valores medidos en cualquier parte de la región de trabajo y
bastante por encima de cero, lo que lo hace una guarda contra el caso
degenerado antes que un umbral ajustado. Si la región de trabajo alguna vez se
extiende hacia el borde del espacio alcanzable, el piso habrá que medirlo en
vez de estimarlo.

La guarda depende de que el nodo de manipulabilidad esté publicando. Cuando no
hay nada publicando, los nodos de movimiento avisan y siguen, lo que es
deliberado para que la celda siga siendo usable sin la medición, pero significa
que la guarda está presente solo en la medida en que lo esté el nodo.
