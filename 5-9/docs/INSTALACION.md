# 📚 Guía Completa - Instalación y Configuración

Esta guía te llevará paso a paso desde cero hasta tener tu API funcionando.

---

## 📦 Parte 1: Instalar XAMPP

### ¿Qué es XAMPP?

XAMPP es un paquete de software que incluye:
- **Apache** - Servidor web
- **MySQL/MariaDB** - Sistema de gestión de bases de datos
- **PHP** - Lenguaje de programación
- **phpMyAdmin** - Herramienta web para gestionar MySQL

Para este proyecto solo necesitamos **MySQL** y **phpMyAdmin**.

### Pasos de Instalación

1. **Descargar XAMPP**
   - Ve a https://www.apachefriends.org/
   - Descarga la versión para Windows
   - Elige la versión más reciente (8.x recomendado)

2. **Instalar XAMPP**
   - Ejecuta el instalador descargado
   - Si Windows te pregunta sobre el firewall, permite el acceso
   - Elige la carpeta de instalación (por defecto: `C:\xampp`)
   - Selecciona los componentes:
     - ✅ MySQL
     - ✅ phpMyAdmin
     - ✅ Apache (opcional, pero recomendado para phpMyAdmin)
   - Haz clic en "Next" hasta finalizar

3. **Iniciar XAMPP Control Panel**
   - Busca "XAMPP Control Panel" en el menú de Windows
   - Ejecútalo (preferiblemente como Administrador)

4. **Iniciar MySQL**
   - En el XAMPP Control Panel, haz clic en "Start" junto a **MySQL**
   - El botón se volverá verde cuando esté activo
   - También inicia **Apache** si quieres usar phpMyAdmin

5. **Verificar que MySQL está corriendo**
   - El puerto por defecto es 3306
   - Si ves un error de puerto ocupado, puede que otro servicio esté usando el puerto
   - Solución: Haz clic en "Config" > "my.ini" y cambia el puerto a 3307

---

## 🗄️ Parte 2: Crear la Base de Datos

### Opción A: Usar phpMyAdmin (Recomendado para principiantes)

1. **Abrir phpMyAdmin**
   - Abre tu navegador
   - Ve a: `http://localhost/phpmyadmin`
   - No necesitas usuario/contraseña por defecto

2. **Crear la Base de Datos**
   - Haz clic en "Nueva" en el panel izquierdo
   - Nombre de la base de datos: `api_noticias`
   - Cotejamiento (Collation): `utf8mb4_general_ci`
   - Haz clic en "Crear"

3. **Insertar Datos Iniciales** (Opcional pero recomendado)
   - Haz clic en la base de datos `api_noticias`
   - Ve a la pestaña "SQL"
   - Abre el archivo `database/seed.sql` de este proyecto
   - Copia y pega el contenido en el cuadro de texto
   - Haz clic en "Continuar"

### Opción B: Usar MySQL desde la terminal

```bash
# Abrir terminal en C:\xampp\mysql\bin
cd C:\xampp\mysql\bin

# Conectar a MySQL
mysql.exe -u root

# Crear base de datos
CREATE DATABASE api_noticias CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

# Usar la base de datos
USE api_noticias;

# Salir
EXIT;
```

---

## 🔧 Parte 3: Configurar el Proyecto Node.js

### 1. Verificar Node.js y npm

```powershell
# Verificar que Node.js está instalado
node --version
# Debe mostrar algo como: v18.x.x o v20.x.x

# Verificar npm
npm --version
# Debe mostrar algo como: 9.x.x o 10.x.x
```

Si no tienes Node.js instalado:
- Descárgalo de https://nodejs.org/
- Instala la versión LTS (Long Term Support)
- Reinicia tu terminal después de la instalación

### 2. Instalar Dependencias

```powershell
# Navega a la carpeta del proyecto
cd C:\Users\julio\Desktop\5-9

# Instalar todas las dependencias
npm install

# Espera a que termine (puede tardar 1-2 minutos)
```

### 3. Configurar Variables de Entorno

El archivo `.env` ya está creado con valores por defecto. Verifica que los valores sean correctos:

```env
# Abre el archivo .env y revisa estos valores:

PORT=3000                    # Puerto del servidor (puedes cambiarlo)
NODE_ENV=development         # Entorno de desarrollo

DB_HOST=localhost            # Host de MySQL
DB_PORT=3306                 # Puerto de MySQL (3306 por defecto)
DB_NAME=api_noticias         # Nombre de tu base de datos
DB_USER=root                 # Usuario de MySQL (root por defecto)
DB_PASSWORD=                 # Contraseña (vacía por defecto en XAMPP)

JWT_SECRET=mi_clave_secreta_123456    # Cambia esto en producción
JWT_EXPIRES_IN=24h           # Expiración del token
```

**⚠️ IMPORTANTE para PRODUCCIÓN:**
- Cambia `JWT_SECRET` por una clave larga y aleatoria
- Cambia `DB_PASSWORD` y pon una contraseña fuerte
- Cambia `NODE_ENV` a `production`

### 4. Iniciar el Servidor

```powershell
# Modo desarrollo (con auto-reload)
npm run dev

# O modo producción
npm start
```

**Salida esperada:**

```
🔄 Iniciando servidor...

📊 Conectando a MySQL...
✅ Conexión a MySQL establecida correctamente.

📋 Sincronizando modelos con la base de datos...
✅ Modelos sincronizados con la base de datos.

============================================================
✅ Servidor corriendo en el puerto 3000
🌐 URL: http://localhost:3000
📚 API: http://localhost:3000/api
🔧 Entorno: development
============================================================
```

Si ves este mensaje, ¡todo está funcionando! 🎉

---

## 🧪 Parte 4: Verificar que Todo Funciona

### 1. Verificar el Servidor

Abre tu navegador y ve a:
```
http://localhost:3000
```

Deberías ver un mensaje JSON de bienvenida.

### 2. Verificar las Tablas

1. Ve a phpMyAdmin: `http://localhost/phpmyadmin`
2. Haz clic en la base de datos `api_noticias`
3. Deberías ver estas tablas creadas automáticamente:
   - `categorias`
   - `estados`
   - `noticias`
   - `perfiles`
   - `usuarios`

### 3. Probar un Endpoint

Abre Postman o tu navegador y prueba:

```
GET http://localhost:3000/api
```

Deberías ver una respuesta JSON con la lista de endpoints disponibles.

### 4. Insertar Datos Iniciales

Si no lo hiciste antes, ejecuta el script SQL:
1. Abre phpMyAdmin
2. Selecciona la base de datos `api_noticias`
3. Ve a la pestaña "SQL"
4. Copia el contenido de `database/seed.sql`
5. Pega y ejecuta

Esto creará:
- 5 estados predefinidos
- 5 perfiles de usuario
- 8 categorías de noticias

---

## 🚀 Parte 5: Crear Tu Primer Usuario

### Usando Postman

1. **Abrir Postman**

2. **Crear nueva petición POST**
   - Método: POST
   - URL: `http://localhost:3000/api/auth/register`

3. **Configurar Headers**
   ```
   Content-Type: application/json
   ```

4. **Agregar Body (JSON)**
   ```json
   {
     "nombre": "Tu Nombre",
     "email": "tu@email.com",
     "password": "123456",
     "telefono": "+34 612345678",
     "id_perfil": 4,
     "id_estado": 1
   }
   ```

5. **Enviar petición**
   - Deberías recibir un código 201
   - Y un token JWT en la respuesta

6. **Copiar el token**
   - Guarda el token que aparece en la respuesta
   - Lo necesitarás para crear noticias

---

## 📝 Parte 6: Crear Tu Primera Noticia

1. **Nueva petición POST en Postman**
   - Método: POST
   - URL: `http://localhost:3000/api/noticias`

2. **Agregar Headers**
   ```
   Content-Type: application/json
   Authorization: Bearer TU_TOKEN_AQUI
   ```
   (Reemplaza `TU_TOKEN_AQUI` con el token que obtuviste al registrarte)

3. **Agregar Body (JSON)**
   ```json
   {
     "titulo": "Mi primera noticia sobre tecnología",
     "resumen": "Un breve resumen que captura la esencia de la noticia",
     "contenido": "Este es el contenido completo de mi primera noticia. Debe tener al menos 50 caracteres para cumplir con las validaciones. Aquí puedo escribir todo el artículo con detalles, ejemplos y conclusiones.",
     "imagen": "https://picsum.photos/800/600",
     "id_categoria": 1,
     "id_estado": 4
   }
   ```

4. **Enviar**
   - Deberías recibir un código 201
   - Y los datos de la noticia creada

5. **Verificar en la Base de Datos**
   - Ve a phpMyAdmin
   - Abre la tabla `noticias`
   - Deberías ver tu noticia creada

---

## 🐛 Solución de Problemas Comunes

### Error: "Cannot connect to MySQL"

**Causas posibles:**
1. MySQL no está corriendo en XAMPP
2. Puerto incorrecto en `.env`
3. Credenciales incorrectas

**Soluciones:**
1. Abre XAMPP Control Panel y asegúrate de que MySQL esté en verde (Started)
2. Verifica el puerto en XAMPP Config y actualiza `.env`
3. Verifica que `DB_USER` sea `root` y `DB_PASSWORD` esté vacío (por defecto)

---

### Error: "Unknown database 'api_noticias'"

**Causa:** La base de datos no existe

**Solución:**
1. Ve a phpMyAdmin: `http://localhost/phpmyadmin`
2. Crea la base de datos `api_noticias`
3. Reinicia el servidor Node.js

---

### Error: "Port 3000 already in use"

**Causa:** Otro proceso está usando el puerto 3000

**Soluciones:**
1. Cambia el puerto en `.env`: `PORT=3001`
2. O cierra el otro proceso:
   ```powershell
   # Ver qué está usando el puerto 3000
   netstat -ano | findstr :3000
   
   # Matar el proceso (reemplaza PID con el número que te dio el comando anterior)
   taskkill /PID <PID> /F
   ```

---

### Error: "Token inválido o expirado"

**Causa:** El token JWT expiró o es inválido

**Solución:**
1. Haz login de nuevo para obtener un nuevo token
2. POST a `http://localhost:3000/api/auth/login`

---

### Error: "No tienes permisos suficientes"

**Causa:** Tu usuario no tiene el nivel de permiso requerido

**Solución:**
1. Algunos endpoints requieren nivel 4 o 5 (admin)
2. Al registrarte, usa `id_perfil: 4` para tener permisos de administrador
3. Niveles de permiso:
   - 1: Usuario básico
   - 2: Autor
   - 3: Editor
   - 4: Administrador
   - 5: Super Administrador

---

## 📖 Siguientes Pasos

1. **Lee la documentación completa en el README.md**
2. **Consulta POSTMAN.md para ver todos los endpoints**
3. **Explora el código para entender cómo funciona**
4. **Modifica y experimenta con tu propia lógica**

---

## 🎓 Conceptos Clave Aprendidos

### 1. ORM (Sequelize)
- Define modelos en JavaScript en lugar de escribir SQL
- Las tablas se crean automáticamente
- Las relaciones se manejan fácilmente

### 2. Middlewares de Express
- `auth.js`: Verifica que el usuario esté autenticado
- `validators.js`: Valida los datos de entrada
- `errorHandler.js`: Maneja todos los errores de forma centralizada

### 3. Controladores
- Separan la lógica de negocio de las rutas
- Un controlador por modelo (usuario, noticia, etc.)
- Funciones async/await para manejar operaciones asíncronas

### 4. JWT (JSON Web Tokens)
- Autenticación sin sesiones
- El token se envía en el header Authorization
- Cada token contiene el ID del usuario

### 5. Validaciones
- express-validator valida los datos antes de procesarlos
- Previene inyecciones SQL y otros ataques
- Respuestas claras sobre qué datos son inválidos

---

## 💡 Mejoras Sugeridas

Una vez que domines lo básico, puedes agregar:

1. **Subida de archivos** (imágenes con Multer)
2. **Paginación avanzada**
3. **Sistema de comentarios** en noticias
4. **Likes y reacciones**
5. **Búsqueda full-text** con Elasticsearch
6. **Notificaciones** en tiempo real con Socket.io
7. **Rate limiting** para prevenir abuso
8. **Caché** con Redis
9. **Tests** con Jest o Mocha
10. **Documentación automática** con Swagger

---

## 🎉 ¡Felicidades!

Si llegaste hasta aquí y todo funciona, ¡has creado tu primera API RESTful completa con Node.js, Express y MySQL!

**Recursos adicionales:**
- Documentación de Express: https://expressjs.com/
- Documentación de Sequelize: https://sequelize.org/
- Documentación de JWT: https://jwt.io/
- MDN Web Docs: https://developer.mozilla.org/

---

**¿Necesitas ayuda?**
- Revisa los archivos de código, todos tienen comentarios explicativos
- Consulta la documentación oficial de cada tecnología
- Experimenta y aprende haciendo

**¡Mucha suerte en tu viaje como desarrollador! 🚀**
