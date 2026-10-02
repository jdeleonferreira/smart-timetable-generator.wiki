# Asignar docentes a los cursos

La **asignación de docentes** dice qué docente dicta cada materia en cada curso: por ejemplo, Matemáticas de 6ºA →
profesora Ana Gómez.

> [!TIP]
> **Este paso es opcional.** Si deja materias sin docente, el generador propone uno al generar. Use esta pantalla para
> fijar las asignaciones que ya tiene decididas.

**Quién:** coordinador o administrador.
**Dónde:** menú **Asignación de docentes**.

## Asignar

1. La pantalla muestra cada curso con sus materias y horas, según el plan de estudios.
2. En la columna **Docente**, elija el docente de la materia. Solo aparecen docentes **activos**, de **esta sede** y
   del **área** de la materia.
3. El cambio se guarda solo.

Cada curso indica cuántas materias siguen **sin docente**, o **Todas con docente** si ya están completas.

## Asignaciones manuales y propuestas

| Tipo | Cómo se ve | ¿El generador la cambia? |
|---|---|---|
| **Manual** | El docente que usted eligió | **Nunca** |
| **Propuesta** | Etiqueta gris **Propuesto** | Sí, puede cambiarla al volver a generar |

Si elige usted un docente donde había una propuesta, pasa a ser manual.

Cómo propone el generador: busca un docente del área con carga disponible y, cuando cabe, prefiere el **mismo docente
para la materia en todos los cursos del mismo grado** (por ejemplo, el mismo para Ciencias de 7ºA y 7ºB).

## Cambiar un docente con el horario ya generado

Si hay un horario en **Borrador**, al cambiar el docente sus clases se actualizan en el momento:

- Si el nuevo docente está libre en esas horas, verá «N clases del horario en borrador se actualizaron».
- Si se le cruzan clases, el aviso dirá cuántas no se pudieron actualizar: **vuelva a generar** el horario.

Los horarios **publicados** no cambian.
