# 🧪 Guía de Pruebas con Postman

Esta guía te muestra cómo probar todos los endpoints de la API paso a paso.

## 📋 Preparación

1. Abre Postman (descárgalo de https://www.postman.com/ si no lo tienes)
2. Crea una nueva colección llamada "API Noticias"
3. Asegúrate de que el servidor esté corriendo en http://localhost:3000

---

## 🔐 1. AUTENTICACIÓN

### 1.1 Registrar un Usuario

**Método:** POST  
**URL:** `http://localhost:3000/api/auth/register`  
**Headers:**
```
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "nombre": "Juan Pérez",
  "email": "juan@example.com",
  "password": "123456",
  "telefono": "+34 612345678",
  "id_perfil": 2,
  "id_estado": 1
}
```

**Respuesta Esperada (201):**
```json
{
  "success": true,
  "message": "Usuario registrado exitosamente",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "data": {
    "id": 1,
    "nombre": "Juan Pérez",
    "email": "juan@example.com",
    ...
  }
}
```

**⚠️ IMPORTANTE:** Copia el `token` de la respuesta. Lo necesitarás para las siguientes peticiones.

---

### 1.2 Iniciar Sesión

**Método:** POST  
**URL:** `http://localhost:3000/api/auth/login`  
**Headers:**
```
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "email": "juan@example.com",
  "password": "123456"
}
```

**Respuesta Esperada (200):**
```json
{
  "success": true,
  "message": "Inicio de sesión exitoso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "data": { ... }
}
```

---

### 1.3 Obtener Mi Perfil

**Método:** GET  
**URL:** `http://localhost:3000/api/auth/me`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Respuesta Esperada (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "nombre": "Juan Pérez",
    "email": "juan@example.com",
    "perfil": { ... },
    "estado": { ... }
  }
}
```

---

## 📰 2. NOTICIAS

### 2.1 Obtener Todas las Noticias

**Método:** GET  
**URL:** `http://localhost:3000/api/noticias`  
**Headers:** No requiere autenticación

**Query Params (Opcionales):**
- `categoria=1` - Filtrar por categoría
- `estado=4` - Filtrar por estado
- `autor=1` - Filtrar por autor
- `buscar=tecnología` - Buscar en título y contenido
- `limite=10` - Límite de resultados por página
- `pagina=1` - Número de página

**Ejemplo con filtros:**
```
http://localhost:3000/api/noticias?categoria=1&estado=4&limite=5&pagina=1
```

---

### 2.2 Obtener una Noticia por ID

**Método:** GET  
**URL:** `http://localhost:3000/api/noticias/1`  
**Headers:** No requiere autenticación

---

### 2.3 Crear una Noticia (Requiere autenticación)

**Método:** POST  
**URL:** `http://localhost:3000/api/noticias`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "titulo": "Nueva tecnología revoluciona el mundo de la IA",
  "resumen": "Un breve resumen de la noticia que captura la atención del lector.",
  "contenido": "El contenido completo de la noticia debe tener al menos 50 caracteres. Aquí puedes escribir todo el artículo con detalles, análisis y conclusiones. Puedes incluir múltiples párrafos para hacer la noticia más completa e interesante para los lectores.",
  "imagen": "https://picsum.photos/800/600",
  "id_categoria": 1,
  "id_estado": 4
}
```

**Respuesta Esperada (201):**
```json
{
  "success": true,
  "message": "Noticia creada exitosamente",
  "data": { ... }
}
```

---

### 2.4 Actualizar una Noticia (Requiere autenticación)

**Método:** PUT  
**URL:** `http://localhost:3000/api/noticias/1`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "titulo": "Título actualizado de la noticia",
  "contenido": "Contenido actualizado con más información relevante sobre el tema tratado en el artículo."
}
```

---

### 2.5 Eliminar una Noticia (Requiere autenticación)

**Método:** DELETE  
**URL:** `http://localhost:3000/api/noticias/1`  
**Headers:**
```
Authorization: Bearer TU_TOKEN_AQUI
```

---

### 2.6 Obtener Mis Noticias (Requiere autenticación)

**Método:** GET  
**URL:** `http://localhost:3000/api/noticias/usuario/mis-noticias`  
**Headers:**
```
Authorization: Bearer TU_TOKEN_AQUI
```

---

## 📁 3. CATEGORÍAS

### 3.1 Obtener Todas las Categorías

**Método:** GET  
**URL:** `http://localhost:3000/api/categorias`

---

### 3.2 Crear una Categoría (Requiere nivel 3+)

**Método:** POST  
**URL:** `http://localhost:3000/api/categorias`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "nombre": "Medio Ambiente",
  "descripcion": "Noticias sobre ecología y medio ambiente",
  "icono": "🌱",
  "color": "#28a745"
}
```

---

## 🎭 4. ESTADOS

### 4.1 Obtener Todos los Estados

**Método:** GET  
**URL:** `http://localhost:3000/api/estados`

---

### 4.2 Crear un Estado (Requiere nivel 4+)

**Método:** POST  
**URL:** `http://localhost:3000/api/estados`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "nombre": "Archivado",
  "descripcion": "Contenido archivado",
  "color": "#6c757d"
}
```

---

## 👤 5. PERFILES

### 5.1 Obtener Todos los Perfiles

**Método:** GET  
**URL:** `http://localhost:3000/api/perfiles`

---

### 5.2 Crear un Perfil (Requiere nivel 5)

**Método:** POST  
**URL:** `http://localhost:3000/api/perfiles`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "nombre": "Moderador",
  "descripcion": "Puede moderar comentarios y contenido",
  "nivel_permiso": 3
}
```

---

## 👥 6. USUARIOS (Requiere nivel 4+)

### 6.1 Obtener Todos los Usuarios

**Método:** GET  
**URL:** `http://localhost:3000/api/usuarios`  
**Headers:**
```
Authorization: Bearer TU_TOKEN_AQUI
```

---

### 6.2 Crear un Usuario

**Método:** POST  
**URL:** `http://localhost:3000/api/usuarios`  
**Headers:**
```
Content-Type: application/json
Authorization: Bearer TU_TOKEN_AQUI
```

**Body (JSON):**
```json
{
  "nombre": "María González",
  "email": "maria@example.com",
  "password": "123456",
  "telefono": "+34 687654321",
  "id_perfil": 3,
  "id_estado": 1
}
```

---

## 🔍 7. ESCENARIOS DE PRUEBA

### Escenario 1: Flujo Completo de Publicación

1. Registrar usuario → Obtener token
2. Crear categoría
3. Crear noticia en estado "Borrador" (id_estado: 5)
4. Actualizar noticia a "Publicado" (id_estado: 4)
5. Obtener lista de noticias publicadas
6. Ver noticia específica (incrementa contador de vistas)

### Escenario 2: Búsqueda y Filtrado

1. Obtener todas las categorías
2. Filtrar noticias por categoría específica
3. Buscar noticias con palabra clave
4. Paginar resultados (limite=5, pagina=2)

### Escenario 3: Gestión de Permisos

1. Intentar crear noticia sin token (debe fallar 401)
2. Login y crear noticia (debe funcionar)
3. Intentar editar noticia de otro usuario (debe fallar 403)
4. Admin edita cualquier noticia (debe funcionar)

---

## 📊 Códigos de Estado HTTP

- `200` OK - Petición exitosa
- `201` Created - Recurso creado exitosamente
- `400` Bad Request - Error en los datos enviados
- `401` Unauthorized - No autenticado (falta token)
- `403` Forbidden - No autorizado (sin permisos)
- `404` Not Found - Recurso no encontrado
- `500` Internal Server Error - Error del servidor

---

## 💡 Consejos para Postman

1. **Crear Variables de Entorno:**
   - `base_url`: `http://localhost:3000`
   - `token`: Guardarlo automáticamente después del login

2. **Script de Pre-request para agregar token automático:**
   ```javascript
   pm.request.headers.add({
     key: 'Authorization',
     value: 'Bearer ' + pm.environment.get('token')
   });
   ```

3. **Script de Test para guardar token después del login:**
   ```javascript
   if (pm.response.code === 200) {
     var jsonData = pm.response.json();
     pm.environment.set('token', jsonData.token);
   }
   ```

---

## 🐛 Problemas Comunes

**Error 401 "Token no proporcionado"**
- Verifica que el header Authorization esté presente
- Formato correcto: `Bearer TU_TOKEN_AQUI` (con espacio)

**Error 403 "No tienes permisos"**
- Tu usuario no tiene el nivel de permiso requerido
- Crea un usuario admin o usa una cuenta con más permisos

**Error 400 "Email ya registrado"**
- El email ya existe en la base de datos
- Usa otro email o elimina el usuario existente

**Error 404 "No se encontró"**
- Verifica que el ID del recurso exista
- Revisa la URL del endpoint
