Esta página enumera las reglas que aplica el generador. La descripción del proceso se encuentra en
[[Funcionamiento del generador|Funcionamiento-del-generador]].

## Restricciones obligatorias

El generador no infringe ninguna de estas reglas. Si no es posible cumplirlas todas, deja clases sin ubicar.

| Regla | Origen del dato |
|---|---|
| Un curso tiene como máximo una clase por franja. | — |
| Un docente tiene como máximo una clase por franja, incluidas otras jornadas y sedes. | Horarios de otras sedes del mismo periodo. |
| Un espacio tiene como máximo una clase por franja. | — |
| Una asignatura no supera su intensidad horaria semanal. | Plan de estudios: **IH** general o del periodo. |
| Una asignatura no supera su máximo de horas por día. | Plan de estudios: **Máx. horas por día**. |
| Una asignatura no supera su máximo de horas consecutivas. | Plan de estudios: **Máx. horas seguidas**. |
| Si una asignatura admite 2 horas por día y 2 o más consecutivas, las dos horas de un mismo día se ubican consecutivas. | Plan de estudios. |
| Una asignatura con espacio requerido se dicta en un espacio de ese tipo. | Plan de estudios: **Espacio requerido**. |
| Una asignatura en contrajornada se ubica en la jornada indicada. | Plan de estudios: **Contrajornada**. |
| Un docente no tiene clases en las franjas marcadas como **No puede**. | Disponibilidad. |
| Un docente no supera su máximo de horas por día, incluidas otras jornadas y sedes. | Docentes: **Horas de clase por día (máx.)**. |
| Las asignaciones manuales de docentes se respetan. | Asignación de docentes. |

## Preferencias

El generador optimiza las siguientes preferencias, en orden de prioridad decreciente:

1. Ubicar todas las horas del plan de estudios.
2. Distribuir de forma equilibrada la carga diaria de cada curso.
3. Evitar las franjas marcadas como **Prefiere evitar**.
4. Evitar franjas libres entre dos clases de un mismo curso.

## Elementos que no ocupan franjas

| Elemento | Motivo |
|---|---|
| Asignaturas transversales | Se desarrollan dentro de otra asignatura. |
| Descansos | El horario de timbre los separa de las franjas de clase. |

## Asignación automática de docentes

Para cada asignatura sin asignación manual, el generador:

1. Selecciona docentes activos, habilitados para el área de la asignatura, asignados a la sede y con carga semanal
   disponible.
2. Asigna, cuando la carga lo permite, el mismo docente a la asignatura en todos los cursos del mismo grado.
3. Registra la propuesta, identificada con la etiqueta **Propuesto** en **Asignación de docentes**.

## Tiempo de búsqueda

| Opción | Uso recomendado |
|---|---|
| **1 min** | Verificación de cambios menores. |
| **3 min** | Generación habitual. |
| **5 min** | Sedes con gran número de cursos o con poca holgura de franjas. |

El proceso finaliza antes del límite si se demuestra que la solución encontrada es óptima.

> [!NOTE]
> El motor admite clases fijadas, que no se modifican durante la generación. Esta funcionalidad aún no está disponible
> en la aplicación.
