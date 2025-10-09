# 🚀 Guía Completa de Despliegue - API Noticias

Esta guía te ayudará a desplegar tu API en producción usando **Render** para el backend y diferentes opciones para la base de datos MySQL.

## 📋 Tabla de Contenidos

1. [Preparación del Proyecto](#1-preparación-del-proyecto)
2. [Base de Datos en la Nube](#2-base-de-datos-en-la-nube)
3. [Despliegue en Render](#3-despliegue-en-render)
4. [Configuración de Variables de Entorno](#4-configuración-de-variables-de-entorno)
5. [Poblar la Base de Datos](#5-poblar-la-base-de-datos)
6. [Probar la API en Producción](#6-probar-la-api-en-producción)
7. [Monitoreo y Mantenimiento](#7-monitoreo-y-mantenimiento)
8. [Solución de Problemas](#8-solución-de-problemas)

---

## 1. Preparación del Proyecto

### 1.1 Verificar archivos necesarios

Asegúrate de tener estos archivos en tu proyecto:

- ✅ `package.json` - Con todas las dependencias
- ✅ `.env.example` - Template de variables de entorno
- ✅ `.gitignore` - Para no subir archivos sensibles
- ✅ `render.yaml` - Configuración de Render (opcional)
- ✅ `README.md` - Documentación del proyecto

### 1.2 Crear repositorio en GitHub

```bash
# Inicializar git (si no lo has hecho)
git init

# Agregar todos los archivos
git add .

# Hacer el primer commit
git commit -m "Initial commit - API Noticias"

# Crear repositorio en GitHub y vincularlo
git branch -M main
git remote add origin https://github.com/tu-usuario/api-noticias.git
git push -u origin main
```

**⚠️ IMPORTANTE:** Asegúrate de que el archivo `.env` esté en `.gitignore` para no subir credenciales.

---

## 2. Base de Datos en la Nube

Necesitas una base de datos MySQL en la nube. Aquí tienes 3 opciones:

### Opción A: Clever Cloud (Recomendado - Plan Gratuito)

**Ventajas:** ✅ Plan gratuito, ✅ MySQL real, ✅ Fácil configuración

1. Ve a https://clever-cloud.com
2. Crea una cuenta gratuita
3. Click en "Create..." → "an add-on"
4. Selecciona "MySQL"
5. Elige el plan gratuito (Plan S - 256 MB)
6. Dale un nombre a tu base de datos
7. Click en "Create"

**Obtener credenciales:**
- Ve a la sección "Add-ons" → Click en tu MySQL
- En "Information" verás:
  - `Host`: xxx.mysql.clever-cloud.com
  - `Port`: 3306
  - `Database`: xxx
  - `User`: xxx
  - `Password`: xxx

### Opción B: Railway.app (Fácil y rápido)

**Ventajas:** ✅ $5 gratis al mes, ✅ Configuración automática

1. Ve a https://railway.app
2. Sign up con GitHub
3. Click en "New Project"
4. Selecciona "Deploy MySQL"
5. Una vez creado, click en el servicio MySQL
6. Ve a la pestaña "Connect"
7. Copia las credenciales

### Opción C: PlanetScale (Serverless)

**Ventajas:** ✅ Serverless, ✅ Escalable

1. Ve a https://planetscale.com
2. Crea una cuenta
3. Create new database
4. Obtén la connection string

---

## 3. Despliegue en Render

### 3.1 Crear cuenta en Render

1. Ve a https://render.com
2. Sign up con GitHub (recomendado)
3. Autoriza a Render a acceder a tus repositorios

### 3.2 Crear Web Service

1. En el dashboard, click en "New +" → "Web Service"
2. Conecta tu repositorio de GitHub
3. Si no lo ves, click en "Configure account" y autoriza el repositorio
4. Selecciona el repositorio `api-noticias`

### 3.3 Configurar el servicio

Completa el formulario con estos valores:

**Name:** `api-noticias` (o el nombre que prefieras)

**Region:** Oregon (US West) - el más cercano a Latinoamérica

**Branch:** `main`

**Runtime:** `Node`

**Build Command:**
```
npm install
```

**Start Command:**
```
npm start
```

**Plan:** `Free` (para empezar)

---

## 4. Configuración de Variables de Entorno

En la sección "Environment" de Render, agrega estas variables:

### Variables obligatorias:

```env
NODE_ENV=production
PORT=10000

# Credenciales de tu base de datos MySQL (de Clever Cloud/Railway/PlanetScale)
DB_HOST=xxx.mysql.clever-cloud.com
DB_PORT=3306
DB_NAME=nombre_base_datos
DB_USER=usuario_bd
DB_PASSWORD=contraseña_bd

# JWT Secret (genera una clave segura)
JWT_SECRET=clave_super_segura_para_produccion_12345abcdef_cambiar
JWT_EXPIRES_IN=7d

# CORS (tu dominio frontend o * para permitir todos)
CORS_ORIGIN=*
```

### 4.1 Generar JWT_SECRET seguro

Puedes generar una clave segura con:

**Opción 1 - Node.js:**
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

**Opción 2 - Online:**
https://generate-secret.vercel.app/64

### 4.2 Guardar y desplegar

Click en "Create Web Service" - Render comenzará a construir y desplegar tu aplicación.

⏱️ El primer despliegue puede tardar 2-5 minutos.

---

## 5. Poblar la Base de Datos

Una vez desplegada la API, necesitas crear las tablas y datos iniciales.

### Opción A: Desde MySQL Workbench (Local)

1. Abre MySQL Workbench
2. Crea una nueva conexión con las credenciales de tu BD en la nube
3. Ejecuta el archivo `database/schema.sql`
4. (Opcional) Ejecuta inserts manuales o modifica el seeder

### Opción B: Desde la Shell de Render

1. Ve a tu servicio en Render
2. Click en la pestaña "Shell" en el menú superior
3. Ejecuta el seeder:

```bash
npm run seed
```

Este comando creará:
- Estados (Activo, Inactivo, Pendiente, Eliminado)
- Perfiles (Administrador, Editor, Usuario)
- Usuarios de prueba
- Categorías
- Noticias de ejemplo

**Credenciales de prueba:**
- Admin: `admin@noticias.com` / `admin123`
- Editor: `juan@noticias.com` / `editor123`
- Usuario: `maria@noticias.com` / `usuario123`

---

## 6. Probar la API en Producción

### 6.1 Obtener la URL de tu API

Render te dará una URL como:
```
https://api-noticias-xxxx.onrender.com
```

### 6.2 Probar endpoints básicos

**Health Check:**
```bash
curl https://api-noticias-xxxx.onrender.com/api/health
```

**Documentación Swagger:**
```
https://api-noticias-xxxx.onrender.com/api-docs
```

**Login:**
```bash
curl -X POST https://api-noticias-xxxx.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@noticias.com","password":"admin123"}'
```

### 6.3 Configurar Postman para producción

1. Abre Postman
2. Importa `docs/postman_environment_production.json`
3. Actualiza la variable `base_url` con tu URL de Render:
   ```
   https://api-noticias-xxxx.onrender.com/api
   ```
4. Haz login y prueba todos los endpoints

---

## 7. Monitoreo y Mantenimiento

### 7.1 Ver logs en tiempo real

1. Ve a tu servicio en Render
2. Click en "Logs" en el menú superior
3. Aquí verás todos los logs de la aplicación

### 7.2 Monitoreo de uptime

El plan gratuito de Render:
- ✅ Se duerme después de 15 minutos sin actividad
- ✅ Despierta automáticamente con la primera petición (~30 seg)
- ✅ 750 horas gratuitas al mes

**Para mantener la API despierta 24/7:**

Usa un servicio como **UptimeRobot** (gratis):
1. Ve a https://uptimerobot.com
2. Crea una cuenta
3. Agrega un nuevo monitor:
   - Type: HTTP(s)
   - URL: `https://tu-api.onrender.com/api/health`
   - Interval: 5 minutos
4. El servicio hará ping cada 5 minutos, manteniendo tu API activa

### 7.3 Actualizaciones automáticas

Render se actualiza automáticamente con cada push a GitHub:

```bash
# Haces cambios en el código
git add .
git commit -m "Mejoras en la API"
git push

# Render detecta el cambio y redespliega automáticamente
```

---

## 8. Solución de Problemas

### ❌ Error: "Application failed to respond"

**Causas comunes:**
- El puerto no coincide con la variable `PORT`
- Error en la conexión a la base de datos
- Módulos faltantes

**Solución:**
1. Ve a los logs de Render
2. Busca el error específico
3. Verifica que `PORT=10000` esté en las variables de entorno
4. Asegúrate de que las credenciales de MySQL sean correctas

### ❌ Error: "Cannot connect to database"

**Solución:**
1. Verifica las credenciales de MySQL en las variables de entorno
2. Asegúrate de que la base de datos acepte conexiones externas
3. Verifica el puerto (usualmente 3306)
4. En Clever Cloud, verifica que la BD esté activa

### ❌ La API responde muy lento

**Causa:** El servicio estaba dormido (plan gratuito)

**Soluciones:**
- Usar UptimeRobot para mantenerla activa
- Upgrade a plan de pago ($7/mes) para evitar suspensiones
- Aceptar el delay inicial (~30 seg) en el plan gratuito

### ❌ Error 502/503

**Causa:** El servicio está iniciando o reiniciando

**Solución:**
- Espera 30-60 segundos
- Revisa los logs para ver si hay errores
- Verifica que el build command sea correcto

---

## 🎉 ¡Listo!

Tu API está ahora en producción y disponible 24/7 en internet.

### URLs importantes:

- 🌐 **API Base:** `https://tu-servicio.onrender.com/api`
- 📚 **Swagger Docs:** `https://tu-servicio.onrender.com/api-docs`
- 🏥 **Health Check:** `https://tu-servicio.onrender.com/api/health`

### Próximos pasos:

1. ✅ Configura un dominio personalizado
2. ✅ Implementa rate limiting para seguridad
3. ✅ Configura backups automáticos de la BD
4. ✅ Agrega más endpoints según necesites
5. ✅ Implementa tests automatizados

---

## 📞 Soporte

Si tienes problemas:
1. Revisa la sección de troubleshooting arriba
2. Consulta los logs de Render
3. Verifica la documentación de Render: https://render.com/docs

¡Felicidades por tu despliegue! 🚀