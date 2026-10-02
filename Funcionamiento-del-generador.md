Esta página describe el proceso que se ejecuta al generar un horario y los criterios de diseño que determinan su
comportamiento. Su lectura no es necesaria para utilizar la aplicación, pero facilita la interpretación de los
resultados.

## Dimensión del problema

En los datos de ejemplo, 24 cursos con entre 20 y 38 horas semanales suman 826 clases que deben ubicarse en 40
franjas semanales, compartiendo docentes y espacios. El número de combinaciones posibles impide una búsqueda
exhaustiva, y cada decisión condiciona las siguientes: trasladar una clase de un docente puede generar un cruce con
otra clase del mismo docente en otro curso.

## Enfoque: programación por restricciones

El generador no aplica una secuencia fija de pasos para ubicar las clases. En su lugar, describe el problema en tres
componentes:

| Componente | Contenido |
|---|---|
| Variables de decisión | Para cada asignatura de cada curso, el día y la franja de cada hora. |
| Restricciones | Las [[reglas obligatorias|Reglas-del-generador]]: ausencia de cruces, límites diarios, disponibilidad, espacios. |
| Función objetivo | Las preferencias: ubicar todas las horas, equilibrar la carga diaria y evitar franjas libres intermedias. |

El modelo se resuelve con CP-SAT, el motor de programación por restricciones de Google OR-Tools, utilizado también en
problemas de logística y planificación de turnos. El motor descarta conjuntos completos de combinaciones al detectar
que infringen una restricción, lo que permite resolver problemas de este tamaño en minutos.

## Etapas del proceso

```mermaid
flowchart TD
    S([Generar]) --> A
    A["1. Asignación de docentes<br/>conserva las manuales y propone las restantes<br/>según área, sede y carga"] --> B
    B["2. Asignación de espacios<br/>espacio especial para las asignaturas que lo requieren;<br/>salón del curso para las demás"] --> C
    C["3. Programación por jornada<br/>CP-SAT ubica cada hora<br/>en un día y una franja"] --> R
    R{¿Todas las horas ubicadas?}
    R -- Sí --> OK([Completado])
    R -- No --> P([Completado con clases sin ubicar,<br/>con el detalle de las pendientes])
```

1. **Asignación de docentes.** Determina qué docente dicta cada asignatura. Esta información permite al motor
   identificar qué clases no pueden coincidir en una franja.
2. **Asignación de espacios.** Determina el espacio de cada clase: las asignaturas que requieren un espacio especial
   se asignan a un espacio de ese tipo; las demás, al salón del curso.
3. **Programación.** Determina el día y la franja de cada hora, por jornada. Incluye como restricción las clases que
   los docentes tienen en otras jornadas o sedes.

## Tratamiento de las horas que no pueden ubicarse

La ubicación de todas las horas se modela como la preferencia de mayor prioridad, no como una restricción obligatoria.
Si se modelara como restricción, un único exceso (por ejemplo, un grado con una hora más que la capacidad semanal)
haría que el problema completo careciera de solución y no se obtendría ningún horario.

Con este diseño, el generador ubica todas las horas compatibles con las reglas y reporta las restantes. El usuario
obtiene un horario parcial válido y la información necesaria para corregir los datos
([[Resolución de clases sin ubicar|Resolución-de-clases-sin-ubicar]]).

Por el mismo motivo, el equilibrio de la carga diaria del curso se modela como preferencia.

## Variación entre generaciones

Un mismo conjunto de datos admite, en general, varios horarios con la misma calidad. Dos generaciones sucesivas pueden
producir horarios distintos que cumplen las mismas reglas. Un tiempo de búsqueda mayor permite explorar más
alternativas y reducir las franjas libres intermedias.

## Franjas y horas de reloj

El horario se define por franjas («martes, 3.ª franja»), no por horas de reloj. La hora de reloj se obtiene del
horario de timbre correspondiente al tipo de jornada de cada fecha. De este modo, un mismo horario es válido para días
de tipo A (franjas de 45 minutos) y de tipo B (franjas de 40 minutos): el orden de las clases se mantiene y solo
cambian las horas de inicio y fin.

## Verificación

Cada versión de la aplicación ejecuta pruebas automáticas que generan horarios sobre instituciones de prueba y los
verifican con un validador independiente, que comprueba cada regla sin reutilizar el código del generador. El
conjunto incluye escenarios con resultado conocido (bloques dobles, exceso de horas con el faltante exacto, casos sin
solución) y 24 problemas generados aleatoriamente de forma reproducible.
