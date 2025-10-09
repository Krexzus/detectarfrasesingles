# ✅ Checklist: Deploy a Render

## Pre-requisitos
- [ ] Node.js instalado
- [ ] Git instalado
- [ ] Cuenta de GitHub
- [ ] Proyecto funcionando localmente en `http://localhost:3000`

---

## Paso 1: Git y GitHub
- [ ] `git init`
- [ ] `git add .`
- [ ] `git commit -m "API lista para producción"`
- [ ] Crear repositorio en GitHub: https://github.com/new
- [ ] `git remote add origin https://github.com/tu-usuario/api-noticias.git`
- [ ] `git push -u origin main`

---

## Paso 2: Base de Datos MySQL (Clever Cloud)
- [ ] Crear cuenta en https://clever-cloud.com
- [ ] Crear add-on MySQL (Plan DEV - Free)
- [ ] Guardar credenciales:
  - [ ] Host
  - [ ] Port
  - [ ] Database
  - [ ] User
  - [ ] Password

---

## Paso 3: Render
- [ ] Crear cuenta en https://render.com
- [ ] New + → Web Service
- [ ] Conectar repositorio de GitHub
- [ ] Configurar:
  - [ ] Build Command: `npm install`
  - [ ] Start Command: `npm start`
  - [ ] Plan: Free

---

## Paso 4: Variables de Entorno
Agregar en Render:
- [ ] `NODE_ENV = production`
- [ ] `PORT = 10000`
- [ ] `DB_HOST = xxxxx.mysql.clever-cloud.com`
- [ ] `DB_PORT = 3306`
- [ ] `DB_NAME = xxxxx`
- [ ] `DB_USER = xxxxx`
- [ ] `DB_PASSWORD = xxxxx`
- [ ] `JWT_SECRET = ` (generar con: `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`)
- [ ] `JWT_EXPIRES_IN = 7d`
- [ ] `CORS_ORIGIN = *`

---

## Paso 5: Deploy
- [ ] Click en "Create Web Service"
- [ ] Esperar a que diga "Your service is live" (2-5 min)
- [ ] Copiar URL: `https://tu-servicio.onrender.com`

---

## Paso 6: Crear Tablas
- [ ] Ir a Shell en Render
- [ ] Ejecutar: `npm run seed`
- [ ] Verificar que se crearon las tablas y datos

---

## Paso 7: Probar
- [ ] Abrir en navegador: `https://tu-servicio.onrender.com`
- [ ] Swagger: `https://tu-servicio.onrender.com/api-docs`
- [ ] Health: `https://tu-servicio.onrender.com/api/health`
- [ ] Login con Postman:
  - Email: `admin@noticias.com`
  - Password: `admin123`

---

## Paso 8: Configurar UptimeRobot (Opcional)
- [ ] Crear cuenta en https://uptimerobot.com
- [ ] Add New Monitor
- [ ] URL: `https://tu-servicio.onrender.com/api/health`
- [ ] Interval: Every 5 minutes

---

## 🎉 ¡Listo!

Tu API está en producción:
- 🌐 API: `https://tu-servicio.onrender.com/api`
- 📚 Docs: `https://tu-servicio.onrender.com/api-docs`

---

## Actualizar la API

```bash
git add .
git commit -m "Cambios"
git push
```

Render redesplegará automáticamente en 2-3 minutos.