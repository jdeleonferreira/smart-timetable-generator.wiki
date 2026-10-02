Esta guía describe la instalación y el arranque de la aplicación en un equipo de desarrollo o de pruebas, con los
datos de ejemplo.

## Requisitos

| Componente | Versión | Uso |
|---|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0.100 o superior | Compilación y ejecución de la API |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Versión vigente, en ejecución | Contenedor de SQL Server |
| [Node.js](https://nodejs.org/) | 22 o superior | Cliente web |
| Herramienta de EF Core | `dotnet tool install --global dotnet-ef` | Migraciones de la base de datos |

## Procedimiento

1. Clone el repositorio y compile la solución:

   ```bash
   git clone https://github.com/jdeleonferreira/smart-timetable-generator.git
   cd smart-timetable-generator
   dotnet build
   ```

2. Desde la raíz del repositorio, ejecute el orquestador:

   ```bash
   dotnet run --project tools/AppHost
   ```

3. Se abre el panel de .NET Aspire, que ejecuta las siguientes tareas:
   - Inicia SQL Server en un contenedor.
   - Aplica las migraciones y carga los datos de ejemplo (recurso **MigrationService**).
   - Inicia la API y el cliente web.

4. Cuando el recurso **web** figure en ejecución, abra su enlace.

> [!NOTE]
> El primer arranque requiere más tiempo: Docker descarga la imagen de SQL Server y Aspire instala las dependencias de
> npm del cliente web.

## Datos de ejemplo

En el entorno Development, el MigrationService carga la siguiente información:

| Elemento | Contenido |
|---|---|
| Sede | *Sede Principal*, jornada **Mañana**, de lunes a viernes. |
| Franjas | 8 por día. Tipo de jornada **A**: 45 minutos (6:30 a 13:15). Tipo **B**: 40 minutos, con un bloque final para proyectos de formación. |
| Año lectivo | 2026, con 4 periodos, festivos de Colombia y recesos. |
| Plan de estudios | Preescolar a 11º, en estado Borrador; entre 20 y 38 horas semanales según el grado. |
| Cursos | 2 por grado (A y B), 24 en total, cada uno con salón asignado. |
| Espacios especiales | Sala de informática, biblioteca, laboratorio de ciencias y cancha múltiple. |
| Docentes | Ficticios, en el número necesario por área; 22 horas semanales y 6 diarias como máximo. |

## Usuarios de ejemplo

La pantalla de inicio de sesión incluye el recuadro **Usuarios de ejemplo (desarrollo)**. Al hacer clic en una línea
se completan el correo y la contraseña.

| Usuario | Rol |
|---|---|
| `admin@colegio.local` | Administrador |
| `coordinador@colegio.local` | Coordinador de la Sede Principal |
| `docente@colegio.local` | Docente |

> [!WARNING]
> Estos usuarios se crean únicamente en el entorno Development. Para otros entornos, consulte
> [[Configuración de un entorno de producción|Configuración-de-un-entorno-de-producción]].

## Solución de problemas

| Síntoma | Causa | Acción |
|---|---|---|
| SQL Server no inicia. | Docker Desktop no está en ejecución. | Inicie Docker Desktop y vuelva a ejecutar el AppHost. |
| No se muestran los usuarios de ejemplo. | El MigrationService no ha finalizado. | Espere a que el recurso figure como *Finished* en el panel. |
| El cliente web no carga. | Aspire está instalando las dependencias de npm. | Espere a que el recurso **web** figure en ejecución. |

La documentación interactiva de la API está disponible en `https://localhost:7255/scalar/v1`.

**Siguiente paso:** [[Tutorial: primer horario|Tutorial-primer-horario]].
