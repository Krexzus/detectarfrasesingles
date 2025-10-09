# 📰 API RESTful - Sistema de Noticias

API completa desarrollada con Node.js, Express y Sequelize para gestionar un sistema de noticias.

## 🚀 Características

- ✅ CRUD completo para Usuarios, Perfiles, Estados, Categorías y Noticias
- ✅ Autenticación JWT con bcrypt
- ✅ Validación de datos con express-validator
- ✅ Manejo global de errores
- ✅ Middlewares personalizados (auth, validators)
- ✅ Relaciones entre modelos (Sequelize ORM)
- ✅ Documentación interactiva con Swagger
- ✅ Colección de Postman incluida
- ✅ Ready para despliegue en Render
- ✅ Health check endpoint
- ✅ Estructura de proyecto profesional

## 🔗 Enlaces Rápidos

### 📚 Documentación
- **Swagger Local:** http://localhost:3000/api-docs
- **Guía de Despliegue Render:** [`docs/SUBIR_A_RENDER.md`](docs/SUBIR_A_RENDER.md) ⭐
- **Checklist Render:** [`docs/CHECKLIST_RENDER.md`](docs/CHECKLIST_RENDER.md)
- **Guía Postman:** [`docs/POSTMAN_GUIA.md`](docs/POSTMAN_GUIA.md)
- **Deployment Guide Completo:** [`docs/DEPLOYMENT_GUIDE.md`](docs/DEPLOYMENT_GUIDE.md)

### 📮 Testing
- **Colección Postman Local:** `docs/postman_collection.json`
- **Entorno Local:** `docs/postman_environment.json`
- **Entorno Producción:** `docs/postman_environment_production.json`

### � Deploy Rápido
```bash
# Ver guía completa en docs/SUBIR_A_RENDER.md
git init && git add . && git commit -m "Deploy"
git push origin main
# Luego sigue los pasos en Render.com
```

## 📋 Requisitos Previos

### 1. Instalar XAMPP

1. Descarga XAMPP desde: https://www.apachefriends.org/
2. Instala XAMPP (solo necesitas MySQL/MariaDB)
3. Abre el Panel de Control de XAMPP
4. Inicia el servicio **MySQL**

### 2. Crear la Base de Datos

1. Abre tu navegador y ve a: http://localhost/phpmyadmin
2. Haz clic en "Nueva" en el panel izquierdo
3. Nombre de la base de datos: `api_noticias`
4. Collation: `utf8mb4_general_ci`
5. Haz clic en "Crear"

**NOTA:** No necesitas crear las tablas manualmente. Sequelize las creará automáticamente.

## 🛠️ Instalación

### Paso 1: Instalar dependencias

```bash
npm install
```

### Paso 2: Configurar variables de entorno

Copia el archivo `.env.example` a `.env` y ajusta los valores:

```bash
copy .env.example .env
```

Edita el archivo `.env` con tus credenciales de MySQL.

### Paso 3: Iniciar el servidor

**Modo desarrollo (con auto-reload):**
```bash
npm run dev
```

**Modo producción:**
```bash
npm start
```

El servidor se iniciará en: http://localhost:3000

### Paso 4: Poblar la base de datos (opcional)

Para tener datos de prueba, ejecuta el seeder:

```bash
npm run seed
```

Esto creará:
- 4 estados (Activo, Inactivo, Pendiente, Eliminado)
- 3 perfiles (Administrador, Editor, Usuario)
- 3 usuarios de prueba
- 5 categorías
- 3 noticias de ejemplo

**Credenciales de prueba:**
- **Admin:** admin@noticias.com / admin123
- **Editor:** juan@noticias.com / editor123
- **Usuario:** maria@noticias.com / usuario123

## 📊 Estructura del Proyecto

```
api-noticias-express/
│
├── src/
│   ├── config/
│   │   └── database.js          # Configuración de Sequelize
│   │
│   ├── models/
│   │   ├── index.js             # Inicialización de modelos
│   │   ├── Usuario.js           # Modelo Usuario
│   │   ├── Perfil.js            # Modelo Perfil
│   │   ├── Estado.js            # Modelo Estado
│   │   ├── Categoria.js         # Modelo Categoría
│   │   └── Noticia.js           # Modelo Noticia
│   │
│   ├── controllers/
│   │   ├── usuarioController.js
│   │   ├── perfilController.js
│   │   ├── estadoController.js
│   │   ├── categoriaController.js
│   │   ├── noticiaController.js
│   │   └── authController.js
│   │
│   ├── routes/
│   │   ├── index.js             # Router principal
│   │   ├── usuarioRoutes.js
│   │   ├── perfilRoutes.js
│   │   ├── estadoRoutes.js
│   │   ├── categoriaRoutes.js
│   │   ├── noticiaRoutes.js
│   │   └── authRoutes.js
│   │
│   ├── middlewares/
│   │   ├── auth.js              # Middleware de autenticación
│   │   ├── validators.js        # Validaciones personalizadas
│   │   └── errorHandler.js      # Manejo global de errores
│   │
│   ├── utils/
│   │   └── helpers.js           # Funciones auxiliares
│   │
│   ├── app.js                   # Configuración de Express
│   └── server.js                # Punto de entrada
│
├── .env                         # Variables de entorno
├── .env.example                 # Ejemplo de variables
├── .gitignore
├── package.json
└── README.md
```

## 🔗 Endpoints de la API

### Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/auth/register` | Registrar nuevo usuario |
| POST | `/api/auth/login` | Iniciar sesión |

### Usuarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/usuarios` | Obtener todos los usuarios |
| GET | `/api/usuarios/:id` | Obtener un usuario |
| POST | `/api/usuarios` | Crear usuario |
| PUT | `/api/usuarios/:id` | Actualizar usuario |
| DELETE | `/api/usuarios/:id` | Eliminar usuario |

### Perfiles

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/perfiles` | Obtener todos los perfiles |
| GET | `/api/perfiles/:id` | Obtener un perfil |
| POST | `/api/perfiles` | Crear perfil |
| PUT | `/api/perfiles/:id` | Actualizar perfil |
| DELETE | `/api/perfiles/:id` | Eliminar perfil |

### Estados

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/estados` | Obtener todos los estados |
| GET | `/api/estados/:id` | Obtener un estado |
| POST | `/api/estados` | Crear estado |
| PUT | `/api/estados/:id` | Actualizar estado |
| DELETE | `/api/estados/:id` | Eliminar estado |

### Categorías

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/categorias` | Obtener todas las categorías |
| GET | `/api/categorias/:id` | Obtener una categoría |
| POST | `/api/categorias` | Crear categoría |
| PUT | `/api/categorias/:id` | Actualizar categoría |
| DELETE | `/api/categorias/:id` | Eliminar categoría |

### Noticias

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/noticias` | Obtener todas las noticias |
| GET | `/api/noticias/:id` | Obtener una noticia |
| POST | `/api/noticias` | Crear noticia (requiere autenticación) |
| PUT | `/api/noticias/:id` | Actualizar noticia (requiere autenticación) |
| DELETE | `/api/noticias/:id` | Eliminar noticia (requiere autenticación) |

## 🧪 Probar con Postman

### Importar Colección de Postman

1. **Descarga e instala Postman** desde: https://www.postman.com/downloads/

2. **Importa la colección y el entorno:**
   - Abre Postman
   - Haz clic en "Import" (arriba a la izquierda)
   - Selecciona "File"
   - Navega a la carpeta `docs/` de tu proyecto
   - Selecciona primero `postman_environment.json` (entorno)
   - Luego selecciona `postman_collection.json` (colección)
   - Haz clic en "Import"

3. **Configura el entorno:**
   - En Postman, selecciona el entorno "API Noticias - Local" del dropdown en la esquina superior derecha
   - Las variables `base_url` y `jwt_token` estarán disponibles automáticamente

4. **¡Listo para probar!** La colección incluye todos los endpoints con ejemplos de datos.

📖 **Guía detallada:** Consulta `docs/POSTMAN_GUIA.md` para instrucciones completas.

### Guía paso a paso para probar

#### 1. Inicia sesión con usuario de prueba

Usa las credenciales del seeder:
- **Email:** `admin@noticias.com`
- **Password:** `admin123`

Ejecuta la petición "Iniciar Sesión" en la colección de Postman. El token JWT se guardará automáticamente en las variables de la colección.

#### 2. Prueba los endpoints públicos

Puedes probar endpoints como:
- `GET /api/noticias` - Ver todas las noticias
- `GET /api/categorias` - Ver todas las categorías
- `GET /api/estados` - Ver todos los estados

#### 3. Prueba endpoints protegidos

Una vez autenticado, prueba:
- `POST /api/noticias` - Crear una nueva noticia
- `GET /api/noticias/usuario/mis-noticias` - Ver tus noticias
- `PUT /api/noticias/:id` - Actualizar una noticia

### Ejemplos manuales (sin Postman)

#### 1. Registrar un usuario

```
POST http://localhost:3000/api/auth/register
Content-Type: application/json

{
  "nombre": "Usuario de Prueba",
  "email": "prueba@test.com",
  "password": "password123",
  "telefono": "+1234567890",
  "id_perfil": 3,
  "id_estado": 1
}
```

#### 2. Iniciar sesión

```
POST http://localhost:3000/api/auth/login
Content-Type: application/json

{
  "email": "admin@noticias.com",
  "password": "admin123"
}
```

Copia el `token` que recibes en la respuesta.

#### 3. Crear una noticia (requiere autenticación)

```
POST http://localhost:3000/api/noticias
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI

{
  "titulo": "Nueva tecnología revoluciona el mundo",
  "contenido": "Contenido de la noticia...",
  "resumen": "Resumen breve de la noticia",
  "id_categoria": 1,
  "id_estado": 1
}
```

## 🔐 Autenticación

La API usa JWT (JSON Web Tokens) para autenticación. Los endpoints protegidos requieren el header:

```
Authorization: Bearer TU_TOKEN_AQUI
```

## ⚙️ Modelos y Relaciones

### Relaciones entre modelos:

- **Usuario** `belongsTo` **Perfil** (Un usuario tiene un perfil)
- **Usuario** `belongsTo` **Estado** (Un usuario tiene un estado)
- **Usuario** `hasMany` **Noticia** (Un usuario puede crear muchas noticias)
- **Noticia** `belongsTo` **Categoria** (Una noticia pertenece a una categoría)
- **Noticia** `belongsTo` **Estado** (Una noticia tiene un estado)
- **Noticia** `belongsTo` **Usuario** (Una noticia es creada por un usuario)

## 🐛 Depuración

El proyecto incluye:

- **Morgan**: Logger de peticiones HTTP
- **Manejo global de errores**: Todos los errores son capturados y formateados
- **Validaciones**: express-validator para validar datos de entrada

## 📝 Notas Importantes

1. Asegúrate de que MySQL esté corriendo en XAMPP antes de iniciar el servidor
2. El primer inicio creará todas las tablas automáticamente
3. Cambia el `JWT_SECRET` en producción
4. Los passwords se encriptan automáticamente con bcrypt

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Por favor, abre un issue o pull request.

## 📄 Licencia

ISC
