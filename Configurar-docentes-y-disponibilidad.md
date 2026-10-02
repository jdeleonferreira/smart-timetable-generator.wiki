# Configurar docentes y disponibilidad

El generador solo asigna a un docente materias de sus áreas, en sus sedes, sin pasar de su carga y fuera de las horas en
que no puede. Esta guía explica cómo dejar esos datos al día.

**Quién:** coordinador o administrador. Cada docente puede marcar su propia disponibilidad
(ver [[Guía del docente|Guía-del-docente]]).
**Dónde:** menú **Docentes**.

## Crear o editar un docente

1. Pulse **Nuevo docente**, o el lápiz (**Editar docente**) de uno existente.
2. Complete los datos:

   | Campo | Efecto en el horario |
   |---|---|
   | **Nombres**, **Apellidos**, **Correo**, **Teléfono** | Identificación. |
   | **Áreas que puede dictar** | Solo se le proponen materias de estas áreas. |
   | **Sedes donde trabaja** | Solo se le asignan cursos de estas sedes. |
   | **Horas de clase por semana (máx.)** | Tope semanal, sumando todas sus sedes. |
   | **Horas de clase por día (máx.)** | Tope diario, sumando todas sus jornadas y sedes. |
   | **Docente activo** | Un docente inactivo no recibe clases nuevas. |

3. Pulse **Guardar**.

Use **Buscar docente** para encontrarlo rápido en la lista.

## Marcar la disponibilidad

1. En la fila del docente pulse **Disponibilidad semanal**.
2. Elija una marca:
   - **✕ No puede**: el generador **nunca** pondrá clase ahí.
   - **~ Prefiere evitar**: el generador intentará no usarla.
   - **Borrar**: deja la hora libre.
3. Pulse las celdas de la cuadrícula. Pulse el **nombre de un día** para marcar la columna entera, o una **hora**
   para marcar la fila.
4. Si el docente trabaja en varias sedes, cambie la **Sede** y repita.
5. Pulse **Guardar disponibilidad** (o **Descartar** para deshacer).

Abajo se ve el resumen: horas *No puede*, *Prefiere evitar* y *Libres*.

> [!WARNING]
> Muchas horas marcadas como **No puede** reducen las opciones del generador. Si un docente dicta muchas horas y tiene
> poca disponibilidad, algunas clases pueden quedar sin ubicar. Use **Prefiere evitar** siempre que sea posible.

## Docentes en varias sedes

Las clases que un docente ya tiene en otra sede (en horarios del mismo periodo) **cuentan**: ocupan esas horas y
suman para su carga semanal y diaria. Genere primero la sede donde el docente tiene más horas.

**Siguiente:** [[Asignar docentes a los cursos|Asignar-docentes-a-los-cursos]] (opcional) o
[[Generar y publicar un horario|Generar-y-publicar-un-horario]].
