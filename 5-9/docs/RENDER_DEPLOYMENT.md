# Configuración para desplegar en Render.com

## 🚀 Pasos para desplegar en Render

### 1. Preparar el repositorio

1. Sube tu código a GitHub (si aún no lo has hecho):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - API Noticias"
   git branch -M main
   git remote add origin https://github.com/tu-usuario/tu-repo.git
   git push -u origin main
   ```

### 2. Crear servicio de Base de Datos MySQL

**Opción A: Usar Clever Cloud (Recomendado - tiene plan gratuito con MySQL)**

1. Ve a https://clever-cloud.com
2. Crea una cuenta
3. Crea un nuevo Add-on de MySQL
4. Obtén las credenciales (host, puerto, usuario, contraseña, nombre de BD)

**Opción B: Usar PlanetScale (MySQL serverless)**

1. Ve a https://planetscale.com
2. Crea una cuenta
3. Crea una nueva base de datos
4. Obtén la connection string

**Opción C: Usar Railway.app**

1. Ve a https://railway.app
2. Crea un nuevo proyecto
3. Agrega MySQL
4. Obtén las credenciales

### 3. Crear servicio Web en Render

1. Ve a https://render.com
2. Crea una cuenta si no tienes
3. Click en "New +" → "Web Service"
4. Conecta tu repositorio de GitHub
5. Configura el servicio:

   **Build Command:**
   ```
   npm install
   ```

   **Start Command:**
   ```
   npm start
   ```

   **Variables de entorno (Environment Variables):**
   ```
   NODE_ENV=production
   PORT=10000
   
   # Credenciales de tu base de datos MySQL (de Clever Cloud/PlanetScale/Railway)
   DB_HOST=tu-host-mysql.clever-cloud.com
   DB_PORT=3306
   DB_NAME=nombre_base_datos
   DB_USER=usuario
   DB_PASSWORD=contraseña_segura
   
   # JWT Secret (genera una clave segura)
   JWT_SECRET=clave_super_segura_para_produccion_12345abcdef
   JWT_EXPIRES_IN=7d
   
   # CORS (tu dominio frontend o *)
   CORS_ORIGIN=*
   ```

6. Click en "Create Web Service"

### 4. Configurar la Base de Datos

Una vez que el servicio esté corriendo en Render:

1. Conéctate a tu base de datos MySQL remota usando MySQL Workbench o phpMyAdmin
2. Ejecuta el script `database/schema.sql` para crear las tablas
3. (Opcional) Modifica y ejecuta el seeder para datos iniciales

**O ejecuta desde la shell de Render:**

```bash
# En el dashboard de Render, ve a Shell y ejecuta:
npm run seed
```

### 5. Probar la API

Tu API estará disponible en:
```
https://tu-servicio.onrender.com
```

Prueba los endpoints:
- `GET https://tu-servicio.onrender.com/` - Info de la API
- `GET https://tu-servicio.onrender.com/api-docs` - Documentación Swagger
- `POST https://tu-servicio.onrender.com/api/auth/login` - Login

### 6. Configurar dominio personalizado (Opcional)

En el dashboard de Render:
1. Ve a Settings → Custom Domain
2. Agrega tu dominio
3. Configura los DNS según las instrucciones

## ⚠️ Consideraciones importantes

### Sincronización de modelos

En producción, el código usa `{ alter: true }` para sincronizar modelos sin perder datos.
Si necesitas recrear las tablas, cambia temporalmente en `src/config/database.js`:

```javascript
await sequelize.sync({ force: true }); // ⚠️ Borra todos los datos
```

### Logs y monitoreo

Render proporciona logs en tiempo real. Para ver errores:
1. Ve a tu servicio en Render
2. Click en "Logs"
3. Filtra por errores

### Escalabilidad

El plan gratuito de Render:
- Se duerme después de 15 minutos de inactividad
- Tarda ~30 segundos en despertar
- 750 horas/mes gratis

Para producción real, considera el plan de pago.

## 🔧 Solución de problemas

### Error de conexión a la base de datos

- Verifica que las credenciales de MySQL sean correctas
- Asegúrate de que el host de la BD permita conexiones externas
- Revisa que el puerto sea el correcto (usualmente 3306)

### Error de módulos no encontrados

- Asegúrate de que todas las dependencias estén en `package.json`
- Verifica que el build command sea `npm install`

### Error 502/503

- El servicio puede estar iniciando (espera 30-60 segundos)
- Revisa los logs para ver el error específico
- Verifica que el `PORT` en las variables de entorno sea correcto

## 📱 Actualizar la API

Para actualizar tu API desplegada:

1. Haz cambios en tu código local
2. Commit y push a GitHub:
   ```bash
   git add .
   git commit -m "Descripción de cambios"
   git push
   ```
3. Render detectará los cambios automáticamente y desplegará la nueva versión

## 🌐 URLs importantes

Después del despliegue, actualiza estas URLs en tu documentación:

- API Base URL: `https://tu-servicio.onrender.com/api`
- Swagger Docs: `https://tu-servicio.onrender.com/api-docs`
- Health Check: `https://tu-servicio.onrender.com/`