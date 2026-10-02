# Cómo funciona el generador

Esta página explica **qué pasa** cuando pulsa **Generar** y **por qué** el generador se comporta como lo hace. No hace
falta leerla para usar la aplicación, pero ayuda a entender los resultados.

## El problema

Un colegio de 24 cursos con 33 a 38 horas semanales cada uno tiene **más de 800 clases** que ubicar en 40 franjas
(8 horas × 5 días), con decenas de docentes y espacios compartidos. Las combinaciones posibles son astronómicas: no se
pueden probar una por una.

Hacerlo a mano funciona como un rompecabezas en el que cada pieza toca a otras: mover Matemáticas de 6ºA al martes
libera al docente el lunes, pero puede chocar con su clase de 7ºB del martes, que habría que mover…

## La idea: describir, no programar

En lugar de seguir una receta («pon primero las materias largas…»), el generador **describe** el problema:

- **Qué hay que decidir:** para cada materia de cada curso, en qué día y franja cae cada hora.
- **Qué no puede pasar:** las [[reglas obligatorias|Reglas-del-generador]] (cruces, máximos, disponibilidad…).
- **Qué es mejor:** las preferencias (ubicarlo todo, carga pareja, sin huecos…).

Con esa descripción, un **motor de optimización** (Google OR-Tools, CP-SAT, el mismo tipo de tecnología que se usa en
logística y en la programación de turnos) busca la mejor combinación. Es capaz de descartar millones de opciones de
golpe al ver que violan una regla.

## Las tres etapas

```mermaid
flowchart TD
    S([Generar]) --> A
    A["1. Asignación de docentes<br/>respeta las manuales y propone el resto<br/>por área, sede y carga"] --> B
    B["2. Espacios<br/>salas especiales a las materias que las requieren,<br/>salón del curso para las demás"] --> C
    C["3. Programación por jornada<br/>el motor CP-SAT ubica cada hora<br/>en un día y una franja"] --> R
    R{¿Todo ubicado?}
    R -- Sí --> OK([Completado])
    R -- No --> P([Completado con clases sin ubicar<br/>+ explicación])
```

1. **Asignación de docentes.** Primero decide **quién** dicta cada materia. Así el motor sabe qué clases no pueden
   coincidir porque las da la misma persona.
2. **Espacios.** Después decide **dónde**: las materias que requieren una sala especial compiten por ella; las demás
   usan el salón del curso.
3. **Programación.** Por último decide **cuándo**. Lo hace por jornada y tiene en cuenta las clases que los docentes
   ya tienen en otras sedes o jornadas.

## Por qué no falla cuando algo no cabe

Un enfoque ingenuo diría «no hay solución» en cuanto un grado tiene una hora de más. Eso no le sirve a un coordinador.

Por eso, «ubicar todas las horas» no es una regla obligatoria sino la **preferencia más importante**: el generador
ubica todo lo que puede sin romper ninguna regla y deja el resto **sin ubicar**, diciendo cuánto falta. Usted ve el
99 % del horario resuelto y sabe exactamente qué corregir
([[Resolver clases sin ubicar|Resolver-clases-sin-ubicar]]).

Por la misma razón, la carga diaria pareja del curso es una preferencia: un curso con más horas de las que caben no
debe volver imposible todo el horario.

## Por qué el resultado puede cambiar entre generaciones

Suele haber **muchos horarios igual de buenos**. Si vuelve a generar, el motor puede encontrar otro de ellos. Con más
tiempo de búsqueda explora más opciones y suele reducir los huecos.

## Por qué se trabaja con franjas y no con horas de reloj

El horario dice «Matemáticas, martes, 3ª hora», no «martes, 8:00». La hora de reloj se calcula con el **horario de
timbre** del día. Así el mismo horario sirve para un día **A** (clases de 45 min) y un día **B** (clases de 40 min):
el orden de las clases no cambia, solo la hora a la que empiezan.

## Cómo se comprueba que funciona

Cada versión de la aplicación pasa pruebas automáticas que generan horarios de colegios de prueba y los revisan
**con un validador independiente**: comprueba cada regla sin reutilizar el código del generador. Entre ellas hay
casos con resultado conocido (bloques dobles, sobrecupo con el faltante exacto, casos imposibles) y decenas de
problemas aleatorios.
