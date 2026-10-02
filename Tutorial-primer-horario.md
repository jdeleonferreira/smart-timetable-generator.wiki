Este tutorial recorre el ciclo completo de la aplicación con los datos de ejemplo: revisión del plan de estudios,
creación, generación, revisión y publicación del horario del **Periodo 1**, y consulta del horario publicado con el
rol de docente.

| | |
|---|---|
| **Resultado** | Horario semanal publicado de los 24 cursos de la *Sede Principal* (Preescolar a 11º). |
| **Duración estimada** | 15 minutos. |
| **Requisito** | Aplicación en ejecución en Development. Consulte [[Instalación y arranque|Instalación-y-arranque]]. |

> [!NOTE]
> Los datos de ejemplo incluyen una sede con jornada de mañana (8 franjas de clase, de lunes a viernes), el año
> lectivo 2026 con 4 periodos, el plan de estudios (en estado Borrador), 24 cursos con salón asignado y los docentes necesarios.
> No es necesario registrar información adicional.

---

## Paso 1. Iniciar sesión como coordinador

1. Abra el cliente web desde el enlace del recurso **web** en el panel de Aspire.
2. En el recuadro **Usuarios de ejemplo (desarrollo)**, situado bajo el formulario, haga clic en la línea
   **Coordinador**. El correo y la contraseña se completan automáticamente.
3. Haga clic en **Ingresar**.

**Resultado esperado:** se muestra el menú lateral y, en la barra superior, **Año lectivo 2026** y **Sede Principal**.

## Paso 2. Revisar el plan de estudios

Haga clic en **Plan de estudios**.

**Resultado esperado:** se muestra una matriz con las asignaturas en filas y los grados (PRE, 1º … 11º) en columnas.
Cada celda indica la intensidad horaria (IH) semanal. La fila de totales indica 20 horas para Preescolar, 33 horas
para 1º a 5º y 38 horas para 6º a 11º.

Observe los siguientes elementos:

- Las celdas marcadas **T\*** corresponden a asignaturas **transversales**, que no tienen horas propias y se
  desarrollan dentro de otra asignatura.
- Ningún total supera **40 horas**, que es la capacidad semanal de la jornada (8 franjas × 5 días). Un total superior
  impediría ubicar todas las clases.

## Paso 3. Crear el horario

1. Haga clic en **Horarios** y, a continuación, en **Nuevo horario**.
2. En **Periodo académico**, seleccione **Periodo 1**.
3. Deje el campo **Nombre** vacío; el nombre se asigna automáticamente.
4. Haga clic en **Crear**.

**Resultado esperado:** se abre el horario en estado **Borrador**, con 0 clases.

## Paso 4. Generar el horario

1. Haga clic en **Generar**.
2. Mantenga el tiempo máximo de búsqueda en **3 min**.
3. Haga clic en **Generar**.

**Resultado esperado:** se muestra el mensaje «Buscando la mejor distribución…». Durante este proceso la aplicación
propone un docente para cada asignatura, asigna los espacios y distribuye las clases. En un plazo máximo de 3 minutos
el estado cambia a **Completado** e indica el número de clases ubicadas.

> [!NOTE]
> La generación se ejecuta en segundo plano. Si abandona la página, el progreso se recupera al volver a ella.

## Paso 5. Revisar el horario de un curso

En la pestaña **Por curso**, seleccione **6ºA**.

**Resultado esperado:** se muestra la semana de 6ºA; cada celda indica asignatura, docente y espacio. Compruebe que:

- No existen franjas libres entre dos clases del mismo día.
- Ninguna asignatura ocupa más de 2 franjas en un mismo día.
- Cuando una asignatura ocupa 2 franjas en un día, estas son consecutivas (bloque doble).

## Paso 6. Revisar el horario de un docente

En la pestaña **Por docente**, seleccione un docente.

**Resultado esperado:** se muestra la semana del docente, con clases en distintos cursos y sin dos clases en la misma
franja.

## Paso 7. Revisar la vista institucional

En la pestaña **Institucional**, seleccione **Miércoles**.

**Resultado esperado:** se muestran todos los cursos en columnas y las franjas del miércoles en filas.

## Paso 8. Publicar el horario

Haga clic en **Publicar**.

**Resultado esperado:** el estado cambia a **Publicado** y se muestra la fecha de publicación. Los botones **Generar**
y **Publicar** dejan de mostrarse, ya que un horario publicado no admite modificaciones.

## Paso 9. Consultar el horario con el rol de docente

1. En el menú de usuario (esquina superior derecha), haga clic en **Cerrar sesión**.
2. Inicie sesión con la línea **Docente** del recuadro de usuarios de ejemplo.
3. Haga clic en **Horarios** y abra el horario publicado.

**Resultado esperado:** se abre la pestaña **Por docente** con el horario del usuario. Los horarios en borrador no se
muestran a los docentes.

---

## Resumen

Se ha completado el ciclo: **plan de estudios → creación del horario → generación → revisión → publicación**.

## Lecturas recomendadas

- [[Preparación del plan de estudios|Preparación-del-plan-de-estudios]]: modificación de asignaturas y reglas de
  distribución.
- [[Configuración de docentes y disponibilidad|Configuración-de-docentes-y-disponibilidad]]: registro de las franjas
  en que un docente no puede dictar clase.
- [[Funcionamiento del generador|Funcionamiento-del-generador]]: descripción del proceso de generación.
