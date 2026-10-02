# Smart Timetable Generator

Smart Timetable Generator es una aplicación web que genera los horarios escolares de una institución a partir de su
**plan de estudios**. El usuario registra las asignaturas de cada grado con su intensidad horaria semanal, los
docentes y su disponibilidad; la aplicación distribuye las clases en la semana sin cruces de cursos, docentes ni
espacios.

> [!TIP]
> Para conocer la aplicación, siga el [[Tutorial: primer horario|Tutorial-primer-horario]]. Con los datos de ejemplo
> se genera y publica el horario completo de una sede en aproximadamente 15 minutos.

---

## Descripción general

La aplicación está dirigida a coordinadores académicos y administradores de instituciones educativas. Centraliza el
plan de estudios, los docentes, los cursos y los espacios de cada sede, y a partir de esa información genera tres
vistas del horario: **por curso**, **por docente** e **institucional** (todos los cursos en un día).

## Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| Plan de estudios | Registro de asignaturas por grado con intensidad horaria (IH) semanal, forma de dictado y reglas de distribución. |
| Gestión de docentes | Áreas, sedes, carga máxima semanal y diaria, y disponibilidad por franja. |
| Asignación de docentes | Asignación manual por curso y asignatura, o propuesta automática durante la generación. |
| Generación del horario | Distribución automática de las clases mediante un motor de optimización. |
| Publicación | Los docentes acceden únicamente a los horarios publicados. |
| Control de acceso | Tres roles (administrador, coordinador, docente) con permisos por sede. |

## Problema que resuelve

La elaboración manual de un horario exige cumplir simultáneamente un conjunto amplio de restricciones: un curso, un
docente o un espacio no pueden tener dos clases en la misma franja; cada asignatura debe recibir exactamente su
intensidad horaria; las horas de una asignatura deben distribuirse en la semana; y los docentes que trabajan en varias
sedes no pueden tener clases simultáneas. Una sede de 24 cursos requiere ubicar más de 800 clases semanales, y cada
cambio puede invalidar decisiones anteriores.

Smart Timetable Generator expresa estas condiciones como un modelo matemático y lo resuelve con Google OR-Tools
(CP-SAT). Cuando no es posible ubicar todas las clases sin infringir una regla, la aplicación ubica las que sí son
posibles e informa cuáles quedaron pendientes.

```mermaid
flowchart LR
    A[Plan de estudios<br/>asignaturas × grados × horas] --> D{{Generador}}
    B[Docentes<br/>áreas, carga, disponibilidad] --> D
    C[Cursos y espacios<br/>salones, salas especiales] --> D
    D --> E[Horario por curso]
    D --> F[Horario por docente]
    D --> G[Horario institucional]
```

---

## Organización de la documentación

| Objetivo | Sección |
|---|---|
| Aprender a usar la aplicación | [[Tutorial: primer horario|Tutorial-primer-horario]] |
| Realizar una tarea específica | Guías prácticas |
| Consultar un dato exacto | Referencia |
| Comprender el funcionamiento interno | [[Funcionamiento del generador|Funcionamiento-del-generador]] |

### Guías prácticas

- [[Instalación y arranque|Instalación-y-arranque]]
- [[Preparación del plan de estudios|Preparación-del-plan-de-estudios]]
- [[Configuración de docentes y disponibilidad|Configuración-de-docentes-y-disponibilidad]]
- [[Asignación de docentes|Asignación-de-docentes]]
- [[Generación y publicación de horarios|Generación-y-publicación-de-horarios]]
- [[Resolución de clases sin ubicar|Resolución-de-clases-sin-ubicar]]
- [[Guía del docente|Guía-del-docente]]
- [[Administración de usuarios y asignaturas|Administración-de-usuarios-y-asignaturas]]
- [[Configuración de un entorno de producción|Configuración-de-un-entorno-de-producción]]

### Referencia

- [[Roles y permisos|Roles-y-permisos]]
- [[Reglas del generador|Reglas-del-generador]]
- [[Glosario|Glosario]]

### Explicación

- [[Funcionamiento del generador|Funcionamiento-del-generador]]
- [[Preguntas frecuentes|Preguntas-frecuentes]]

---

La documentación técnica (arquitectura, API y pruebas) se encuentra en el
[README](https://github.com/jdeleonferreira/smart-timetable-generator#readme) y en los
[registros de decisiones de arquitectura](https://github.com/jdeleonferreira/smart-timetable-generator/tree/main/docs/adr).
