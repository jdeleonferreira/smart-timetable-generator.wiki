La asignación de docentes establece qué docente dicta cada asignatura en cada curso.

| | |
|---|---|
| **Rol** | Coordinador de la sede o administrador. |
| **Ubicación** | Menú **Asignación de docentes**. |

> [!NOTE]
> Este procedimiento es opcional. Durante la generación, la aplicación propone un docente para cada asignatura que no
> tenga asignación manual.

## Asignar un docente

1. La pantalla muestra cada curso de la sede con sus asignaturas e intensidades, según el plan de estudios. Las
   asignaturas transversales no se incluyen, ya que no tienen horas propias.
2. En la columna **Docente**, seleccione el docente. La lista incluye únicamente docentes activos, asignados a la sede
   y habilitados para el área de la asignatura.
3. El cambio se guarda automáticamente.

El encabezado de cada curso indica el número de asignaturas **sin docente**, o **Todas con docente** cuando la
asignación está completa.

## Asignaciones manuales y propuestas

| Tipo | Identificación | Tratamiento en una nueva generación |
|---|---|---|
| **Manual** | Docente seleccionado por el usuario. | Se conserva. |
| **Propuesta** | Etiqueta **Propuesto**. | Puede reemplazarse. |

Al seleccionar un docente en una asignatura con asignación propuesta, esta pasa a ser manual.

## Criterio de las propuestas automáticas

Para cada asignatura sin asignación manual, el generador selecciona un docente activo de la sede, habilitado para el
área y con carga disponible. Cuando la carga lo permite, asigna el mismo docente a la asignatura en todos los cursos
del mismo grado.

## Modificaciones con un horario en borrador

Si existe un horario en estado **Borrador**, el cambio de docente se aplica de inmediato a las clases afectadas:

| Situación | Mensaje | Acción requerida |
|---|---|---|
| El nuevo docente está libre en esas franjas. | «N clases del horario en borrador se actualizaron.» | Ninguna. |
| El nuevo docente tiene clases en una o más de esas franjas. | Indica el número de clases no actualizadas por cruce de horario. | Generar nuevamente el horario. |

Los horarios publicados no se modifican.
