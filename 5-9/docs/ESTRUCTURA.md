# 📁 Estructura Completa del Proyecto

```
api-noticias-express/
│
├── 📂 src/                          # Código fuente
│   │
│   ├── 📂 config/                   # Configuraciones
│   │   └── database.js              # Conexión a MySQL con Sequelize
│   │
│   ├── 📂 models/                   # Modelos de datos (ORM)
│   │   ├── index.js                 # Índice que establece relaciones
│   │   ├── Usuario.js               # Modelo de usuarios
│   │   ├── Perfil.js                # Modelo de perfiles (roles)
│   │   ├── Estado.js                # Modelo de estados
│   │   ├── Categoria.js             # Modelo de categorías
│   │   └── Noticia.js               # Modelo de noticias
│   │
│   ├── 📂 controllers/              # Lógica de negocio
│   │   ├── authController.js        # Login, registro, perfil
│   │   ├── usuarioController.js     # CRUD de usuarios
│   │   ├── perfilController.js      # CRUD de perfiles
│   │   ├── estadoController.js      # CRUD de estados
│   │   ├── categoriaController.js   # CRUD de categorías
│   │   └── noticiaController.js     # CRUD de noticias
│   │
│   ├── 📂 routes/                   # Definición de rutas
│   │   ├── index.js                 # Router principal
│   │   ├── authRoutes.js            # Rutas de autenticación
│   │   ├── usuarioRoutes.js         # Rutas de usuarios
│   │   ├── perfilRoutes.js          # Rutas de perfiles
│   │   ├── estadoRoutes.js          # Rutas de estados
│   │   ├── categoriaRoutes.js       # Rutas de categorías
│   │   └── noticiaRoutes.js         # Rutas de noticias
│   │
│   ├── 📂 middlewares/              # Middlewares personalizados
│   │   ├── auth.js                  # Autenticación JWT
│   │   ├── validators.js            # Validaciones con express-validator
│   │   └── errorHandler.js          # Manejo global de errores
│   │
│   ├── 📂 utils/                    # Utilidades
│   │   └── helpers.js               # Funciones auxiliares
│   │
│   ├── app.js                       # Configuración de Express
│   └── server.js                    # Punto de entrada (inicia servidor)
│
├── 📂 database/                     # Scripts SQL
│   └── seed.sql                     # Datos iniciales
│
├── 📂 docs/                         # Documentación
│   ├── INSTALACION.md               # Guía de instalación completa
│   ├── POSTMAN.md                   # Cómo usar con Postman
│   ├── BUENAS_PRACTICAS.md          # Conceptos avanzados
│   └── EJEMPLOS.md                  # Casos de uso prácticos
│
├── .env                             # Variables de entorno (PRIVADO)
├── .env.example                     # Ejemplo de variables
├── .gitignore                       # Archivos a ignorar en Git
├── package.json                     # Dependencias y scripts
└── README.md                        # Documentación principal
```

---

## 📊 Diagrama de la Base de Datos

```
┌─────────────────┐         ┌─────────────────┐
│    perfiles     │         │    estados      │
├─────────────────┤         ├─────────────────┤
│ id (PK)         │         │ id (PK)         │
│ nombre          │         │ nombre          │
│ descripcion     │         │ descripcion     │
│ nivel_permiso   │         │ color           │
└────────┬────────┘         └────────┬────────┘
         │                           │
         │ 1                         │ 1
         │                           │
         │ N                         │ N
         │          ┌────────────────┴──────┐
         │          │                       │
         └──────────┴───────────┐           │
                    │ usuarios  │           │
                    ├───────────┤           │
                    │ id (PK)   │           │
                    │ nombre    │           │
                    │ email     │           │
                    │ password  │           │
                    │ telefono  │           │
                    │ avatar    │           │
                    │ id_perfil │◄──────────┘
                    │ id_estado │◄──────────┐
                    └─────┬─────┘           │
                          │                 │
                          │ 1               │
                          │                 │
                          │ N               │
                          │                 │
                    ┌─────┴─────┐           │
                    │ noticias  │           │
                    ├───────────┤           │
                    │ id (PK)   │           │
                    │ titulo    │           │
                    │ slug      │           │
                    │ resumen   │           │
                    │ contenido │           │
                    │ imagen    │           │
                    │ vistas    │           │
                    │ fecha_pub │           │
                    │ id_usuario│           │
                    │ id_categ  │───┐       │
                    │ id_estado │───┼───────┘
                    └───────────┘   │
                                    │
                    ┌───────────────┘
                    │
           ┌────────┴────────┐
           │   categorias    │
           ├─────────────────┤
           │ id (PK)         │
           │ nombre          │
           │ descripcion     │
           │ slug            │
           │ icono           │
           │ color           │
           └─────────────────┘
```

---

## 🔄 Flujo de una Petición

```
1. Cliente envía petición HTTP
   │
   ▼
2. Express recibe la petición
   │
   ▼
3. Middlewares globales (CORS, JSON parser, Morgan)
   │
   ▼
4. Router principal (/api)
   │
   ▼
5. Router específico (/api/noticias)
   │
   ▼
6. Middlewares de ruta (autenticación, validación)
   │
   ├─ Si falla autenticación → 401 Unauthorized
   ├─ Si falla validación → 400 Bad Request
   │
   ▼
7. Controlador (lógica de negocio)
   │
   ├─ Consulta base de datos (Sequelize)
   │
   ▼
8. Respuesta JSON
   │
   ├─ Si todo OK → 200/201 con datos
   ├─ Si error → Middleware de errores
   │
   ▼
9. Cliente recibe respuesta
```

---

## 🧩 Componentes Clave

### 1. Express
- Framework web para Node.js
- Maneja rutas y middlewares
- Procesa peticiones HTTP

### 2. Sequelize
- ORM para MySQL
- Mapea objetos JavaScript a tablas SQL
- Maneja relaciones entre modelos

### 3. bcryptjs
- Encripta contraseñas
- Usa hashing unidireccional
- Protege datos sensibles

### 4. jsonwebtoken (JWT)
- Genera tokens de autenticación
- Autenticación sin estado
- Contiene información del usuario

### 5. express-validator
- Valida datos de entrada
- Previene inyecciones
- Sanitiza datos

### 6. CORS
- Permite peticiones cross-origin
- Necesario para frontends separados
- Configurable por dominio

### 7. Morgan
- Logger de peticiones HTTP
- Útil para debugging
- Muestra método, URL, status, tiempo

---

## 📈 Métricas del Proyecto

```
📁 Archivos de código:        28 archivos
📝 Líneas de código:          ~3,500 líneas
🗄️  Tablas en la BD:          5 tablas
🔗 Endpoints API:             30+ endpoints
🔒 Middlewares:               3 personalizados
📦 Dependencias:              11 paquetes
📚 Documentación:             5 archivos MD
⏱️  Tiempo estimado estudio:  8-12 horas
```

---

## 🎯 Endpoints Resumidos

### Autenticación (3)
- `POST /api/auth/register` - Registrarse
- `POST /api/auth/login` - Iniciar sesión
- `GET /api/auth/me` - Obtener perfil

### Usuarios (5)
- `GET /api/usuarios` - Listar
- `GET /api/usuarios/:id` - Ver uno
- `POST /api/usuarios` - Crear
- `PUT /api/usuarios/:id` - Actualizar
- `DELETE /api/usuarios/:id` - Eliminar

### Perfiles (5)
- `GET /api/perfiles`
- `GET /api/perfiles/:id`
- `POST /api/perfiles`
- `PUT /api/perfiles/:id`
- `DELETE /api/perfiles/:id`

### Estados (5)
- `GET /api/estados`
- `GET /api/estados/:id`
- `POST /api/estados`
- `PUT /api/estados/:id`
- `DELETE /api/estados/:id`

### Categorías (5)
- `GET /api/categorias`
- `GET /api/categorias/:id`
- `POST /api/categorias`
- `PUT /api/categorias/:id`
- `DELETE /api/categorias/:id`

### Noticias (6)
- `GET /api/noticias` - Listar (con filtros)
- `GET /api/noticias/:id` - Ver una
- `GET /api/noticias/usuario/mis-noticias` - Mis noticias
- `POST /api/noticias` - Crear
- `PUT /api/noticias/:id` - Actualizar
- `DELETE /api/noticias/:id` - Eliminar

**Total: 29 endpoints**

---

## 🔐 Niveles de Acceso

### Público (sin autenticación)
- Ver noticias publicadas
- Ver categorías
- Ver estados
- Ver perfiles

### Usuario Autenticado (nivel 1+)
- Crear noticias propias
- Editar noticias propias
- Ver mis noticias

### Editor (nivel 3+)
- Crear categorías
- Editar todas las noticias

### Administrador (nivel 4+)
- Gestionar usuarios
- Gestionar estados
- Eliminar cualquier recurso

### Super Admin (nivel 5)
- Gestionar perfiles
- Control total del sistema

---

## 📚 Archivos de Configuración

### package.json
- Define dependencias
- Scripts de npm
- Metadatos del proyecto

### .env
- Variables de entorno
- Credenciales de BD
- Claves secretas
- **¡NUNCA subir a Git!**

### .gitignore
- Archivos a ignorar en Git
- node_modules/
- .env
- logs/

---

## 🚀 Scripts NPM

```json
{
  "start": "node src/server.js",      // Producción
  "dev": "nodemon src/server.js"      // Desarrollo con auto-reload
}
```

**Uso:**
```bash
npm run dev    # Desarrollo
npm start      # Producción
```

---

## 💾 Dependencias del Proyecto

### Producción
```json
{
  "express": "^4.18.2",           // Framework web
  "sequelize": "^6.35.2",         // ORM para MySQL
  "mysql2": "^3.6.5",             // Driver MySQL
  "dotenv": "^16.3.1",            // Variables de entorno
  "bcryptjs": "^2.4.3",           // Encriptación de passwords
  "jsonwebtoken": "^9.0.2",       // JWT para autenticación
  "express-validator": "^7.0.1",  // Validaciones
  "cors": "^2.8.5",               // CORS
  "morgan": "^1.10.0"             // Logger HTTP
}
```

### Desarrollo
```json
{
  "nodemon": "^3.0.2"             // Auto-reload en desarrollo
}
```

---

## 🎓 Conceptos Aprendidos

### Backend
- ✅ Crear API RESTful
- ✅ Arquitectura MVC
- ✅ ORM con Sequelize
- ✅ Autenticación JWT
- ✅ Middlewares personalizados
- ✅ Validación de datos
- ✅ Manejo de errores
- ✅ Relaciones entre modelos
- ✅ CRUD completo

### Base de Datos
- ✅ MySQL con XAMPP
- ✅ phpMyAdmin
- ✅ Diseño de esquemas
- ✅ Relaciones (1:N, N:M)
- ✅ Foreign Keys
- ✅ Migrations automáticas

### Seguridad
- ✅ Encriptación de passwords
- ✅ JWT
- ✅ Validación de entrada
- ✅ CORS
- ✅ Headers de seguridad
- ✅ Niveles de autorización

### Buenas Prácticas
- ✅ Separación de responsabilidades
- ✅ Código modular
- ✅ Manejo centralizado de errores
- ✅ Documentación completa
- ✅ Variables de entorno
- ✅ Logging

---

## 🎯 Checklist de Funcionalidades

### Implementado ✅
- [x] Autenticación con JWT
- [x] CRUD de todos los modelos
- [x] Validaciones
- [x] Manejo de errores
- [x] Relaciones entre modelos
- [x] Filtros y búsqueda
- [x] Paginación
- [x] Contador de vistas
- [x] Control de permisos
- [x] Documentación completa

### Ideas para Extender 💡
- [ ] Subida de imágenes
- [ ] Sistema de comentarios
- [ ] Likes/reacciones
- [ ] Notificaciones
- [ ] Sistema de etiquetas
- [ ] Búsqueda full-text
- [ ] Caché con Redis
- [ ] Rate limiting
- [ ] Tests unitarios
- [ ] Documentación Swagger
- [ ] Panel de admin
- [ ] Analytics avanzado

---

## 📖 Orden de Lectura Sugerido

Para aprender el proyecto de forma ordenada:

1. **README.md** - Visión general
2. **docs/INSTALACION.md** - Configurar todo
3. **Explorar código:**
   - `src/models/` - Entender los modelos
   - `src/controllers/` - Ver la lógica
   - `src/routes/` - Entender las rutas
   - `src/middlewares/` - Ver validaciones
4. **docs/POSTMAN.md** - Probar endpoints
5. **docs/EJEMPLOS.md** - Casos de uso
6. **docs/BUENAS_PRACTICAS.md** - Conceptos avanzados

---

## 🎉 ¡Felicidades!

Has completado un proyecto completo de API RESTful con:
- ✅ Node.js y Express
- ✅ MySQL y Sequelize
- ✅ Autenticación JWT
- ✅ Arquitectura escalable
- ✅ Buenas prácticas
- ✅ Documentación completa

**Ahora tienes una base sólida para construir cualquier API REST.**

---

## 📞 Soporte

Si tienes preguntas:
1. Revisa la documentación en `/docs`
2. Consulta los comentarios en el código
3. Experimenta y prueba diferentes cosas
4. Busca en la documentación oficial de cada tecnología

---

## 🌟 Próximos Pasos

1. Practica creando noticias y usuarios
2. Modifica el código para agregar funcionalidades
3. Crea tu propio frontend (React, Vue, Angular)
4. Despliega tu API (Heroku, Vercel, Railway)
5. Comparte tu proyecto en GitHub

**¡Sigue aprendiendo y construyendo cosas increíbles! 🚀**
