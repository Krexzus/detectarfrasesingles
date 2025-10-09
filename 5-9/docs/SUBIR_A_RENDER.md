# 🚀 Guía Rápida: Subir API a Render en 10 Minutos

## ✅ El servidor funciona localmente

Tu API está corriendo correctamente en `http://localhost:3000`. El error de `/sw.js` es normal (el navegador busca un Service Worker) y no afecta el funcionamiento.

---

## 📝 Pasos para subir a Render

### PASO 1: Preparar el Repositorio Git

Abre PowerShell en tu carpeta del proyecto y ejecuta:

```powershell
# Inicializar Git (si no lo has hecho)
git init

# Agregar todos los archivos
git add .

# Hacer commit
git commit -m "API Noticias lista para producción"

# Crear rama main
git branch -M main
```

### PASO 2: Subir a GitHub

#### Opción A: Desde GitHub Web (Más fácil)

1. Ve a https://github.com/new
2. Nombre del repositorio: `api-noticias-express`
3. Descripción: `API RESTful para noticias con Node.js y Express`
4. Deja todo lo demás como está
5. Click en "Create repository"

Ahora, en PowerShell ejecuta:

```powershell
# Conectar con tu repositorio (CAMBIA 'tu-usuario' por tu nombre de usuario de GitHub)
git remote add origin https://github.com/tu-usuario/api-noticias-express.git

# Subir el código
git push -u origin main
```

**Si te pide usuario y contraseña:** Usa un Personal Access Token (no la contraseña):
- Ve a GitHub → Settings → Developer settings → Personal access tokens → Generate new token
- Marca "repo" y guarda el token
- Úsalo como contraseña

---

### PASO 3: Crear Base de Datos MySQL en Clever Cloud (GRATIS)

**¿Por qué Clever Cloud?** Es el único con MySQL gratis y sin tarjeta de crédito.

1. Ve a https://www.clever-cloud.com/
2. Click en "TRY FOR FREE"
3. Regístrate con GitHub (recomendado) o email
4. Confirma tu email
5. En el dashboard, click en "Create" → "an add-on"
6. Selecciona "MySQL"
7. Región: `EU West (PAR)` (la más estable)
8. Plan: `DEV - Free`
9. Nombre: `mysql-noticias` (o el que prefieras)
10. Click en "Create"

**Obtener credenciales:**

1. Click en tu add-on de MySQL
2. Ve a la pestaña "Information"
3. **GUARDA ESTOS DATOS** (los necesitarás en Render):

```
Host: xxxxx.mysql.clever-cloud.com
Port: 3306
Database: xxxxx
User: xxxxx
Password: xxxxx
```

---

### PASO 4: Crear Web Service en Render

1. Ve a https://render.com
2. Click en "Get Started for Free"
3. Regístrate con GitHub (recomendado)
4. Autoriza a Render a acceder a tus repos
5. En el dashboard, click en "New +" → "Web Service"
6. Si no ves tu repositorio, click en "Configure account" y autorízalo
7. Selecciona tu repositorio `api-noticias-express`

**Configuración del servicio:**

```
Name: api-noticias
Region: Oregon (US West) - más cercano a Latinoamérica
Branch: main
Runtime: Node

Build Command:
npm install

Start Command:
npm start

Instance Type: Free
```

---

### PASO 5: Configurar Variables de Entorno en Render

En la sección "Environment Variables", agrega estos valores:

⚠️ **IMPORTANTE:** Usa las credenciales de Clever Cloud que guardaste en el Paso 3

```
NODE_ENV = production
PORT = 10000

# Credenciales de MySQL de Clever Cloud
DB_HOST = xxxxx.mysql.clever-cloud.com
DB_PORT = 3306
DB_NAME = xxxxx
DB_USER = xxxxx
DB_PASSWORD = xxxxx

# JWT Secret (genera uno nuevo y seguro)
JWT_SECRET = mi_clave_super_segura_produccion_2024_cambiar_esto_por_algo_unico
JWT_EXPIRES_IN = 7d

# CORS
CORS_ORIGIN = *
```

**Para generar un JWT_SECRET seguro:**

Ejecuta en PowerShell:
```powershell
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

---

### PASO 6: Desplegar

1. Click en "Create Web Service"
2. Render comenzará a construir y desplegar (2-5 minutos)
3. Verás los logs en tiempo real
4. Espera a que diga "Your service is live" 🎉

Tu API estará disponible en:
```
https://api-noticias-xxxx.onrender.com
```

---

### PASO 7: Crear Tablas en la Base de Datos

Una vez desplegada la API, necesitas crear las tablas.

#### Opción A: Usar la Shell de Render (Recomendado)

1. En tu servicio de Render, click en "Shell" (arriba)
2. Ejecuta:

```bash
npm run seed
```

Esto creará:
- ✅ Tablas (estados, perfiles, usuarios, categorias, noticias)
- ✅ Datos de prueba
- ✅ Usuarios: admin@noticias.com / admin123

#### Opción B: Desde MySQL Workbench

1. Descarga MySQL Workbench: https://dev.mysql.com/downloads/workbench/
2. Crea una conexión con las credenciales de Clever Cloud
3. Ejecuta el archivo `database/schema.sql`

---

### PASO 8: Probar la API en Producción

#### Probar en el navegador:

```
https://tu-servicio.onrender.com/
https://tu-servicio.onrender.com/api-docs
https://tu-servicio.onrender.com/api/health
```

#### Probar con Postman:

1. Abre Postman
2. Importa `docs/postman_environment_production.json`
3. Cambia la variable `base_url` por:
   ```
   https://tu-servicio.onrender.com/api
   ```
4. Haz login:
   ```
   POST /api/auth/login
   {
     "email": "admin@noticias.com",
     "password": "admin123"
   }
   ```
5. Usa el token para probar otros endpoints

#### Probar con cURL:

```bash
# Health check
curl https://tu-servicio.onrender.com/api/health

# Login
curl -X POST https://tu-servicio.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@noticias.com","password":"admin123"}'

# Ver noticias
curl https://tu-servicio.onrender.com/api/noticias
```

---

## 🎯 URLs de tu API desplegada

Una vez desplegada, tendrás:

- 🌐 **API Base:** `https://tu-servicio.onrender.com/api`
- 📚 **Swagger Docs:** `https://tu-servicio.onrender.com/api-docs`
- 🏥 **Health Check:** `https://tu-servicio.onrender.com/api/health`
- 🔐 **Login:** `https://tu-servicio.onrender.com/api/auth/login`
- 📰 **Noticias:** `https://tu-servicio.onrender.com/api/noticias`

---

## ⚠️ Consideraciones del Plan Gratuito

### Render Free Tier:
- ✅ 750 horas gratis al mes
- ⚠️ Se duerme después de 15 min sin uso
- ⚠️ Tarda ~30 seg en despertar
- ✅ Despierta automáticamente con cualquier petición

### Clever Cloud Free Tier:
- ✅ MySQL 256 MB gratis
- ✅ Sin tarjeta de crédito
- ✅ Permanece activo 24/7

**Para mantener Render activo 24/7:**

Usa **UptimeRobot** (gratis):
1. Ve a https://uptimerobot.com
2. Regístrate
3. Add New Monitor:
   - Type: HTTP(s)
   - URL: `https://tu-servicio.onrender.com/api/health`
   - Interval: Every 5 minutes
4. ¡Listo! Tu API estará siempre despierta

---

## 🔄 Actualizar la API

Para actualizar tu API desplegada:

```powershell
# Haces cambios en el código
git add .
git commit -m "Descripción de cambios"
git push

# Render detecta el cambio y redespliega automáticamente (2-3 min)
```

---

## 🐛 Solución de Problemas Comunes

### ❌ "Application failed to respond"

**Solución:**
- Ve a Logs en Render
- Busca el error específico
- Verifica que `PORT=10000` esté en las variables

### ❌ "Cannot connect to database"

**Solución:**
- Verifica las credenciales de MySQL
- Asegúrate de copiar correctamente desde Clever Cloud
- Verifica que el puerto sea 3306

### ❌ "Module not found"

**Solución:**
- Asegúrate de que `package.json` tenga todas las dependencias
- Verifica que el Build Command sea `npm install`

### ❌ La API responde muy lento la primera vez

**Causa:** El servicio estaba dormido (normal en plan gratuito)

**Solución:** Espera 30 segundos o usa UptimeRobot

---

## 📞 ¿Necesitas ayuda?

1. **Logs de Render:** Ve a tu servicio → "Logs"
2. **Documentación Render:** https://render.com/docs
3. **Documentación Clever Cloud:** https://www.clever-cloud.com/doc/

---

## 🎉 ¡Felicidades!

Tu API está en producción y disponible para el mundo entero. 

### Próximos pasos:

1. ✅ Comparte el link de Swagger con tu equipo
2. ✅ Configura un dominio personalizado
3. ✅ Agrega más endpoints según necesites
4. ✅ Implementa rate limiting para seguridad
5. ✅ Configura backups de la base de datos

**¡Tu API está lista para usarse en aplicaciones móviles, web y más!** 🚀