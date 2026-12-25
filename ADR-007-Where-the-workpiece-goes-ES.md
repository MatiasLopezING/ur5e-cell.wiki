> [English version](ADR-007-Where-the-workpiece-goes)

# ADR-007: La pieza va donde el descenso sale barato

- **Estado**: aceptada
- **Fecha**: 2026-12-25

## Contexto

El ciclo de pick-and-place necesita algo que agarrar y un lugar de donde
agarrarlo. Dónde no es cuestión de gusto. El paso `DESCEND` es una recta en
espacio cartesiano, que se resuelve con el Jacobiano inverso, así que las
velocidades articulares que pide dependen por entero de la configuración en la
que esté el brazo al empezar. Poné el objeto donde el brazo llega mal y el
movimiento es inservible aunque el planificador lo haya encontrado.

Había dos medidas escalares a mano, y no coincidían.

| objeto a | Yoshikawa | número de condición |
|---|---|---|
| 0,35 m | 0,028 | 12,05 |
| 0,45 m | 0,053 | 8,42 |
| 0,55 m | 0,080 | 7,35 |
| 0,60 m | 0,093 | 7,52 |
| 0,70 m | 0,114 | 8,57 |

La medida de Yoshikawa sube hasta el final. El número de condición tiene un
mínimo cerca de 0,55 m y vuelve a trepar. No pueden ser las dos el criterio.

## Decisión

No lo es ninguna. Las dos son resúmenes escalares de algo direccional, y acá la
pregunta tiene dirección: hacia abajo. Así que el costo se calculó en vez de
aproximarse, resolviendo `q̇ = J⁻¹ν` para un descenso de cinco centímetros por
segundo y tomando la articulación más exigida, como fracción del límite del
UR5e de 180 grados por segundo.

| objeto a | bajar a 5 cm/s cuesta |
|---|---|
| 0,35 m | 7,1 % del límite |
| 0,45 m | 4,9 % |
| 0,55 m | 3,7 % |
| 0,60 m | 3,3 % |
| 0,70 m | 2,8 % |

**La pieza va a 0,60 m delante de la base, sobre el piso.** Su costo está a
menos de medio punto del más barato, y compra algo que 0,70 m no: 0,600 m es
exactamente donde ya apunta la herramienta en la pose de home del ADR-005. El
objeto queda debajo de la herramienta apenas la celda termina de arrancar, así
que la aproximación es casi un descenso puro y el brazo queda lejos de estirarse
del todo.

Como contraste, ese mismo descenso pedido desde la configuración en la que
arranca Gazebo no tiene solución exacta, porque el Jacobiano perdió rango. La
respuesta por mínimos cuadrados pide unos 136000 radianes por segundo, unas
cuarenta y tres mil veces el límite articular. Esa es la brecha que cierra el
homing.

## Consecuencias

- El nodo de aproximación chequea la configuración que el planificador eligió
  de verdad, leyendo la manipulabilidad que publica el nodo de cinemática, y se
  niega a seguir por debajo del umbral. La medida deja de ser un observador.
- **Una corrección al glosario.** Decía que el número de condición "es la cifra
  que anticipa el disparo de velocidades articulares". La tabla de arriba
  muestra que no: vuelve a subir pasados los 0,55 m mientras el costo real sigue
  bajando. La medida de Yoshikawa ordena bien este corte, pero por suerte, no
  por regla. Las dos son aproximaciones; cuando se conoce la dirección del
  movimiento, el costo se calcula.
- Mover el objeto obliga a rehacer el barrido. Los números de arriba son para un
  agarre desde arriba con la brida desnuda; una pinza mueve el TCP y los corre
  todos.
