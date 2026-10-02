# Instalar y arrancar

Cómo poner la aplicación en marcha en un equipo de desarrollo o de pruebas, con los datos de ejemplo.

## Requisitos

| Programa | Versión | Para qué |
|---|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0.100 o superior | Compilar y ejecutar la API |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Reciente, **abierto** | SQL Server corre en un contenedor |
| [Node.js](https://nodejs.org/) | 22 o superior | Cliente web |
| Herramienta de EF Core | `dotnet tool install --global dotnet-ef` | Migraciones de la base de datos |

## Pasos

1. Descargue el código y compílelo:

   ```bash
   git clone https://github.com/jdeleonferreira/smart-timetable-generator.git
   cd smart-timetable-generator
   dotnet build
   ```

2. Arranque todo desde la raíz del repositorio:

   ```bash
   dotnet run --project tools/AppHost
   ```

3. Se abre el **panel de Aspire**. Espere a que los recursos estén en ejecución. Aspire, por su cuenta:
   - levanta SQL Server en un contenedor,
   - aplica las migraciones y carga los datos de ejemplo (recurso **MigrationService**),
   - arranca la API y el cliente web.

4. Abra el enlace del recurso **web**: es la aplicación.

> [!NOTE]
> La primera vez tarda varios minutos: Docker descarga la imagen de SQL Server y Aspire instala los paquetes de npm.

## Qué trae el colegio de ejemplo

| Dato | Valor |
|---|---|
| Sede | *Sede Principal*, jornada **Mañana**, de lunes a viernes |
| Horas de clase | 8 por día. Tipo **A**: 45 min (6:30 a 13:15). Tipo **B**: 40 min, con tiempo para proyectos al final |
| Año lectivo | 2026, con 4 periodos, festivos de Colombia y recesos |
| Plan de estudios | Preescolar a 11º; de 20 a 38 horas semanales según el grado |
| Cursos | 2 por grado (A y B), 24 en total, cada uno con su salón |
| Espacios especiales | Sala de informática, biblioteca, laboratorio de ciencias y cancha |
| Docentes | Ficticios, los necesarios por área, con 22 horas semanales y máximo 6 por día |

## Usuarios de ejemplo

La pantalla de inicio de sesión muestra el recuadro **Usuarios de ejemplo (desarrollo)**: pulse uno para rellenar el
correo y la contraseña.

| Usuario | Rol |
|---|---|
| `admin@colegio.local` | Administrador |
| `coordinador@colegio.local` | Coordinador de la Sede Principal |
| `docente@colegio.local` | Docente |

> [!WARNING]
> Estos usuarios y sus contraseñas existen **solo en Development**. Para un entorno real vea
> [[Configurar un entorno real|Configurar-un-entorno-real]].

## Si algo falla

| Síntoma | Solución |
|---|---|
| La base de datos no arranca | Abra Docker Desktop y vuelva a ejecutar el AppHost. |
| No aparecen usuarios de ejemplo | Espere a que **MigrationService** termine (estado *Finished* en el panel). |
| El cliente web no carga | Aspire sigue instalando paquetes de npm; espere a que **web** esté en ejecución. |
| Necesita la API directamente | La documentación interactiva está en `https://localhost:7255/scalar/v1`. |

**Siguiente:** [[Tutorial: su primer horario|Tutorial-su-primer-horario]].
