# Instituto Horizonte, sitio web y gestión académica

Link: https://youtu.be/BZ62zpxtQEM

Aplicación web completa para una institución educativa. Tiene un **sitio público**, con la información de la institución, la oferta académica y un formulario de contacto, y un **panel administrativo** donde el personal gestiona alumnos, docentes, cursos y los mensajes recibidos. El panel está protegido con inicio de sesión por JWT y roles.

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)

## Partes del sistema

| Carpeta | Qué es | Detalle |
|---|---|---|
| [`frontend/`](frontend/) | Sitio público y panel administrativo en React con Vite | [frontend/README.md](frontend/README.md) |
| [`backend/`](backend/) | API REST en Spring Boot con Spring Security, JWT y PostgreSQL | [backend/README.md](backend/README.md) |

Cada carpeta tiene su propio README con su arquitectura, sus diagramas y las instrucciones completas.

## Arquitectura general

El sistema se desplegó en una sola máquina virtual. El navegador descarga el sitio (el build de Vite) por el puerto 80 y después la aplicación React llama a la API en el puerto 8080. La API es la única que habla con PostgreSQL, que corre en la misma máquina. Por eso el CORS del backend solo acepta el origen del sitio desplegado y el de Vite en desarrollo.

![Diagrama de despliegue del sistema](docs/diagramas/01-despliegue.svg)

## Qué se puede hacer

**En el sitio público**, cualquier visitante puede:
- Conocer la institución: historia, misión, equipo, instalaciones y convenios.
- Ver la oferta académica 2025 y descargar el calendario académico.
- Escribir por el formulario de contacto. El mensaje queda guardado en la base.

**En el panel administrativo**, después de iniciar sesión:
- `ADMIN` gestiona alumnos y docentes.
- `ADMIN` y `DOCENTE` gestionan cursos.
- El personal con sesión revisa los mensajes de contacto.

## Documentación por parte

| Tema | Dónde |
|---|---|
| Capas del backend y cadena de seguridad | [backend/README.md#arquitectura](backend/README.md#arquitectura) |
| Login con JWT y petición protegida | [backend/README.md#seguridad](backend/README.md#seguridad) |
| Tablas y endpoints de la API | [backend/README.md#modelo-de-datos](backend/README.md#modelo-de-datos), [backend/README.md#api](backend/README.md#api) |
| Páginas y mapa de navegación | [frontend/README.md#navegación](frontend/README.md#navegación) |
| Qué endpoint usa cada página | [frontend/README.md#conexión-con-el-backend](frontend/README.md#conexión-con-el-backend) |

## Cómo correrlo en local

1. **Base de datos**: crea en PostgreSQL la base `institucion_db` con el usuario `admin` (los datos están en `backend/src/main/resources/application.properties`).
2. **Backend**: dentro de `backend/`, ejecuta `./mvnw spring-boot:run`. La API queda en `http://localhost:8080`.
3. **Primer usuario**: crea un administrador con `POST /api/auth/register` (hay un [ejemplo con curl](backend/README.md#ejemplo-con-curl)).
4. **Frontend**: dentro de `frontend/`, cambia la URL `172.210.137.100` por `localhost` en `src/pages/` y ejecuta `npm install` y `npm run dev`. El sitio queda en `http://localhost:5173`.

## Limitaciones conocidas

Es un proyecto académico. Las limitaciones de seguridad y de código están explicadas en cada parte: [backend](backend/README.md#limitaciones-conocidas) y [frontend](frontend/README.md#limitaciones-conocidas).

## Historial

Este repositorio junta dos repositorios que antes estaban separados (`institucion_back_end` e `institucion_front_end`). Se conservó el historial completo de commits de cada uno dentro de su carpeta.
