# Frontend de la institución educativa

Sitio web del **Instituto Horizonte** hecho con React y Vite. Tiene dos partes: un **sitio público** con la información de la institución y un formulario de contacto, y un **panel administrativo** para gestionar alumnos, docentes, cursos y mensajes después de iniciar sesión.

Consume la API de [institucion_back_end](https://github.com/dannygetcode/institucion_back_end).

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?logo=reactrouter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

## Contenido

1. [Qué incluye](#qué-incluye)
2. [Navegación](#navegación)
3. [Conexión con el backend](#conexión-con-el-backend)
4. [Cómo ejecutarlo](#cómo-ejecutarlo)
5. [Estructura del proyecto](#estructura-del-proyecto)
6. [Limitaciones conocidas](#limitaciones-conocidas)

## Qué incluye

### Sitio público

| Página | Ruta | Contenido |
|---|---|---|
| Inicio | `/` | Bienvenida con video, oferta académica, programas complementarios, noticias con calendario y enlaces útiles (incluye el calendario académico 2025 en PDF) |
| Nosotros | `/nosotros` | Quiénes somos, historia, misión, equipo, instalaciones, acreditaciones y convenios |
| Oferta | `/oferta` | Oferta académica 2025 por nivel |
| Contacto | `/contacto` | Formulario que envía un mensaje al backend y mapa de ubicación |
| Login | `/login` | Inicio de sesión del personal |

### Panel administrativo

| Página | Ruta | Qué permite |
|---|---|---|
| Alumnos | `/alumnos` | Listar, crear, editar y eliminar alumnos |
| Docentes | `/docentes` | Listar, crear, editar y eliminar docentes |
| Cursos | `/cursos` | Listar, crear, editar y eliminar cursos |
| Mensajes | `/mensajes` | Ver los mensajes que llegaron por el formulario de contacto |
| Opciones | `/opciones` | Maqueta de configuración (cambiar contraseña, perfil, idioma, modo oscuro), todavía sin funcionalidad |

Las confirmaciones y alertas (guardar, eliminar, error de login) usan SweetAlert2.

## Navegación

El sitio público comparte la barra `NavBar` y el panel comparte el menú lateral `Sidebar`. Al iniciar sesión, el token queda en `localStorage` y la app lleva al usuario a `/alumnos`. **Cerrar sesión** borra el token y vuelve a `/login`.

Las rutas del panel no tienen un guardia en React: si alguien entra sin token, la página se abre pero el backend rechaza las peticiones. La protección real está en el backend, que valida el JWT y el rol en cada llamada.

![Mapa de navegación del frontend](docs/diagramas/01-navegacion.svg)

## Conexión con el backend

Las páginas llaman a la API con `fetch`. Las del panel envían el token guardado como `Authorization: Bearer <token>`.

| Página | Endpoints |
|---|---|
| `Login.jsx` | `POST /api/auth/login` |
| `Contacto.jsx` | `POST /api/mensajes` (público) |
| `Alumnos.jsx` | `GET`, `POST`, `PUT`, `DELETE` `/api/alumnos` |
| `Docentes.jsx` | `GET`, `POST`, `PUT`, `DELETE` `/api/docentes` |
| `Cursos.jsx` | `GET`, `POST`, `PUT`, `DELETE` `/api/cursos` |
| `Mensajes.jsx` | `GET /api/mensajes` |

La URL del backend está escrita directamente en cada archivo como `http://172.210.137.100:8080`, que es la máquina virtual donde se desplegó el proyecto. Para trabajar en local, cámbiala por `http://localhost:8080` en los archivos de la tabla (por ejemplo, buscando y reemplazando `172.210.137.100` en `src/pages/`).

## Cómo ejecutarlo

Requisitos: Node.js 18 o superior y el [backend](https://github.com/dannygetcode/institucion_back_end) corriendo.

```bash
npm install
npm run dev
```

Abre `http://localhost:5173`. El backend ya acepta CORS desde ese origen.

Para entrar al panel necesitas un usuario creado en el backend con `POST /api/auth/register` (ver su README).

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga en caliente |
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve localmente lo generado en `dist/` |
| `npm run lint` | Revisa el código con ESLint |

## Estructura del proyecto

```
src/
├── main.jsx            Rutas de la aplicación (React Router)
├── index.css           Estilos globales y del panel
├── components/
│   ├── NavBar.jsx      Barra del sitio público
│   ├── Sidebar.jsx     Menú lateral del panel y cierre de sesión
│   ├── programs.jsx    Datos de los programas académicos
│   ├── complementary.jsx
│   └── Icons.jsx
└── pages/              Una página por ruta (Home, Nosotros, Oferta, Contacto,
                        Login, Alumnos, Docentes, Cursos, Mensajes, AdminLayout)
public/
├── img/                Imágenes de la institución y video de presentación
└── Calendario_Academico_Diseñado_Instituto_Horizonte_2025.pdf
```

## Limitaciones conocidas

- **URL del backend repetida en cada página.** Lo ideal sería una variable de entorno de Vite (`VITE_API_URL`) leída desde un solo lugar.
- **Sin guardia de rutas.** Las páginas del panel no comprueban si hay sesión antes de mostrarse.
- **El token vive en `localStorage`**, accesible desde JavaScript. Para algo en producción sería mejor una cookie `httpOnly`.
- **Enlace del calendario en PDF.** Apunta a `/public/...`. En el build de Vite los archivos de `public/` se sirven desde la raíz, así que en producción la ruta correcta es `/Calendario_Academico_...pdf`.
- **Calendario de noticias de ejemplo.** El calendario de Google incrustado en Inicio usa una cuenta de ejemplo.
