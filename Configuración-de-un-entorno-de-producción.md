Fuera del entorno Development, la aplicación no carga datos ni usuarios de ejemplo. Antes del primer arranque deben
configurarse los siguientes valores.

## Variables obligatorias

| Variable | Servicio | Descripción |
|---|---|---|
| `Jwt__SigningKey` | API | Clave aleatoria de al menos 32 caracteres para firmar los tokens de sesión. |
| `InitialAdmin__Email` | MigrationService | Correo del primer administrador. |
| `InitialAdmin__Password` | MigrationService | Contraseña inicial del primer administrador. |

> [!CAUTION]
> Configure estos valores como secretos o variables de entorno del servidor. No los incluya en archivos del
> repositorio, que es público.

## Primer arranque

1. Configure las variables indicadas.
2. Inicie la aplicación. El MigrationService crea la base de datos, los roles y el primer administrador.
3. Inicie sesión con el administrador y establezca una contraseña definitiva en **Usuarios** → **Nueva contraseña**.
4. Registre las asignaturas, los coordinadores y los docentes. Consulte
   [[Administración de usuarios y asignaturas|Administración-de-usuarios-y-asignaturas]].

> [!NOTE]
> El primer administrador se crea únicamente si no existe un usuario con el correo indicado. La modificación posterior
> de las variables no altera un administrador existente.
