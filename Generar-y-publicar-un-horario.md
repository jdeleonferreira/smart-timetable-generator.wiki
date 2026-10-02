# Generar y publicar un horario

**Quién:** coordinador de la sede o administrador.
**Dónde:** menú **Horarios**.
**Antes:** el plan de estudios y los docentes deben estar al día
([[Preparar el plan de estudios|Preparar-el-plan-de-estudios]],
[[Configurar docentes y disponibilidad|Configurar-docentes-y-disponibilidad]]).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Borrador: Nuevo horario
    Borrador --> Borrador: Generar (se puede repetir)
    Borrador --> Publicado: Publicar
    Publicado --> [*]
```

## 1. Crear el horario

1. Pulse **Nuevo horario**.
2. Elija el **Periodo académico** (obligatorio).
3. **Nombre**: opcional; se genera automáticamente.
4. Pulse **Crear**. Se abre el horario en **Borrador**, sin clases.

## 2. Generar

1. Pulse **Generar**.
2. Elija el **tiempo máximo de búsqueda**: **1**, **3** o **5 min**.
   - Con más tiempo el resultado suele tener menos huecos.
   - Termina antes si encuentra la mejor solución posible.
3. Pulse **Generar**.

Mientras busca verá **Generando**. Puede salir de la página: el progreso se recupera al volver.

Al terminar, el aviso muestra el resultado:

| Resultado | Significado | Qué hacer |
|---|---|---|
| **Completado** | Todas las clases se ubicaron. | Revisar y publicar. |
| **Completado con clases sin ubicar** | Faltó espacio para algunas horas; el mensaje dice cuáles. | Ver [[Resolver clases sin ubicar|Resolver-clases-sin-ubicar]]. |
| **Sin solución posible** / **Falló** | Los datos se contradicen o hubo un error. | Leer el mensaje, corregir y volver a generar. |

> [!IMPORTANT]
> Generar de nuevo **reemplaza** todas las clases del borrador. Las asignaciones manuales de docentes se conservan.

## 3. Revisar

| Pestaña | Muestra | Úsela para |
|---|---|---|
| **Por curso** | La semana de un curso | Comprobar que no hay huecos y que las materias están repartidas. |
| **Por docente** | La semana de un docente | Comprobar su carga diaria y sus horas libres. |
| **Institucional** | Todos los cursos en un día | Ver el colegio completo; útil para coordinación y portería. |

## 4. Publicar

Pulse **Publicar**. A partir de ese momento:

- Los **docentes** ven el horario (antes no).
- El horario ya **no se puede generar ni editar**. Para cambiarlo, cree un horario nuevo para el periodo.

> [!TIP]
> Antes de publicar, pida a uno o dos docentes que revisen su pestaña **Por docente** con usted.
