# Ternium Flow

Aplicación web para administrar información y operaciones relacionadas con clientes, consignatarios, productos, tarimas y sus seguimientos. Incluye una visualización 3D de plataformas y un servicio experimental que recomienda configuraciones de embalaje a partir de datos históricos.

## Funcionalidades

- Inicio de sesión y acceso según el rol del usuario.
- Gestión de clientes, consignatarios, productos, contactos y usuarios.
- Administración y solicitud de configuraciones de tarimas, con flujos de aprobación.
- Registro de despachos y seguimientos.
- Visualización 3D de plataformas y productos mediante Unity WebGL.
- Recomendaciones de embalaje y una estimación heurística del riesgo de desarme.

Las recomendaciones son sugerencias basadas en registros históricos y no sustituyen la revisión operativa. Consulta [`model/README.md`](model/README.md) para conocer el alcance del recomendador.

## Tecnologías

- **Frontend:** HTML, CSS y JavaScript; archivos estáticos, sin paso de compilación configurado.
- **Backend:** Node.js, Express y Sequelize.
- **Base de datos:** PostgreSQL.
- **Recomendador:** Python 3.9 o posterior, usando la biblioteca estándar.
- **Visualización 3D:** Unity WebGL exportado en `frontend/unity/`.

## Estructura del repositorio

```text
backend/       API REST de Express, modelos y conexión a PostgreSQL
frontend/src/  Interfaz web y módulos JavaScript
frontend/unity/Build/  Archivos exportados de Unity WebGL
model/         API Python y lógica de recomendación/riesgo
shared/        Constantes compartidas de roles, navegación y seguimiento
```

## Requisitos

- Node.js 18 o posterior y npm.
- Una instancia de PostgreSQL y una base de datos creada para el proyecto.
- Python 3.9 o posterior, solo si vas a ejecutar el servicio de recomendaciones.

## Ejecución local

### 1. Configura PostgreSQL

Crea una base de datos vacía para la aplicación. El backend sincroniza sus modelos al iniciar, pero no crea la base de datos de PostgreSQL.

### 2. Configura e inicia el backend

Crea `backend/.env` con los datos de tu entorno local:

```dotenv
PORT=3000
DB_NAME=ternium_flow
DB_USER=postgres
DB_PASSWORD=cambia_este_valor
DB_HOST=localhost
DB_PORT=5432
JWT_SECRET=reemplaza_con_un_secreto_largo_y_aleatorio
```

Instala las dependencias e inicia el servidor:

```bash
cd backend
npm install
npm run dev
```

El backend queda disponible en `http://localhost:3000`. Las rutas de la API usan el prefijo `/api`. Configura un `JWT_SECRET` propio; no uses el valor de desarrollo predeterminado en un entorno compartido o de producción.

### 3. (Opcional) Inicia el servicio de recomendaciones

En otra terminal, desde la raíz del repositorio:

```bash
python3 model/api.py \
  --data model/data/historical_data.csv \
  --host 127.0.0.1 \
  --port 8010
```

El servicio escucha `POST http://127.0.0.1:8010/recommend-config`. El backend lo consulta por defecto en esa dirección cuando recibe una solicitud en `POST http://localhost:3000/api/prediction/recommendation`. Si necesitas cambiar el destino o el tiempo límite, configura `MODEL_API_URL` y `MODEL_API_TIMEOUT_MS` en `backend/.env`.

Para ver un ejemplo de solicitud y la respuesta, consulta [`model/README.md`](model/README.md). Este servicio es opcional para iniciar el backend, pero se requiere para utilizar las recomendaciones.

### 4. Sirve el frontend

Desde la raíz del repositorio, inicia un servidor estático:

```bash
python3 -m http.server 5500
```

Abre `http://localhost:5500/frontend/src/index.html`. El frontend usa por defecto la API en `http://localhost:3000/api`; asegúrate de que el backend esté corriendo. Sirve `frontend/unity/` también por HTTP para cargar la visualización WebGL, en lugar de abrir sus archivos directamente con `file://`.

## API

El backend expone rutas bajo `/api`, agrupadas por funcionalidad, por ejemplo:

- `/api/users`
- `/api/customers` y `/api/consignees`
- `/api/products`, `/api/platforms` y `/api/items`
- `/api/platform_request`, `/api/dispatch` y `/api/follow_ups`
- `/api/prediction/recommendation`

La ruta de inicio de sesión es `POST /api/users/login`. La mayoría de las operaciones requieren un token de autenticación; los permisos dependen del rol asignado.

## Notas de desarrollo

- Ejecuta `npm run start` desde `backend/` para iniciar el servidor sin Nodemon.
- El archivo `.gitignore` excluye `backend/.env` y los directorios `node_modules/`; no publiques credenciales ni secretos.
- Los detalles del formato de entrada, salida y ejecución del modelo están en [`model/README.md`](model/README.md).
