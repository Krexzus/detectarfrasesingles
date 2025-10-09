# 🧪 Guía Completa para Probar la API con Postman

## 📋 Requisitos Previos

1. **API ejecutándose:** Asegúrate de que tu servidor esté corriendo en `http://localhost:3000`
2. **Base de datos poblada:** Ejecuta `npm run seed` para tener datos de prueba
3. **Postman instalado:** Descárgalo desde https://www.postman.com/downloads/

## 🚀 Configuración Inicial

### 1. Importar Archivos

1. Abre Postman
2. Haz clic en **"Import"** (esquina superior izquierda)
3. Selecciona **"File"**
4. Navega a la carpeta `docs/` de tu proyecto
5. Importa ambos archivos:
   - `postman_environment.json` (entorno)
   - `postman_collection.json` (colección)

### 2. Configurar Entorno

1. En Postman, selecciona el entorno **"API Noticias - Local"** del dropdown superior derecho
2. Verifica que las variables estén configuradas:
   - `base_url`: `http://localhost:3000/api`
   - `jwt_token`: (se llenará automáticamente)

## 📚 Estructura de la Colección

La colección está organizada en carpetas:

### 🔐 Autenticación
- **Registrar Usuario**: Crear nueva cuenta
- **Iniciar Sesión**: Obtener token JWT (se guarda automáticamente)

### 👥 Usuarios
- CRUD completo para gestión de usuarios

### 🏷️ Perfiles
- Gestión de roles/perfiles de usuario

### 📊 Estados
- Estados del sistema (Activo, Inactivo, etc.)

### 📂 Categorías
- Categorías de noticias

### 📰 Noticias
- Gestión completa de noticias con filtros y búsqueda

## 🎯 Flujo de Prueba Recomendado

### Paso 1: Autenticación
1. Ejecuta **"Iniciar Sesión"** con credenciales de prueba:
   - Email: `admin@noticias.com`
   - Password: `admin123`
2. El token JWT se guardará automáticamente en las variables

### Paso 2: Endpoints Públicos
Prueba estos endpoints sin necesidad de autenticación:
- `GET /api/noticias` - Ver noticias existentes
- `GET /api/categorias` - Ver categorías
- `GET /api/estados` - Ver estados

### Paso 3: Endpoints Protegidos
Una vez autenticado, prueba:
- `POST /api/noticias` - Crear nueva noticia
- `PUT /api/noticias/:id` - Editar noticia existente
- `GET /api/noticias/usuario/mis-noticias` - Ver tus noticias

## 🔍 Características Especiales

### Variables Automáticas
- El token JWT se guarda automáticamente después del login
- Todas las peticiones usan la variable `{{base_url}}`

### Tests Automáticos
- La petición de login incluye un test que guarda el token automáticamente
- Los errores se muestran claramente en las respuestas

### Datos de Ejemplo
Todos los endpoints incluyen ejemplos de JSON válidos para probar.

## 🐛 Solución de Problemas

### Error 401 Unauthorized
- Asegúrate de haber ejecutado el login primero
- Verifica que el token se guardó en las variables del entorno

### Error 404 Not Found
- Verifica que la API esté corriendo en `http://localhost:3000`
- Confirma que la variable `base_url` esté correcta

### Error de Conexión
- Asegúrate de que XAMPP esté ejecutándose
- Verifica que MySQL esté iniciado

## 📝 Consejos para Testing

1. **Usa el entorno correcto:** Siempre selecciona "API Noticias - Local"
2. **Orden de ejecución:** Autenticación primero, luego endpoints protegidos
3. **Datos de prueba:** Usa los IDs que ves en las respuestas GET
4. **Verifica respuestas:** Revisa los códigos de estado y mensajes de error
5. **Prueba límites:** Intenta crear datos inválidos para ver validaciones

## 🎉 ¡Listo para Probar!

Con esta configuración, tienes una suite completa de pruebas para validar todos los aspectos de tu API RESTful. ¡Disfruta probando tu aplicación!