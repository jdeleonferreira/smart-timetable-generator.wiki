# Tutorial: su primer horario

En este tutorial va a generar y publicar el horario del **Periodo 1** de un colegio de ejemplo, y luego lo verá
como lo ve un docente. Tarda unos 15 minutos.

**Lo que va a conseguir:** el horario semanal de los 24 cursos de la *Sede Principal*, de Preescolar a 11º, sin cruces.

**Lo que necesita:** la aplicación funcionando en su equipo. Si aún no la tiene, siga primero
[[Instalar y arrancar|Instalar-y-arrancar]] y vuelva aquí.

> [!NOTE]
> El colegio de ejemplo ya trae todo listo: una sede con jornada de mañana (8 horas de clase de lunes a viernes),
> el año lectivo 2026 con 4 periodos, el plan de estudios, 24 cursos con su salón y los docentes. Usted solo tiene
> que generar.

---

## 1. Entre como coordinador

Abra el cliente web (enlace **web** en el panel de Aspire). Debajo del formulario de inicio de sesión está el
recuadro **Usuarios de ejemplo (desarrollo)**: pulse la línea **Coordinador** para rellenar el correo y la
contraseña, y luego **Ingresar**.

✅ **Verá** el menú a la izquierda y, arriba, **Año lectivo 2026** y **Sede Principal**.

## 2. Mire el plan de estudios

Pulse **Plan de estudios** en el menú.

✅ **Verá** una tabla: materias en filas, grados en columnas (PRE, 1º … 11º). Cada celda es la intensidad horaria
semanal (IH). La última fila suma las horas de cada grado: 20 en Preescolar, 33 de 1º a 5º y 38 de 6º a 11º.

Fíjese en dos cosas:

- Las celdas con **T*** son materias **transversales**: no tienen horas propias, se trabajan dentro de otra materia.
- Ningún total pasa de **40**, que son las horas que caben en la semana (8 horas × 5 días). Si un total pasara de 40,
  el generador no podría ubicarlo todo.

## 3. Cree el horario

Pulse **Horarios** en el menú y luego **Nuevo horario**.

En **Periodo académico** elija **Periodo 1**. Deje el nombre vacío y pulse **Crear**.

✅ **Verá** el horario vacío con la etiqueta **Borrador** y «0 clases».

## 4. Genérelo

Pulse **Generar**. Deje el tiempo máximo en **3 min** y pulse **Generar**.

✅ **Verá** el aviso «Buscando la mejor distribución…». Mientras tanto la aplicación propone un docente para cada
materia, asigna salones y reparte las clases.

Espere a que el aviso cambie a **Completado** (puede tardar hasta 3 minutos). Dirá cuántas clases se ubicaron.

> [!TIP]
> Puede salir de la página mientras genera: al volver, el progreso sigue ahí.

## 5. Revise el horario de un curso

En la pestaña **Por curso**, elija **6ºA**.

✅ **Verá** la semana de 6ºA: cada celda con la materia, el docente y el salón. Compruebe que:

- No hay huecos entre clases.
- Ninguna materia aparece más de 2 horas el mismo día.
- Cuando una materia tiene 2 horas en un día, van seguidas (bloque doble).

## 6. Revise el horario de un docente

Pase a la pestaña **Por docente** y elija cualquier docente.

✅ **Verá** su semana: todas sus clases, en distintos cursos, sin dos clases a la misma hora.

## 7. Vea el colegio completo

Pase a la pestaña **Institucional** y elija **Miércoles**.

✅ **Verá** todos los cursos (columnas) en todas las horas del miércoles (filas). Es la vista que suele pegarse en la
sala de profesores.

## 8. Publíquelo

Pulse **Publicar**.

✅ **Verá** la etiqueta **Publicado** y la fecha. Los botones **Generar** y **Publicar** desaparecen: un horario
publicado ya no cambia.

## 9. Véalo como docente

Abra el menú de usuario (arriba a la derecha) y pulse **Cerrar sesión**. Entre ahora con la línea **Docente** de los
usuarios de ejemplo.

Pulse **Horarios** y abra el horario que acaba de publicar.

✅ **Verá** directamente **su** horario en la pestaña **Por docente**. Un docente solo ve los horarios publicados: los
borradores no le aparecen.

---

## ¡Listo!

Ha recorrido el ciclo completo: **plan de estudios → horario → generación → revisión → publicación**.

**Siguientes pasos**

- Pruebe a cambiar el plan y vuelva a generar: [[Preparar el plan de estudios|Preparar-el-plan-de-estudios]].
- Marque horas en que un docente no puede y vea cómo cambia su horario:
  [[Configurar docentes y disponibilidad|Configurar-docentes-y-disponibilidad]].
- Entienda qué hace el generador por dentro: [[Cómo funciona el generador|Cómo-funciona-el-generador]].
