# XAE Projects - Xavierian Aerospace Engineering

Portal web para la gestión de proyectos del semillero de Ingeniería Aeroespacial de la Pontificia Universidad Javeriana.

## Descripción

Aplicación Angular con estética industrial-espacial inspirada en interfaces de los años 80s (estilo Alien, Blade Runner). Permite gestionar proyectos, tareas y miembros del semillero XAE.

## Tecnologías

- **Framework**: Angular 21
- **Estilos**: SCSS con temática retro-futurista
- **Fuentes**: Orbitron (títulos) + Roboto Mono (texto)
- **Colores principales**: Cyan (#00ffff), Amber (#ffaa00)
- **Arquitectura**: Modular con lazy loading
- **Mock Server**: json-server con middleware personalizado

## Instalación

```bash
# Clonar el repositorio
git clone <tu-repositorio>
cd xae-web-app

# Instalar dependencias
npm install
```

## Ejecución

```bash
# Solo Mock Server (para probar con Postman)
npm run server

# Solo Angular (desarrollo)
npm start

# Ambos juntos (recomendado)
npm run start:full
```

- **Angular**: http://localhost:4200
- **Mock Server API**: http://localhost:3000

## Credenciales de Prueba

| Email | Contraseña | Rol |
|-------|------------|-----|
| `demo@javeriana.edu.co` | `demo123` | Miembro |
| `admin@javeriana.edu.co` | `admin123` | Administrador |

## Endpoints API (Testables con Postman)

### Autenticación
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/auth/login` | Iniciar sesión |
| POST | `/api/v1/auth/register` | Registrar usuario |
| POST | `/api/v1/auth/refresh` | Refrescar token JWT |
| GET | `/api/v1/user/profile` | Perfil usuario autenticado |

### Datos
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/projects` | Lista de proyectos |
| GET | `/api/v1/projects/:id` | Detalle de proyecto |
| GET | `/api/v1/members` | Lista de miembros |
| GET | `/api/v1/members/:id` | Detalle de miembro |
| GET | `/api/v1/tasks` | Lista de tareas |
| GET | `/api/v1/printer` | Info de impresora 3D |
| GET | `/api/v1/reservations` | Reservas de impresora |
| POST | `/api/v1/reservations` | Nueva reserva |



## Estructura del Proyecto

```
xae-web-app/
├── server/                  # Mock Server
│   ├── db.json              # Base de datos JSON
│   ├── routes.json          # Mapeo de rutas
│   └── middleware.js        # Lógica de autenticación
├── src/app/
│   ├── core/                # Servicios singleton, guards, interceptors
│   │   ├── guards/          # AuthGuard, RoleGuard
│   │   ├── interceptors/    # Auth, Error interceptors
│   │   ├── models/          # Interfaces (User, Project, Task)
│   │   └── services/        # API, Auth, Notification
│   ├── features/            # Módulos de funcionalidad (lazy loaded)
│   │   ├── admin/           # Panel de administración
│   │   ├── auth/            # Login, Register
│   │   ├── home/            # Página principal con stats
│   │   ├── members/         # Gestión de miembros
│   │   ├── printer/         # Reserva de impresora 3D
│   │   ├── profile/         # Perfil de usuario
│   │   ├── projects/        # Lista y detalle de proyectos
│   │   └── tasks/           # Gestión de tareas
│   ├── layout/              # Componentes de layout
│   └── shared/              # Componentes reutilizables
└── package.json
```

## Funcionalidades

### Públicas
- Página de inicio con estadísticas y proyectos destacados
- Login y registro de usuarios
- Vista de proyectos públicos

### Autenticadas
- Dashboard con métricas personalizadas
- Gestión de proyectos (CRUD)
- Gestión de tareas
- Perfil de usuario
- Listado de miembros
- Reserva de impresora 3D

### Administrador
- Panel de administración
- Gestión de usuarios y roles


## Notas Técnicas

- **Mock Server**: Usa json-server con middleware personalizado para simular autenticación JWT
- **Tokens JWT**: Se generan tokens simulados con estructura válida
- **Endpoints Reales**: Todos los endpoints son testables con Postman
- **Imágenes**: Se usan placeholders de picsum.photos para las imágenes de proyectos
- **Responsive**: Diseño adaptable a móviles y tablets

## Desarrollo con IA

Este proyecto fue desarrollado con asistencia de IA (Claude/Anthropic) para:
- Implementación de estilos CSS/SCSS
- Creación del mock server
- Debugging y optimización

## Licencia

Proyecto académico - Pontificia Universidad Javeriana, 2025

---

**XAE - Xavierian Aerospace Engineering**  
