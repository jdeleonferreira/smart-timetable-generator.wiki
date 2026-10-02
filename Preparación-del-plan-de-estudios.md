El plan de estudios define las asignaturas de cada grado y su intensidad horaria semanal. Es la información principal
a partir de la cual se genera el horario.

| | |
|---|---|
| **Rol** | Coordinador de la sede o administrador. |
| **Ubicación** | Menú **Plan de estudios**, con el año lectivo y la sede seleccionados en la barra superior. |

## Crear el plan del año lectivo

1. Si la sede no tiene plan para el año seleccionado, haga clic en **Crear plan de estudios**.
2. **Nombre** (opcional): si se deja vacío, se asigna *Plan de estudios {año} - {sede}*.
3. **Copiar de** (opcional): seleccione un plan existente para copiar sus asignaturas, intensidades y reglas de
   distribución. Si se deja vacío, el plan se crea sin asignaturas.
4. Haga clic en **Crear**.

> [!TIP]
> Copiar el plan del año anterior evita registrar de nuevo las asignaturas que no cambian. Los ajustes de IH por
> periodo solo se copian cuando el plan de origen pertenece al mismo año lectivo.

## Agregar o modificar una asignatura en un grado

Haga clic en la celda correspondiente a la asignatura y el grado. El editor contiene los siguientes campos:

| Campo | Descripción |
|---|---|
| **Forma de dictarla** | **Regular**: ocupa franjas de la jornada del curso. **Transversal**: no tiene horas propias; se indica la asignatura en la que **se integra**. **Contrajornada**: se dicta en otra jornada de la sede; se indica la **jornada donde se dicta**. |
| **Intensidad horaria semanal** | Número de horas semanales. |
| **Máx. horas por día** | Límite de franjas de la asignatura en un mismo día. |
| **Máx. horas seguidas** | Límite de franjas consecutivas. El valor 1 impide los bloques dobles. |
| **Espacio requerido** | Tipo de espacio necesario: sala de informática, laboratorio, biblioteca, cancha, auditorio u otro. |
| **IH distinta por periodo** | Intensidad aplicable en un periodo específico. Si se deja vacío, se aplica la IH general. |
| **Nota para el documento** | Aclaración que acompaña a la asignatura en el documento del plan. |

Haga clic en **Guardar**. Para retirar la asignatura del grado, utilice el botón de eliminación del editor.

> [!NOTE]
> Cuando **Máx. horas por día** es 2 y **Máx. horas seguidas** es 2 o más, las dos franjas de un mismo día se ubican
> de forma consecutiva (bloque doble).

## Verificar los totales

La fila de totales suma las horas semanales de cada grado. Solo se suman las asignaturas regulares; las transversales
y las de contrajornada no ocupan franjas de la jornada principal.

> [!IMPORTANT]
> El total de cada grado no debe superar la capacidad semanal de la jornada (franjas por día × días de clase; en los
> datos de ejemplo, 8 × 5 = 40). Las horas que excedan la capacidad quedarán sin ubicar.

El selector **IH general / Periodo 1 / Periodo 2…** muestra los totales de cada periodo. Las intensidades ajustadas
para el periodo seleccionado se resaltan en naranja.

## Aprobar el plan

Haga clic en **Aprobar**. Un plan aprobado no admite modificaciones. Para modificarlo, haga clic en **Reabrir**,
realice los cambios y apruébelo de nuevo.

> [!NOTE]
> La aplicación permite generar horarios a partir de un plan en borrador, lo que resulta útil para pruebas. Se
> recomienda aprobar el plan antes de generar el horario definitivo.

El botón **Nombre y notas** permite modificar el nombre del plan y las notas generales que se imprimen al pie del
documento.

**Siguiente paso:** [[Configuración de docentes y disponibilidad|Configuración-de-docentes-y-disponibilidad]].
