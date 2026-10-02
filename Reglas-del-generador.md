# Reglas del generador

Lista completa de lo que el generador tiene en cuenta. Para entender **cómo** las combina, vea
[[Cómo funciona el generador|Cómo-funciona-el-generador]].

## Reglas obligatorias

El generador **nunca** las incumple. Si no puede cumplirlas todas, deja clases sin ubicar.

| Regla | De dónde sale |
|---|---|
| Un curso tiene como máximo una clase por franja. | — |
| Un docente tiene como máximo una clase por franja, también entre jornadas y sedes. | Horarios de otras sedes del mismo periodo |
| Un espacio (salón, sala) tiene como máximo una clase por franja. | — |
| Una materia no pasa su intensidad horaria semanal. | Plan de estudios: **IH** (o la IH del periodo) |
| Una materia no pasa su máximo de horas por día. | Plan de estudios: **Máx. horas por día** |
| Una materia no pasa su máximo de horas seguidas. | Plan de estudios: **Máx. horas seguidas** |
| Si una materia tiene máx. 2 horas por día y admite 2 seguidas, cuando cae 2 horas el mismo día van seguidas (bloque doble). | Plan de estudios |
| Las materias que requieren un tipo de espacio se dictan en un espacio de ese tipo. | Plan de estudios: **Espacio requerido** |
| Las materias en contrajornada se ubican en la jornada indicada. | Plan de estudios: **Contrajornada** |
| Un docente no tiene clase en las horas marcadas como **No puede**. | Disponibilidad |
| Un docente no pasa su máximo de horas por día, sumando otras jornadas y sedes. | Docentes: **Horas por día (máx.)** |
| Un docente solo dicta materias de sus áreas, en sus sedes, sin pasar su carga semanal. | Docentes |
| Las asignaciones manuales de docentes se respetan. | Asignación de docentes |

## Preferencias

El generador las cumple **tanto como puede**, en este orden de importancia:

1. **Ubicar todas las horas** del plan de estudios.
2. **Repartir pareja la carga diaria** de cada curso (que no haya días muy cargados y otros vacíos).
3. **No usar las horas marcadas como «Prefiere evitar»** por los docentes.
4. **Evitar huecos** en la jornada de los cursos (una hora libre entre dos clases).

## Lo que **no** ocupa franjas

| Caso | Por qué |
|---|---|
| Materias **transversales** | Se trabajan dentro de otra materia. |
| Descansos | El horario de timbre los separa de las franjas de clase. |

## Asignación automática de docentes

Para cada materia sin docente asignado manualmente:

1. Busca docentes **activos**, del **área** de la materia y de la **sede**, con **carga disponible**.
2. Prefiere el **mismo docente** para la materia en todos los cursos del mismo grado.
3. Guarda la propuesta (etiqueta **Propuesto** en **Asignación de docentes**).

## Tiempo de búsqueda

| Opción | Uso recomendado |
|---|---|
| **1 min** | Pruebas rápidas tras un cambio pequeño. |
| **3 min** | Uso normal. |
| **5 min** | Sedes grandes o casos ajustados (pocas horas libres). |

El generador termina antes si demuestra que encontró la mejor solución.

> [!NOTE]
> El motor admite **clases fijadas** (que no se mueven al generar), pero todavía no hay forma de fijarlas desde la
> aplicación.
