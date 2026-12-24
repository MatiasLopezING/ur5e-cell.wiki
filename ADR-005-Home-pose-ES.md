> [English version](ADR-005-Home-pose)

# ADR-005: La celda hace homing a una pose elegida por manipulabilidad

- **Estado**: aceptada
- **Fecha**: 2026-12-24

## Contexto

`gz_ros2_control` arranca el brazo en la configuración que trae la descripción
`ros2_control` de Universal Robots. El log la informa articulación por
articulación: `shoulder_lift_joint` y `wrist_1_joint` en -1,57 rad, el resto en
cero.

Al medir el Jacobiano geométrico del UR5e en esa configuración, la
manipulabilidad de Yoshikawa da cero y el número de condición supera 1e8. Es una
singularidad, y en particular una singularidad de muñeca: `wrist_2_joint` es el
eje 5 del brazo, está en cero, y eso deja alineados los ejes 4 y 6.

No cuesta nada mientras el brazo sólo sigue posiciones articulares, que es todo
lo que le pide el controlador de trayectoria. Deja de ser gratis después:

- Arrastrar el marcador interactivo en RViz resuelve cinemática inversa desde el
  estado actual, y ahí el problema está mal condicionado.
- Todo movimiento cartesiano se resuelve con el Jacobiano inverso. Los pasos
  `APPROACH` y `DESCEND` de la secuencia de pick-and-place son exactamente eso.
- MoveIt Servo es resolved-rate motion control, es decir `q̇ = J⁻¹ν` integrado
  paso a paso. Arrancado desde una singularidad pide velocidad articular sin
  límite.

La planificación por muestreo en espacio articular, que es lo que hace OMPL, no
se ve afectada de por sí. Por eso el brazo parece andar bien.

## Decisión

La celda define su propia pose de home y hace homing hacia ella, en vez de
tratar la configuración de arranque de la simulación como una pose de trabajo.
Se eligió barriendo `shoulder_lift`, `elbow` y `wrist_1` de a 2,5 grados sobre
la región donde la herramienta apunta hacia abajo y el TCP queda entre 25 y 60
cm delante de la base a una altura utilizable, y quedándose con la configuración
de mayor medida de Yoshikawa. 4302 configuraciones cumplieron las restricciones
geométricas.

```
home_pose  = [0.0, -1.2217, 1.4835, -1.6144, -1.5708, 0.0]   rad
           = [0.0,  -70.0,    85.0,    -92.5,   -90.0, 0.0]  grados
Yoshikawa  = 0,1032        (configuración de arranque: 0,0)
cond(J)    = 8,69          (configuración de arranque: > 1e8)
herramienta= 0,600 m delante de la base, 0,342 m de altura, apuntando abajo
```

No se parchean archivos del vendor. Sobreescribir los valores iniciales
obligaría a mantener una copia de `ur_gz.ros2_control.xacro`, y esos valores son
de la simulación, no de la celda. Una celda real hace homing al arrancar; ésta
también.

## Consecuencias

- `cell_kinematics` existe para medir esto, y sus tests fijan los dos hechos:
  que la configuración de arranque es singular y que la de home no lo es. Un
  cambio futuro del bring-up que caiga en una singularidad rompe el build.
- `singularity_threshold` queda en 0,02, alrededor de un quinto del valor de la
  pose de home. La capa de tarea se niega a iniciar un movimiento cartesiano por
  debajo de ese valor.
- La pose de home es para brida desnuda. Montar una pinza mueve el TCP y hay que
  recalcular la medida contra el nuevo marco de herramienta.
- El barrido fijó `shoulder_pan = 0` y `wrist_3 = 0`. Ambos giran sobre un eje
  que deja la medida sin cambios para una herramienta simétrica, así que
  ampliarlo sobre ellos no habría encontrado nada mejor.
