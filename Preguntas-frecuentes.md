## Plan de estudios

**¿Por qué no es posible modificar el plan de estudios?**
El plan está en estado **Aprobado** y debe reabrirse con **Reabrir**, o el rol del usuario no lo permite: el
coordinador solo modifica el plan de su sede y el docente tiene acceso de solo lectura.

**¿Es necesario registrar el plan completo cada año?**
No. Al crear el plan, la opción **Copiar de** permite partir del plan de un año anterior.

**¿Cuál es la diferencia entre una asignatura transversal y una en contrajornada?**
La asignatura transversal no tiene horas propias y se desarrolla dentro de otra asignatura. La asignatura en
contrajornada tiene horas propias, que se ubican en una jornada distinta de la del curso.

## Docentes

**¿Es necesario asignar todos los docentes antes de generar?**
No. El generador propone un docente para cada asignatura sin asignación manual. Las propuestas pueden modificarse
posteriormente en **Asignación de docentes**.

**¿Cuál es la diferencia entre «No puede» y «Prefiere evitar»?**
**No puede** es una restricción obligatoria: no se asignan clases en la franja. **Prefiere evitar** es una
preferencia: la franja se utiliza solo si no existe otra opción válida.

**¿Cómo se evitan los cruces de un docente que trabaja en varias sedes?**
Las clases del docente en horarios de otras sedes para el mismo periodo ocupan las franjas correspondientes y se suman
a su carga. Se recomienda generar primero el horario de la sede en la que el docente tiene mayor número de horas.

## Horarios

**¿Qué debe hacerse si quedan clases sin ubicar?**
Consulte [[Resolución de clases sin ubicar|Resolución-de-clases-sin-ubicar]].

**¿Qué se conserva al generar nuevamente un horario?**
Se reemplazan todas las clases del borrador. Se conservan las asignaciones manuales de docentes; las asignaciones
propuestas pueden cambiar.

**¿Por qué dos generaciones producen horarios distintos?**
Un mismo conjunto de datos admite varios horarios con la misma calidad. Consulte
[[Funcionamiento del generador|Funcionamiento-del-generador]].

**¿Es posible mover una clase manualmente?**
No en la versión actual. Es posible cambiar el docente en **Asignación de docentes**; para otros cambios, ajuste el
plan de estudios o la disponibilidad y genere nuevamente.

**¿Es posible modificar un horario publicado?**
No. Debe crearse, generarse y publicarse un horario nuevo para el mismo periodo.

**¿Por qué un docente no visualiza el horario?**
Los docentes solo acceden a horarios publicados, y su usuario debe estar vinculado a su ficha de docente.

**¿Cómo se aplica el horario en días con franjas de menor duración (tipo B)?**
El horario se define por franjas. En un día de tipo B se mantiene el orden de las clases y solo cambian las horas de
inicio y fin.

## Cuentas de usuario

**La cuenta está bloqueada.**
Tras 5 intentos fallidos, la cuenta se bloquea durante 5 minutos. El administrador puede desbloquearla al establecer
una contraseña nueva.

**La sesión se cerró sin intervención del usuario.**
La sesión tiene una duración de 8 horas. También se cierra cuando el administrador modifica la contraseña, el rol o la
sede del usuario, o lo desactiva.
