# Smart Timetable Generator

Genera los horarios de un colegio a partir de su **plan de estudios**: usted dice qué materias tiene cada grado y
cuántas horas a la semana, y la aplicación reparte las clases en la semana sin cruces de cursos, docentes ni salones.

> [!TIP]
> **¿Primera vez?** Siga el [[Tutorial: su primer horario|Tutorial-su-primer-horario]]. En unos 15 minutos genera y
> publica un horario completo con los datos de ejemplo.

---

## ¿Qué es?

Una aplicación web para coordinadores académicos. Reúne en un solo lugar el plan de estudios, los docentes y su
disponibilidad, y con eso **genera** el horario de toda la sede: por curso, por docente e institucional.

## ¿Para qué sirve?

- **Ahorrar semanas de trabajo manual.** Un colegio de 24 cursos tiene más de 800 clases semanales que cuadrar.
- **Cumplir el plan de estudios al pie de la letra.** Cada materia recibe exactamente sus horas semanales.
- **Tratar bien a los docentes.** Se respeta su carga máxima y las horas en que no pueden dictar clase.
- **Cuidar la jornada de los estudiantes.** Pocas horas de una misma materia por día y sin huecos en la jornada.
- **Cambiar sin miedo.** Si cambia el plan o un docente, se vuelve a generar en minutos.

## ¿Qué problema resuelve?

Armar un horario a mano obliga a cumplir muchas condiciones a la vez: un curso no puede tener dos clases al mismo
tiempo, un docente tampoco, una sala de informática tampoco; Matemáticas no debería caer cuatro veces el mismo día; el
profesor que trabaja los martes en otra sede no puede tener clase aquí ese día… Basta mover una clase para romper otra.

Smart Timetable Generator traduce esas condiciones a un modelo matemático y usa un motor de optimización
(Google OR-Tools, CP-SAT) que encuentra el mejor horario posible. Si algo no cabe, **no falla**: ubica todo lo que puede
y explica lo que faltó.

```mermaid
flowchart LR
    A[Plan de estudios<br/>materias × grados × horas] --> D{{Generador}}
    B[Docentes<br/>áreas, carga, disponibilidad] --> D
    C[Cursos y espacios<br/>salones, salas especiales] --> D
    D --> E[Horario por curso]
    D --> F[Horario por docente]
    D --> G[Horario institucional]
```

---

## Documentación

La wiki está organizada según lo que usted necesita en cada momento:

| Si quiere… | Lea |
|---|---|
| **Aprender** a usar la aplicación desde cero | [[Tutorial: su primer horario|Tutorial-su-primer-horario]] |
| **Hacer** una tarea concreta | Las **guías prácticas** (abajo) |
| **Consultar** un dato exacto | La **referencia** |
| **Entender** por qué funciona así | [[Cómo funciona el generador|Cómo-funciona-el-generador]] |

### Guías prácticas

- [[Instalar y arrancar|Instalar-y-arrancar]]
- [[Preparar el plan de estudios|Preparar-el-plan-de-estudios]]
- [[Configurar docentes y disponibilidad|Configurar-docentes-y-disponibilidad]]
- [[Asignar docentes a los cursos|Asignar-docentes-a-los-cursos]]
- [[Generar y publicar un horario|Generar-y-publicar-un-horario]]
- [[Resolver clases sin ubicar|Resolver-clases-sin-ubicar]]
- [[Guía del docente|Guía-del-docente]]
- [[Administrar usuarios y materias|Administrar-usuarios-y-materias]]
- [[Configurar un entorno real|Configurar-un-entorno-real]]

### Referencia

- [[Roles y permisos|Roles-y-permisos]]
- [[Reglas del generador|Reglas-del-generador]]
- [[Glosario|Glosario]]

### Explicación

- [[Cómo funciona el generador|Cómo-funciona-el-generador]]
- [[Preguntas frecuentes|Preguntas-frecuentes]]

---

¿Es desarrollador? La arquitectura, la API y las pruebas están en el
[README](https://github.com/jdeleonferreira/smart-timetable-generator#readme) y en las
[decisiones de arquitectura](https://github.com/jdeleonferreira/smart-timetable-generator/tree/main/docs/adr).
