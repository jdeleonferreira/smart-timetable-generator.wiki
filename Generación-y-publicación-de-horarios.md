| | |
|---|---|
| **Rol** | Coordinador de la sede o administrador. |
| **Ubicación** | Menú **Horarios**. |
| **Requisitos previos** | Plan de estudios ([[Preparación del plan de estudios|Preparación-del-plan-de-estudios]]) y docentes ([[Configuración de docentes y disponibilidad|Configuración-de-docentes-y-disponibilidad]]) actualizados. |

## Ciclo de vida de un horario

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Borrador: Nuevo horario
    Borrador --> Borrador: Generar
    Borrador --> Publicado: Publicar
    Publicado --> [*]
```

## 1. Crear el horario

1. Haga clic en **Nuevo horario**.
2. Seleccione el **Periodo académico** (campo obligatorio).
3. **Nombre** (opcional): si se deja vacío, se asigna automáticamente.
4. Haga clic en **Crear**. El horario se abre en estado **Borrador**, sin clases.

## 2. Generar el horario

1. Haga clic en **Generar**.
2. Seleccione el tiempo máximo de búsqueda: **1 min**, **3 min** o **5 min**. Un tiempo mayor permite explorar más
   combinaciones y reducir las franjas libres intermedias. El proceso finaliza antes del límite si se demuestra que la
   solución encontrada es óptima.
3. Haga clic en **Generar**.

Durante el proceso se muestra el estado **Generando**. La generación continúa en segundo plano aunque se abandone la
página.

Al finalizar se muestra uno de los siguientes estados:

| Estado | Significado | Acción |
|---|---|---|
| **Completado** | Todas las clases fueron ubicadas. | Revisar y publicar. |
| **Completado con clases sin ubicar** | Una o más horas no pudieron ubicarse sin infringir una regla; el mensaje detalla cuáles. | Consultar [[Resolución de clases sin ubicar|Resolución-de-clases-sin-ubicar]]. |
| **Sin solución posible** | Los datos contienen restricciones incompatibles. | Revisar el mensaje, corregir los datos y generar nuevamente. |
| **Falló** | Se produjo un error durante el proceso. | Revisar el mensaje y generar nuevamente. |

> [!IMPORTANT]
> Cada generación reemplaza todas las clases del borrador. Las asignaciones manuales de docentes se conservan.

## 3. Revisar el horario

| Pestaña | Contenido | Verificación recomendada |
|---|---|---|
| **Por curso** | Semana de un curso. | Ausencia de franjas libres intermedias y distribución de las asignaturas. |
| **Por docente** | Semana de un docente. | Carga diaria y franjas libres. |
| **Institucional** | Todos los cursos en un día. | Visión de conjunto de la sede. |

## 4. Publicar el horario

Haga clic en **Publicar**. A partir de la publicación:

- Los docentes pueden consultar el horario.
- El horario no admite nuevas generaciones ni modificaciones. Para introducir cambios, cree un horario nuevo para el
  mismo periodo.

> [!TIP]
> Antes de publicar, se recomienda validar la pestaña **Por docente** con una muestra de docentes.
