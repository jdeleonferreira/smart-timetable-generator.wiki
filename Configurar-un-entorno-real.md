# Configurar un entorno real

Fuera de **Development** la aplicación no carga datos ni usuarios de ejemplo. Antes de arrancarla necesita tres valores.

## Variables obligatorias

| Variable | Servicio | Valor |
|---|---|---|
| `Jwt__SigningKey` | API | Llave aleatoria de **al menos 32 caracteres** para firmar las sesiones. |
| `InitialAdmin__Email` | MigrationService | Correo del primer administrador. |
| `InitialAdmin__Password` | MigrationService | Contraseña inicial del primer administrador. |

> [!CAUTION]
> Configure estos valores como **secretos** o **variables de entorno** del servidor. **Nunca** los escriba en archivos
> del repositorio: es público.

## Primer arranque

1. Configure las variables.
2. Arranque la aplicación. El **MigrationService** crea la base de datos, los roles y el primer administrador.
3. Entre con ese administrador y fije una contraseña definitiva desde **Usuarios** → **Nueva contraseña**.
4. Cree las materias, los coordinadores y los docentes
   ([[Administrar usuarios y materias|Administrar-usuarios-y-materias]]).

> [!NOTE]
> El primer administrador se crea solo si aún no existe un usuario con ese correo. Cambiar las variables después no
> modifica un administrador existente.
