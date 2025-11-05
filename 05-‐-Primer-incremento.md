## **Primer incremento:**
 
**Versión 1.0 – Base del sistema (MVP)**

**Objetivo: Tener un sistema mínimo, pero ya funcional.**

•Módulo de login y registro
 - Registro de usuarios con RUT (o correo).
 - Login y recuperación de contraseña.
 - Roles básicos: jugador, entrenador, organizador.

•Módulo de inscripción de equipos (básico):
 - Crear equipos con nombre y logo.
 - Asignar jugadores a un equipo (sin validaciones avanzadas aún).

• Usuarios no autenticados:
 - Ver listado básico de equipos y campeonatos.

## **Requerimientos:**

Módulo de login y registro:
- REQ – 12: El usuario podrá registrarse ingresando sus datos en un formulario, sin embargo, si su rut ya está registrado, se le dará la opción de iniciar sesión con su nombre de usuario y clave. También debe tener la opción de solicitar el envió de su clave al correo. 
- REQ – 13: Si el usuario tiene problemas para inscribirse debe poder comunicarse con soporte técnico. 

Módulo de registro de personas:
- REQ – 12: El usuario que se inscriba a si mismo deberá poder elegir su rol, como árbitro, jugador o representante. 

Módulo de inscripción de equipos:
- REQ – 01: El sistema debe permitir que los equipos se puedan inscribir por medio de un formulario, almacenando sus datos y logos.
- REQ – 02: El sistema debe permitir que los equipos inscriban hasta 30 jugadores como máximo más el entrenador. 
- REQ – 03: Si el jugador está inscrito en otro equipo, el usuario deberá pedir el cambio del jugador, la cual debe ser aceptada por el equipo donde está inscrito o por el mismo jugador, para hacer efectivo el cambio.

Modulo perfil gestor de equipos:
- REQ – 19: El usuario podrá ver todos los equipos que gestiona.
- REQ -20: El gestor del equipo podrá agregar, editar y borrar jugadores e información sobre el club.

Modulo usuario no autentificado:
- REQ – 28: El usuario deberá poder ver el listado de campeonatos.
- REQ – 33: El usuario podrá ver los equipos existentes y filtrar por región o buscar por nombre. 

## **Diseño de la base de datos:**

Entidades y atributos:

Usuario:
- Id (int, PK)
- Correo (string)
- Contraseña (string)

Roles
- Id (int, PK)
- Nombre (string)
- Descripcion (string)

UsuariosRoles:
- Id (int, PK)
- UsuarioID (int, FK → Usuario.Id)
- RolesID (int, FK → Roles.Id)

Equipo
- Id (int, PK)
- Nombre (string)
- RutaLogo (string)
- ComunaID (int, FK → Comuna.Id)
- UsuarioID (int, FK → Usuario.Id)

Jugador
- Id (int, PK)
- Nombre (string)
- Rut (string)
- RutaCopiaDocumento (string)
- Apellido (string)
- FechaNacimiento (DateOnly)
- Correo (string)
- NumeroTelefono (string)
- UsuarioID (int, FK → Usuario.Id)

Campeonato
- Id (int, PK)
- Nombre (string)
- ComunaID (int, FK →  Comuna.Id)
- FechaInicio (DateOnly)
- FechaTermino (DateOnly)

Region
- Id (int, PK)
- Nombre (string)

Comuna
- Id (int, PK)
- Nombre (string)
- RegionID (int, FK → Region.Id)

