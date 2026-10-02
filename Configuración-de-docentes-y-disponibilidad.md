El generador asigna a cada docente únicamente asignaturas de sus áreas, en las sedes donde trabaja, dentro de su carga
máxima y fuera de las franjas en que declaró no estar disponible. Esta guía describe cómo registrar esa información.

| | |
|---|---|
| **Rol** | Coordinador o administrador. Cada docente puede registrar su propia disponibilidad; consulte [[Guía del docente|Guía-del-docente]]. |
| **Ubicación** | Menú **Docentes**. |

## Registrar o modificar un docente

1. Haga clic en **Nuevo docente**, o en el icono **Editar docente** de un docente existente.
2. Complete los campos:

   | Campo | Efecto en la generación |
   |---|---|
   | **Nombres**, **Apellidos**, **Correo**, **Teléfono** | Identificación; no intervienen en la generación. |
   | **Áreas que puede dictar** | Solo se le proponen asignaturas de estas áreas. |
   | **Sedes donde trabaja** | Solo se le asignan cursos de estas sedes. |
   | **Horas de clase por semana (máx.)** | Límite semanal, sumando todas las sedes. |
   | **Horas de clase por día (máx.)** | Límite diario, sumando todas las jornadas y sedes. |
   | **Docente activo** | Un docente inactivo no recibe asignaciones nuevas. |

3. Haga clic en **Guardar**.

El campo **Buscar docente** filtra la lista por nombre.

## Registrar la disponibilidad

1. En la fila del docente, haga clic en **Disponibilidad semanal**.
2. Seleccione una marca:

   | Marca | Tratamiento en la generación |
   |---|---|
   | **✕ No puede** | Restricción obligatoria: no se asignan clases en la franja. |
   | **~ Prefiere evitar** | Preferencia: la franja se utiliza solo si no existe otra opción válida. |
   | **Borrar** | Elimina la marca de la franja. |

3. Haga clic en las celdas correspondientes. Al hacer clic en el nombre de un día se marca la columna completa; al
   hacer clic en una franja, la fila completa.
4. Si el docente trabaja en más de una sede, seleccione cada **Sede** y repita el procedimiento.
5. Haga clic en **Guardar disponibilidad**, o en **Descartar** para revertir los cambios no guardados.

El resumen inferior indica el número de franjas marcadas como *No puede*, *Prefiere evitar* y *Libres*.

> [!WARNING]
> Cada franja marcada como **No puede** reduce las combinaciones disponibles para el generador. Si las franjas libres
> de un docente son insuficientes para su carga asignada, parte de sus clases quedará sin ubicar. Utilice
> **Prefiere evitar** cuando la restricción no sea estricta.

## Docentes con clases en varias sedes

Las clases que un docente tiene en horarios de otras sedes para el mismo periodo ocupan las franjas correspondientes
y se suman a su carga semanal y diaria. Se recomienda generar en primer lugar el horario de la sede en la que el
docente tiene mayor número de horas.

**Siguiente paso:** [[Asignación de docentes|Asignación-de-docentes]] (opcional) o
[[Generación y publicación de horarios|Generación-y-publicación-de-horarios]].
