# 🎯 Buenas Prácticas y Explicaciones Avanzadas

Este documento explica conceptos avanzados y mejores prácticas utilizadas en el proyecto.

---

## 📚 Tabla de Contenidos

1. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
2. [Patrón MVC](#patrón-mvc)
3. [Middlewares](#middlewares)
4. [Seguridad](#seguridad)
5. [Validaciones](#validaciones)
6. [Manejo de Errores](#manejo-de-errores)
7. [Relaciones en Sequelize](#relaciones-en-sequelize)
8. [Autenticación JWT](#autenticación-jwt)
9. [Optimizaciones](#optimizaciones)
10. [Debugging](#debugging)

---

## 🏗️ Arquitectura del Proyecto

### Separación de Responsabilidades

El proyecto sigue el principio **"Separation of Concerns"**:

```
┌─────────────┐
│   Cliente   │ (Postman, Frontend)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Rutas     │ (Define endpoints)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Middlewares │ (Validación, Autenticación)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│Controladores│ (Lógica de negocio)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Modelos   │ (Interacción con BD)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   MySQL     │
└─────────────┘
```

**Ventajas:**
- ✅ Código más limpio y mantenible
- ✅ Fácil de testear cada capa
- ✅ Escalable para proyectos grandes
- ✅ Reutilización de código

---

## 🎨 Patrón MVC

### Model-View-Controller

Aunque no tenemos "Views" (es una API), seguimos MVC adaptado:

**Models (Modelos):**
```javascript
// src/models/Usuario.js
// Define la estructura de datos y reglas de validación
const Usuario = sequelize.define('Usuario', {
  nombre: { type: DataTypes.STRING, allowNull: false },
  email: { type: DataTypes.STRING, unique: true }
});
```

**Controllers (Controladores):**
```javascript
// src/controllers/usuarioController.js
// Lógica de negocio
const obtenerUsuarios = async (req, res, next) => {
  const usuarios = await Usuario.findAll();
  res.json({ success: true, data: usuarios });
};
```

**Routes (Rutas = Vista en API):**
```javascript
// src/routes/usuarioRoutes.js
// Mapea URLs a controladores
router.get('/', obtenerUsuarios);
```

---

## 🔧 Middlewares

### ¿Qué son los Middlewares?

Son funciones que se ejecutan **antes** de que la petición llegue al controlador.

**Flujo de una petición:**

```
Request → Middleware 1 → Middleware 2 → Controller → Response
```

### Tipos de Middlewares en el Proyecto

#### 1. Middlewares Globales (app.js)

```javascript
app.use(express.json());        // Parsear JSON
app.use(cors());                // Permitir CORS
app.use(morgan('dev'));         // Logger
```

#### 2. Middleware de Autenticación (auth.js)

```javascript
// Protege rutas que requieren login
router.post('/noticias', proteger, crearNoticia);

// Protege rutas que requieren nivel de permiso
router.delete('/usuarios/:id', proteger, autorizarPorNivel(4), eliminar);
```

**¿Cómo funciona?**
1. Extrae el token del header `Authorization`
2. Verifica que el token sea válido
3. Busca el usuario en la BD
4. Agrega el usuario a `req.usuario`
5. Llama a `next()` para continuar

#### 3. Middleware de Validación (validators.js)

```javascript
router.post('/', validarUsuarioCrear, crearUsuario);
```

**¿Qué hace?**
- Valida que los datos cumplan con las reglas
- Si hay errores, retorna 400 con los errores
- Si todo está bien, llama a `next()`

#### 4. Middleware de Manejo de Errores (errorHandler.js)

```javascript
app.use(manejarErrores); // Siempre al final
```

**¿Qué hace?**
- Captura **todos** los errores de la app
- Los formatea en JSON
- Detecta tipos específicos de error (Sequelize, JWT, etc.)

---

## 🔒 Seguridad

### 1. Encriptación de Contraseñas

**¿Por qué?**
- Nunca guardes contraseñas en texto plano
- Si hackean tu BD, no pueden ver las contraseñas

**¿Cómo?**
```javascript
// Hook en Usuario.js
beforeCreate: async (usuario) => {
  const salt = await bcrypt.genSalt(10);
  usuario.password = await bcrypt.hash(usuario.password, salt);
}
```

**Verificar contraseña:**
```javascript
const esValida = await usuario.compararPassword(passwordIngresado);
```

### 2. JSON Web Tokens (JWT)

**¿Por qué JWT?**
- No requiere guardar sesiones en el servidor
- Stateless (sin estado)
- El token contiene toda la información necesaria

**Estructura de un JWT:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiaWF0IjoxNjk...
│                                      │                              │
└─────────────── HEADER ───────────────┴────── PAYLOAD ──────────────┴─ SIGNATURE
```

**Generar token:**
```javascript
const token = jwt.sign(
  { id: usuario.id },           // Payload (datos)
  process.env.JWT_SECRET,       // Clave secreta
  { expiresIn: '24h' }          // Expiración
);
```

**Verificar token:**
```javascript
const decoded = jwt.verify(token, process.env.JWT_SECRET);
// decoded = { id: 1, iat: 1234567890, exp: 1234654290 }
```

### 3. Validación de Entrada

**¿Por qué?**
- Prevenir inyecciones SQL
- Prevenir XSS (Cross-Site Scripting)
- Asegurar integridad de datos

**Ejemplo:**
```javascript
body('email')
  .notEmpty()                // No vacío
  .isEmail()                 // Formato email válido
  .normalizeEmail()          // Normalizar (trim, lowercase)
```

### 4. Headers de Seguridad

```javascript
// En app.js
res.setHeader('X-Content-Type-Options', 'nosniff');
res.setHeader('X-Frame-Options', 'DENY');
res.setHeader('X-XSS-Protection', '1; mode=block');
```

### 5. CORS (Cross-Origin Resource Sharing)

```javascript
app.use(cors({
  origin: 'https://mi-frontend.com',  // Solo este dominio
  credentials: true
}));
```

---

## ✅ Validaciones

### Express-Validator

**Ventajas:**
- Integrado con Express
- Validaciones en cadena (chainable)
- Mensajes de error personalizados
- Sanitización de datos

**Ejemplo completo:**
```javascript
const validarUsuario = [
  // 1. Validar nombre
  body('nombre')
    .notEmpty().withMessage('El nombre es obligatorio')
    .isLength({ min: 3, max: 100 })
    .withMessage('Debe tener entre 3 y 100 caracteres')
    .trim(),  // Eliminar espacios en blanco
  
  // 2. Validar email
  body('email')
    .notEmpty().withMessage('El email es obligatorio')
    .isEmail().withMessage('Formato inválido')
    .normalizeEmail(),  // user@EXAMPLE.com → user@example.com
  
  // 3. Validar contraseña
  body('password')
    .notEmpty()
    .isLength({ min: 6 })
    .withMessage('Mínimo 6 caracteres'),
  
  // 4. Manejar errores
  manejarErroresValidacion
];
```

**Respuesta de error:**
```json
{
  "success": false,
  "message": "Errores de validación",
  "errores": [
    {
      "campo": "nombre",
      "mensaje": "El nombre es obligatorio"
    },
    {
      "campo": "email",
      "mensaje": "Formato inválido"
    }
  ]
}
```

---

## 🚨 Manejo de Errores

### Centralizado vs Distribuido

**❌ Malo (Distribuido):**
```javascript
// En cada controlador
try {
  // código
} catch (error) {
  res.status(500).json({ error: error.message });
}
```

**✅ Bueno (Centralizado):**
```javascript
// En controlador
const obtenerUsuario = async (req, res, next) => {
  try {
    // código
  } catch (error) {
    next(error);  // Pasar al middleware de errores
  }
};

// En errorHandler.js (UN SOLO LUGAR)
const manejarErrores = (err, req, res, next) => {
  // Manejar TODOS los errores aquí
};
```

### Tipos de Errores Manejados

1. **Errores de Sequelize**
   - `SequelizeValidationError`: Validación del modelo
   - `SequelizeUniqueConstraintError`: Valor duplicado
   - `SequelizeForeignKeyConstraintError`: Relación inválida

2. **Errores de JWT**
   - `JsonWebTokenError`: Token inválido
   - `TokenExpiredError`: Token expirado

3. **Errores HTTP**
   - 400: Bad Request
   - 401: Unauthorized
   - 403: Forbidden
   - 404: Not Found
   - 500: Internal Server Error

---

## 🔗 Relaciones en Sequelize

### Tipos de Relaciones

#### 1. One-to-Many (Uno a Muchos)

```javascript
// Un usuario puede tener muchas noticias
Usuario.hasMany(Noticia, { foreignKey: 'id_usuario' });
Noticia.belongsTo(Usuario, { foreignKey: 'id_usuario' });
```

**Consultar con relación:**
```javascript
const noticia = await Noticia.findByPk(1, {
  include: [
    { model: Usuario, as: 'autor' }
  ]
});

// noticia.autor.nombre
```

#### 2. Many-to-Many (Muchos a Muchos)

```javascript
// Un artículo puede tener muchas etiquetas
// Una etiqueta puede estar en muchos artículos
Articulo.belongsToMany(Etiqueta, { through: 'articulo_etiquetas' });
Etiqueta.belongsToMany(Articulo, { through: 'articulo_etiquetas' });
```

### Opciones en Relaciones

**onDelete: 'CASCADE'**
- Eliminar en cascada
- Si eliminas un usuario, se eliminan sus noticias

**onDelete: 'RESTRICT'**
- No permitir eliminar si hay relaciones
- Si un usuario tiene noticias, no se puede eliminar

**onUpdate: 'CASCADE'**
- Actualizar en cascada
- Si cambias el ID de un usuario, se actualizan las FK

---

## 🔐 Autenticación JWT

### Flujo Completo

```
1. REGISTRO/LOGIN
┌─────────┐       ┌──────────┐       ┌──────────┐
│ Cliente │──────>│   API    │──────>│   MySQL  │
└─────────┘       └──────────┘       └──────────┘
    │                   │
    │<──────Token───────│
    │
2. PETICIÓN AUTENTICADA
    │  ┌──────────────────────┐
    │──│ Authorization: Bearer│──>
    │  │    eyJhbGciOi...     │
    │  └──────────────────────┘
    │                   │
    │<──────Datos───────│
```

### Implementación

**1. Login:**
```javascript
const token = jwt.sign({ id: usuario.id }, JWT_SECRET, {
  expiresIn: '24h'
});
res.json({ token });
```

**2. Proteger ruta:**
```javascript
router.post('/noticias', proteger, crearNoticia);
```

**3. Middleware proteger:**
```javascript
const proteger = async (req, res, next) => {
  // 1. Extraer token del header
  const token = req.headers.authorization?.split(' ')[1];
  
  // 2. Verificar token
  const decoded = jwt.verify(token, JWT_SECRET);
  
  // 3. Buscar usuario
  const usuario = await Usuario.findByPk(decoded.id);
  
  // 4. Agregar a request
  req.usuario = usuario;
  
  next();
};
```

**4. Usar en controlador:**
```javascript
const crearNoticia = async (req, res) => {
  const id_usuario = req.usuario.id;  // ¡Disponible gracias al middleware!
  // ...
};
```

---

## ⚡ Optimizaciones

### 1. Eager Loading (Carga Anticipada)

**❌ N+1 Query Problem:**
```javascript
// Mala práctica: 1 + N queries
const noticias = await Noticia.findAll();  // 1 query

for (const noticia of noticias) {
  const autor = await Usuario.findByPk(noticia.id_usuario);  // N queries
}
```

**✅ Solución: Include**
```javascript
// Buena práctica: 1 query con JOIN
const noticias = await Noticia.findAll({
  include: [{ model: Usuario, as: 'autor' }]
});
```

### 2. Paginación

```javascript
const pagina = parseInt(req.query.pagina) || 1;
const limite = parseInt(req.query.limite) || 10;
const offset = (pagina - 1) * limite;

const { count, rows } = await Noticia.findAndCountAll({
  limit: limite,
  offset: offset
});

res.json({
  data: rows,
  totalPaginas: Math.ceil(count / limite),
  paginaActual: pagina
});
```

### 3. Índices en MySQL

```javascript
// En el modelo
{
  indexes: [
    { fields: ['email'] },           // Índice simple
    { fields: ['titulo', 'slug'] }   // Índice compuesto
  ]
}
```

### 4. Limitar Campos

```javascript
// Solo traer campos necesarios
const usuarios = await Usuario.findAll({
  attributes: ['id', 'nombre', 'email']  // Sin contraseña
});
```

---

## 🐛 Debugging

### 1. Activar Logs de Sequelize

```javascript
// database.js
logging: console.log  // Ver queries SQL
```

### 2. Morgan para HTTP

```javascript
app.use(morgan('dev'));
// GET /api/usuarios 200 45.123 ms
```

### 3. Try-Catch con Logs

```javascript
try {
  await Usuario.create(data);
} catch (error) {
  console.error('Error al crear usuario:', error);
  console.error('Stack:', error.stack);
  next(error);
}
```

### 4. Postman Tests

```javascript
// En Postman > Tests
pm.test("Status es 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Tiene propiedad success", () => {
  const json = pm.response.json();
  pm.expect(json).to.have.property('success');
});
```

---

## 🎓 Resumen de Conceptos Clave

1. **MVC**: Separar modelos, vistas (rutas) y controladores
2. **Middlewares**: Funciones que procesan requests antes del controlador
3. **JWT**: Autenticación sin estado con tokens
4. **Bcrypt**: Encriptar contraseñas
5. **Validaciones**: express-validator para validar entrada
6. **Manejo de errores**: Centralizado con middleware
7. **ORM**: Sequelize para interactuar con MySQL
8. **Relaciones**: belongsTo, hasMany, belongsToMany
9. **CORS**: Permitir peticiones cross-origin
10. **Async/Await**: Manejar promesas de forma limpia

---

## 📚 Recursos Adicionales

- [Express.js Best Practices](https://expressjs.com/en/advanced/best-practice-security.html)
- [Sequelize Documentation](https://sequelize.org/docs/v6/)
- [JWT Introduction](https://jwt.io/introduction)
- [REST API Design](https://restfulapi.net/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

---

**¡Sigue aprendiendo y experimentando! 🚀**
