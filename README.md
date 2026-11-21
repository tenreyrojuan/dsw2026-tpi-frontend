# Sistema de Gestión de Turnos Médicos - Frontend

> Trabajo Práctico Integrador - Desarrollo de Software 2026  
> UTN - Facultad Regional Tucumán

> [IR A RAMA DEVELOPMENT](https://github.com/tenreyrojuan/dsw2026-tpi-frontend/tree/development)

---

## Integrantes del Grupo

| Nombre y Apellido                 | Legajo | Email                      |
| --------------------------------- | ------ | -------------------------- |
| Alarcón Trevisani, Lucas Leonardo | 62478  | lucasalarcon1995@gmail.com |
| Alicata, Luciano Antonio		    	| 60253  | lucianoaalicata@gmail.com  |
| Tenreyro, Juan Eduardo            | 60850  | tenreyrojuan1@gmail.com    |
| Valdecantos, Joaquín              | 60326  | joacovaldecantos@gmail.com |

---

## Requisitos Previos

Antes de comenzar, se debe de tener instalado:

- [Node.js 20.19 o superior](https://nodejs.org/) (incluye `npm`)
- [Git](https://git-scm.com/)
- El **backend** del proyecto en ejecución: [dsw2026-tpi](https://github.com/tenreyrojuan/dsw2026-tpi) (seguir su README)

### Recomendado
- Sistema operativo Windows 10 o superior
- Visual Studio Code

---

## Configuración y Ejecución Local

### 1. Clonar el repositorio y situarse en la rama development

- Se recomienda crear un directorio en el que desee tener el proyecto, luego abrir el Bash de Git desde dicho directorio, para pegar y ejecutar el siguiente comando:

```bash
git clone https://github.com/tenreyrojuan/dsw2026-tpi-frontend
cd dsw2026-tpi-frontend
git checkout development
```

### 2. Configurar la URL del backend

Abrir el archivo `.env.development` (en la raíz del proyecto) y verificar la variable de entorno:

```env
VITE_BACKEND_URL=http://localhost:5278/
```

> Debe coincidir con la URL en la que se levanta la API. Si el backend se ejecuta con el perfil `https`, usar `https://localhost:7075/` (esto se puede ver en el `launchSettings.json` del back). Si usa otro puerto, modifique el valor acorde a su entorno.

### 3. Instalar las dependencias

Desde la raíz del proyecto abrimos PowerShell o la Terminal:

```Powershell
npm install
```

### 4. Verificar que el backend esté en ejecución y tenga datos base

Antes de iniciar el front, la API debe estar levantada (ver el README del backend). Además:

- Debe existir al menos **un administrador** registrado (el backend no lo crea por seed, se registra desde Swagger con `POST /api/auth/admin/register`).
- Los **pacientes no necesitan registro previo**: se registran automáticamente la primera vez que inician sesión.

### 5. Ejecutar la aplicación

```Powershell
npm run dev
```

La aplicación se levantará en:
- **HTTP**: `http://localhost:5173`

### 6. Acceder a la aplicación

Una vez en ejecución, abrir en el navegador:

| Perfil        | URL                                  |
| ------------- | ------------------------------------ |
| Paciente      | `http://localhost:5173/login`        |
| Administrador | `http://localhost:5173/admin/login`  |

### Otros comandos útiles

```Powershell
npm run lint           # Revisa el código con ESLint
npm run format:check   # Verifica el formato con Prettier
npm run format         # Aplica el formato con Prettier
npm run build          # Genera los archivos de producción en /dist
npm run preview        # Sirve localmente el build de producción
```

---

## Arquitectura del Proyecto

El proyecto sigue una **Screaming Architecture**: las carpetas de `src/modules` expresan el dominio del negocio (médicos, especialidades, pacientes, turnos) y no una división puramente técnica. Dentro de cada módulo, el flujo es siempre el mismo:

```
┌───────────────────────────────────┐
│         pages / components        │  ← Vistas y componentes de presentación
│        (Capa de Presentación)     │     (solo renderizan y componen)
├───────────────────────────────────┤
│              hooks                │  ← Custom Hooks: estado y lógica de la vista
│          (Capa de Lógica)         │
├───────────────────────────────────┤
│             services              │  ← Una función por endpoint del backend
│        (Capa de Acceso a API)     │
├───────────────────────────────────┤
│        shared/api (axios)         │  ← Instancia única de axios con interceptores
│      (Capa de Infraestructura)    │     (token JWT y manejo de 401)
└───────────────────────────────────┘
```

### Estructura de carpetas

```
src/
├── App.jsx                 ← Definición de rutas y rutas protegidas
├── main.jsx
└── modules/
    ├── auth/               ← Sesión: AuthProvider, useAuth, ProtectedRoute, login de administrador
    ├── patients/           ← Portal del paciente: login, reserva de turnos y "Mis turnos"
    ├── dashboard/          ← Panel del administrador: layout, tablero y estadísticas
    ├── doctors/            ← Médicos: listado, alta, baja y disponibilidad horaria
    ├── specialties/        ← Especialidades: listado, alta y baja
    ├── appointments/       ← Búsqueda combinada de turnos (administrador)
    └── shared/             ← Componentes, hooks y helpers reutilizables (Atomic Design)
```

Cada módulo de dominio contiene sus propias carpetas `components/`, `hooks/`, `services/`, `pages/` y `helpers/`.

### Componentes reutilizables (`shared/components`)

| Nivel      | Componentes                                                                 |
| ---------- | --------------------------------------------------------------------------- |
| Átomos     | `Button`, `Input`, `Select`, `Switch`, `Badge`, `Loading`, `ErrorMessage`   |
| Moléculas  | `Searchbar`, `CardHeader`, `Header`, `BrandHeader`, `TablePagination`       |
| Organismos | `Table` (columnas con `render`), `Card`                                     |

Los componentes base son extensibles sin modificar su código: aceptan `children` y propiedades nativas (`...restProps`), y las tablas reciben las acciones de cada fila mediante `renderActions` (render prop).

### Tecnologías principales

- **Frontend**: React 19 + Vite 7
- **Estilos**: Tailwind CSS 4
- **Ruteo**: React Router DOM 7
- **Formularios y validación**: React Hook Form
- **Cliente HTTP**: Axios (instancia única con interceptores)
- **Íconos**: Lucide React
- **Calidad de código**: ESLint + Prettier

---

## Autenticación y Autorización

El front consume la autenticación **JWT** del backend y maneja dos roles:

| Rol             | Descripción                                                        | Pantalla de ingreso |
| --------------- | ------------------------------------------------------------------ | ------------------- |
| `ADMINISTRADOR` | Gestiona médicos, especialidades, disponibilidades y consulta turnos | `/admin/login`      |
| `PACIENTE`      | Consulta disponibilidad, reserva y cancela sus turnos              | `/login`            |

### Cómo funciona

- **`AuthProvider` / `useAuth`**: contexto de React que centraliza `isAuthenticated`, `username` y `role`, y expone `singinAdmin`, `singinPatient` y `singout`. La sesión (token, usuario y rol) se guarda en `localStorage` y se recupera al recargar la página.
- **`ProtectedRoute`**: componente guardián de rutas. Recibe `allowedRoles`:
  - Si no hay sesión, redirige al login correspondiente.
  - Si hay sesión pero el rol no está permitido, redirige al inicio del rol del usuario (`ADMINISTRADOR` → `/admin/home`, `PACIENTE` → `/`).
- **Interceptores de axios** (`shared/api/axiosInstance.js`):
  - Agregan el header `Authorization: Bearer <token>` a todas las peticiones.
  - Ante una respuesta `401` (token vencido o inválido), limpian la sesión y redirigen al login según el rol.

> La protección de rutas en el front mejora la experiencia de uso, pero la seguridad real la garantiza el backend, que valida el JWT y el rol en cada endpoint.

### Rutas de la aplicación

| Ruta                          | Pantalla                                      | Acceso        |
| ----------------------------- | --------------------------------------------- | ------------- |
| `/login`                      | Login de paciente                             | Público       |
| `/admin/login`                | Login de administrador                        | Público       |
| `/`                           | Reserva de turnos (selección de médico y semana) | Paciente   |
| `/appointments`               | Mis turnos (listado y cancelación)            | Paciente      |
| `/admin/home`                 | Tablero con estadísticas y directorio de médicos | Administrador |
| `/admin/doctors`              | Listado y baja de médicos                     | Administrador |
| `/admin/doctors/add`          | Alta de médico                                | Administrador |
| `/admin/doctors/availabilities` | Carga de disponibilidad horaria             | Administrador |
| `/admin/specialties`          | Listado y baja de especialidades              | Administrador |
| `/admin/specialties/add`      | Alta de especialidad                          | Administrador |
| `/admin/patients`             | Búsqueda combinada de turnos                  | Administrador |
| `*`                           | Redirige a `/`                                | -             |

---

## Funcionalidades Implementadas

### Portal del Paciente

- **Login** con correo electrónico y DNI. Si es la primera vez, el backend lo registra automáticamente (RN06).
- **Reserva de turnos**: selección de especialidad y médico, grilla semanal de horarios disponibles, confirmación del motivo de consulta y modal de turno confirmado.
- **Mis turnos**: listado de turnos activos del paciente y cancelación con confirmación.

### Panel del Administrador

- **Login** con correo electrónico y contraseña.
- **Tablero**: tarjetas con doctores activos, especialidades activas y turnos confirmados del día, más un directorio de médicos con búsqueda por nombre.
- **Médicos**: listado paginado con búsqueda por nombre, alta con validaciones y baja lógica con confirmación.
- **Disponibilidad horaria**: selección de médico y carga de días y rangos de atención.
- **Especialidades**: listado paginado con búsqueda por nombre, alta y baja lógica.
- **Búsqueda de turnos**: filtros combinados por nombre o DNI del paciente, especialidad, médico y fecha.

---

## Endpoints Consumidos

Todos los llamados se realizan desde los `services/` de cada módulo, con la URL base definida en `VITE_BACKEND_URL`.

| Módulo          | Método   | Endpoint                                | Uso en el front                           |
| --------------- | -------- | --------------------------------------- | ----------------------------------------- |
| Autenticación   | `POST`   | `/api/auth/admin/login`                 | Login de administrador                    |
| Autenticación   | `POST`   | `/api/auth/patient/login`               | Login de paciente                         |
| Estadísticas    | `GET`    | `/api/stats`                            | Tarjetas del tablero                      |
| Especialidades  | `GET`    | `/api/specialties`                      | Listado paginado y búsqueda por nombre    |
| Especialidades  | `POST`   | `/api/specialties`                      | Alta de especialidad                      |
| Especialidades  | `DELETE` | `/api/specialties/{id}`                 | Baja lógica                               |
| Médicos         | `GET`    | `/api/doctors`                          | Listado paginado y búsqueda por nombre    |
| Médicos         | `POST`   | `/api/doctors`                          | Alta de médico                            |
| Médicos         | `DELETE` | `/api/doctors/{id}`                     | Baja lógica                               |
| Médicos         | `GET`    | `/api/doctors/{id}/availabilities`      | Disponibilidad del médico                 |
| Médicos         | `GET`    | `/api/doctors/{id}/slots`               | Horarios disponibles para reservar        |
| Disponibilidades| `POST`   | `/api/availabilities`                   | Carga de disponibilidad horaria           |
| Turnos          | `POST`   | `/api/appointments`                     | Reserva de turno                          |
| Turnos          | `GET`    | `/api/appointments/patient?dni=number`  | Mis turnos                                |
| Turnos          | `DELETE` | `/api/appointments/{id}`                | Cancelación de turno                      |
| Turnos          | `GET`    | `/api/appointments/search`              | Búsqueda combinada (administrador)        |

> Los listados envían `pageSize` y `pageIndex`; la búsqueda por nombre se envía como `name` (mínimo 3 letras).

---

## Manejo de Errores

- El backend responde los errores con el formato `{ ErrorCode, Message, Details: [{ Issue }] }`.
- El helper `shared/helpers/parseBackendError` lo traduce a un mensaje legible: usa el primer `Issue` si existe, si no el mensaje asociado al `ErrorCode` y, en último caso, un mensaje por defecto.
- El componente `ErrorMessage` muestra el mensaje en rojo con ícono, tanto debajo de un campo (`variant="field"`) como en un bloque.
- Los formularios validan en el cliente con React Hook Form (campos obligatorios, largos mínimos y máximos y formatos) antes de enviar la petición.

---

## Configuraciones Importantes

### Variables de entorno (`.env.development`)

```env
VITE_BACKEND_URL=http://localhost:5278/
```

| Variable           | Descripción                          |
| ------------------ | ------------------------------------ |
| `VITE_BACKEND_URL` | URL base de la API del backend       |

> Para un build de producción, definir la misma variable en el entorno de despliegue (por ejemplo, en un archivo `.env.production`).

---

## Pruebas Rápidas

Con el backend en ejecución y un administrador ya registrado:

### 1. Cargar los datos base (como administrador)
1. Ingresar a `http://localhost:5173/admin/login` con las credenciales del administrador.
2. En **Especialidades** → **Agregar**, crear una especialidad (por ejemplo, `Cardiologia`).
3. En **Doctores** → **Agregar**, registrar un médico asignándole esa especialidad.
4. En **Disponibilidad horaria**, elegir el médico y cargar días y horarios de atención (por ejemplo, Lunes de 10:00 a 14:00).
5. Volver al **Tablero** y verificar que las tarjetas muestren los totales actualizados.

### 2. Reservar un turno (como paciente)
1. Cerrar la sesión del administrador e ingresar a `http://localhost:5173/login`.
2. Iniciar sesión con un correo electrónico y un DNI de 7 u 8 dígitos (el registro es automático).
3. Elegir la especialidad y el médico, seleccionar un horario libre de la grilla semanal, escribir el motivo (mínimo 5 caracteres) y confirmar.
4. Ir a **Mis turnos** para ver el turno reservado y probar la cancelación.

### 3. Verificar como administrador
1. Volver a `http://localhost:5173/admin/login`.
2. En **Búsqueda de Pacientes**, filtrar por el DNI usado (o por el médico y la fecha) y comprobar que aparece el turno.

---

## Consideraciones Finales

- **Soft Delete:** las bajas de médicos y especialidades son lógicas; el backend marca el registro como eliminado y deja de listarlo.
- **Sesión:** el token JWT se guarda en `localStorage`. Al vencer o ser inválido, el interceptor de axios cierra la sesión y redirige al login.
- **Datos únicos:** el backend aplica índices únicos que no distinguen registros dados de baja. Evitar reutilizar el nombre de un médico o de una especialidad eliminados, y reservar nuevamente un turno que fue cancelado, durante las pruebas.
- **Pendientes:** la edición de médicos (`/admin/doctors/update`) y las acciones "ver detalle" y "editar" de las tablas quedaron como trabajo futuro.
- **Búsquedas:** el filtro por nombre se envía al backend a partir de 3 caracteres; no se aplica debounce.

---
