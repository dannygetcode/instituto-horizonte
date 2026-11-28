# Backend de la institución educativa

API REST del sitio web del **Instituto Horizonte**. Gestiona alumnos, docentes y cursos, recibe los mensajes del formulario de contacto y protege el panel administrativo con inicio de sesión por JWT y roles.

Es el backend de [institucion_front_end](https://github.com/dannygetcode/institucion_front_end).

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-institucion__db-336791?logo=postgresql&logoColor=white)

## Contenido

1. [Qué incluye](#qué-incluye)
2. [Arquitectura](#arquitectura)
3. [Seguridad](#seguridad)
4. [Modelo de datos](#modelo-de-datos)
5. [API](#api)
6. [Cómo ejecutarlo](#cómo-ejecutarlo)
7. [Estructura del proyecto](#estructura-del-proyecto)
8. [Limitaciones conocidas](#limitaciones-conocidas)

## Qué incluye

| Módulo | Qué hace |
|---|---|
| `alumno` | CRUD de alumnos (nombre, apellido, correo y programa) |
| `docente` | CRUD de docentes (nombre, apellido, correo y área) |
| `curso` | CRUD de cursos (código, nombre, descripción y créditos) |
| `mensaje` | Guarda los mensajes del formulario de contacto y los lista para el personal |
| `security` | Registro, inicio de sesión, emisión y validación de JWT, roles `ADMIN`, `DOCENTE` y `ALUMNO` |
| `controller` | `GET /api/ping` para comprobar que el servicio está arriba |

## Arquitectura

El código está organizado por módulo de negocio (`alumno`, `docente`, `curso`, `mensaje`), y cada módulo tiene sus capas: `controller`, `service`, `repository`, `entity` y `dto`. Los controladores reciben y devuelven DTO, así que las entidades JPA no salen directo por la API (salvo en `mensaje`, que devuelve la entidad `Mensaje`).

Antes de llegar a un controlador, cada petición pasa por `JwtAuthFilter`, que lee el token del encabezado `Authorization` y, si es válido, deja al usuario autenticado con su rol. `SecurityConfig` decide después qué rol puede entrar a cada ruta. `AuthController` es el único controlador que usa el repositorio directamente, sin una capa de servicio.

![Diagrama de componentes del backend](docs/diagramas/01-componentes.svg)

## Seguridad

La autenticación no usa sesiones: cada petición protegida lleva su JWT. El flujo completo tiene dos partes.

1. **Login.** `AuthController` valida usuario y contraseña con el `AuthenticationManager` de Spring (las contraseñas se guardan con BCrypt). Si son correctas, `JwtService` firma un token HS256 con el nombre de usuario que vence en 24 horas, y el frontend lo guarda.
2. **Petición protegida.** El frontend manda el token como `Authorization: Bearer <token>`. `JwtAuthFilter` extrae el usuario, carga sus datos con `UserDetailsServiceImpl`, comprueba la firma y la vigencia, y registra la autenticación con su rol.

![Secuencia de login y de una petición protegida](docs/diagramas/02-secuencia-autenticacion.svg)

### Permisos por ruta

| Ruta | Quién puede entrar |
|---|---|
| `/api/auth/**` | Cualquiera |
| `POST /api/mensajes` | Cualquiera (formulario de contacto) |
| `/api/alumnos/**`, `/api/docentes/**` | `ADMIN` |
| `/api/cursos/**` | `ADMIN` o `DOCENTE` |
| Cualquier otra, incluido `GET /api/mensajes` | Cualquier usuario autenticado |

CORS acepta peticiones desde `http://localhost:5173` (Vite en desarrollo) y `http://172.210.137.100` (la máquina virtual donde se desplegó el frontend), con los métodos `GET`, `POST`, `PUT` y `DELETE`.

## Modelo de datos

Hibernate crea y actualiza las tablas al arrancar (`ddl-auto=update`). Las tablas son independientes, sin claves foráneas entre ellas.

| Tabla | Entidad | Columnas |
|---|---|---|
| `alumnos` | `AlumnoEntity` | `id`, `nombre`, `apellido`, `correo`, `programa` |
| `docentes` | `DocenteEntity` | `id`, `nombre`, `apellido`, `correo`, `area` |
| `cursos` | `CursoEntity` | `id`, `codigo`, `nombre`, `descripcion`, `creditos` |
| `mensaje` | `Mensaje` | `id`, `nombre`, `email`, `asunto`, `contenido` (TEXT), `fecha_envio` |
| `usuarios` | `UsuarioEntity` | `id`, `username` (único), `password` (hash BCrypt), `rol` |

Todos los `id` son autoincrementales.

## API

Base: `http://localhost:8080`

### Autenticación

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| `POST` | `/api/auth/register` | `{ "username", "password", "rol" }` | `200` "Usuario creado exitosamente." o `400` si ya existe |
| `POST` | `/api/auth/login` | `{ "username", "password" }` | `200 { "token": "..." }` o `401` |

### Alumnos, docentes y cursos

Los tres recursos tienen las mismas operaciones. Cambia `alumnos` por `docentes` o `cursos`.

| Método | Ruta | Qué hace |
|---|---|---|
| `GET` | `/api/alumnos` | Lista todos |
| `GET` | `/api/alumnos/{id}` | Devuelve uno |
| `POST` | `/api/alumnos` | Crea uno |
| `PUT` | `/api/alumnos/{id}` | Actualiza uno |
| `DELETE` | `/api/alumnos/{id}` | Elimina uno |

### Mensajes y salud

| Método | Ruta | Qué hace |
|---|---|---|
| `POST` | `/api/mensajes` | Guarda un mensaje `{ "nombre", "email", "asunto", "contenido" }` con la fecha actual |
| `GET` | `/api/mensajes` | Lista los mensajes recibidos |
| `GET` | `/api/ping` | Responde si el backend está funcionando |

### Ejemplo con curl

```bash
# 1. Crear un administrador
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"cambiar123","rol":"ADMIN"}'

# 2. Iniciar sesión y copiar el token
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"cambiar123"}'

# 3. Usar el token
curl http://localhost:8080/api/alumnos -H "Authorization: Bearer <token>"
```

## Cómo ejecutarlo

Requisitos: Java 17 y PostgreSQL. Maven no hace falta, porque el proyecto trae el wrapper `mvnw`.

1. Crea la base y el usuario que espera `src/main/resources/application.properties`:

   ```sql
   CREATE USER admin WITH PASSWORD 'admin123';
   CREATE DATABASE institucion_db OWNER admin;
   ```

   Si usas otros datos, cambia `spring.datasource.url`, `username` y `password` en ese archivo.

2. Arranca la API:

   ```bash
   ./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
   ```

   Queda en `http://localhost:8080`. Comprueba con `curl http://localhost:8080/api/ping`.

3. Crea el primer usuario con `/api/auth/register`, como en el [ejemplo](#ejemplo-con-curl).

Para generar el `.jar`: `./mvnw clean package` y luego `java -jar target/backend-0.0.1-SNAPSHOT.jar`.

## Estructura del proyecto

```
src/main/java/com/institucion/backend/
├── InstitucionBackendApplication.java
├── alumno/      controller, dto, entity, repository, service
├── curso/       controller, dto, entity, repository, service
├── docente/     controller, dto, entity, repository, service
├── mensaje/     controller, dto, entity, repository, service (interfaz + Impl)
├── controller/  PingController
├── config/      SecurityConfig (reglas, CORS, BCrypt)
└── security/    AuthController, JwtService, JwtAuthFilter, UserDetailsServiceImpl,
                 UsuarioEntity, UsuarioRepository, Role
```

`security/WebSecurityConfig.java` está todo comentado: es una configuración anterior con Basic Auth que quedó reemplazada por `SecurityConfig`.

## Limitaciones conocidas

Es un proyecto académico. Antes de usarlo en producción habría que resolver esto:

- **El registro es público y deja elegir el rol.** Cualquiera puede llamar a `/api/auth/register` con `"rol": "ADMIN"`. Debería quedar restringido a un administrador.
- **Secretos en el código.** La clave del JWT está escrita en `JwtService` y las credenciales de la base en `application.properties`. Deberían leerse de variables de entorno.
- **`@PreAuthorize` no tiene efecto.** `MensajeController` lo usa para limitar `GET /api/mensajes` a `ADMIN` y `DOCENTE`, pero falta `@EnableMethodSecurity`, así que hoy cualquier usuario autenticado puede leer los mensajes.
- **Sin validación ni manejo de errores.** Los DTO no tienen anotaciones de validación, y buscar o actualizar un id que no existe devuelve `200` con cuerpo vacío en lugar de `404`.
- **Sin pruebas propias.** Solo está la prueba que genera Spring Initializr.
