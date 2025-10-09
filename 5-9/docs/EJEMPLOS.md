# 🎯 Ejemplos Prácticos de Uso

Esta guía muestra ejemplos reales de cómo usar la API para casos comunes.

---

## 📚 Caso 1: Sistema de Blog de Noticias

### Escenario Completo

Vamos a crear un blog de noticias desde cero.

#### Paso 1: Preparar Datos Básicos

**1.1 Crear Estados** (Ejecutar SQL en phpMyAdmin)

```sql
INSERT INTO estados (nombre, descripcion, color, createdAt, updatedAt) VALUES
('Activo', 'Usuario activo', '#28a745', NOW(), NOW()),
('Inactivo', 'Usuario inactivo', '#dc3545', NOW(), NOW()),
('Borrador', 'Noticia en borrador', '#6c757d', NOW(), NOW()),
('Publicado', 'Noticia publicada', '#007bff', NOW(), NOW());
```

**1.2 Crear Perfiles** (SQL)

```sql
INSERT INTO perfiles (nombre, descripcion, nivel_permiso, createdAt, updatedAt) VALUES
('Administrador', 'Control total', 5, NOW(), NOW()),
('Editor', 'Puede editar contenido', 4, NOW(), NOW()),
('Autor', 'Puede crear contenido', 3, NOW(), NOW()),
('Usuario', 'Puede leer', 1, NOW(), NOW());
```

**1.3 Crear Categorías** (SQL)

```sql
INSERT INTO categorias (nombre, descripcion, slug, icono, color, createdAt, updatedAt) VALUES
('Tecnología', 'Noticias tech', 'tecnologia', '💻', '#007bff', NOW(), NOW()),
('Deportes', 'Noticias deportivas', 'deportes', '⚽', '#28a745', NOW(), NOW());
```

---

#### Paso 2: Registrar Administrador

**Postman: POST** `http://localhost:3000/api/auth/register`

```json
{
  "nombre": "Admin Principal",
  "email": "admin@blog.com",
  "password": "admin123",
  "id_perfil": 1,
  "id_estado": 1
}
```

**Respuesta:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "data": { ... }
}
```

✅ **Guarda el token!**

---

#### Paso 3: Registrar Autores

**Postman: POST** `http://localhost:3000/api/usuarios`  
**Header:** `Authorization: Bearer TOKEN_ADMIN`

**Autor 1:**
```json
{
  "nombre": "María García",
  "email": "maria@blog.com",
  "password": "maria123",
  "id_perfil": 3,
  "id_estado": 1
}
```

**Autor 2:**
```json
{
  "nombre": "Carlos López",
  "email": "carlos@blog.com",
  "password": "carlos123",
  "id_perfil": 3,
  "id_estado": 1
}
```

---

#### Paso 4: Login como Autor

**POST** `http://localhost:3000/api/auth/login`

```json
{
  "email": "maria@blog.com",
  "password": "maria123"
}
```

✅ **Guarda el token de María**

---

#### Paso 5: Crear Noticias

**POST** `http://localhost:3000/api/noticias`  
**Header:** `Authorization: Bearer TOKEN_MARIA`

**Noticia 1 (Borrador):**
```json
{
  "titulo": "Nueva actualización de Windows 11 trae mejoras importantes",
  "resumen": "Microsoft lanza actualización con correcciones y nuevas funciones",
  "contenido": "Microsoft ha anunciado hoy el lanzamiento de una nueva actualización para Windows 11 que incluye importantes mejoras de rendimiento, correcciones de seguridad y nuevas funcionalidades para la barra de tareas. Esta actualización, identificada como KB5034765, está disponible para todos los usuarios de Windows 11 a través de Windows Update. Entre las mejoras más destacadas se encuentra...",
  "imagen": "https://picsum.photos/800/600?random=1",
  "id_categoria": 1,
  "id_estado": 3
}
```

**Noticia 2 (Publicada):**
```json
{
  "titulo": "Barcelona gana la Champions League en emocionante final",
  "resumen": "El equipo culé se corona campeón tras vencer 2-1 en la final",
  "contenido": "En un partido épico disputado en el estadio de Wembley, el FC Barcelona se proclamó campeón de la UEFA Champions League 2024 tras derrotar por 2-1 al Manchester City en una final que mantuvo a los aficionados al borde de sus asientos hasta el último minuto. Los goles del Barcelona fueron anotados por...",
  "imagen": "https://picsum.photos/800/600?random=2",
  "id_categoria": 2,
  "id_estado": 4
}
```

---

#### Paso 6: Listar Noticias Públicas

**GET** `http://localhost:3000/api/noticias?estado=4`

Muestra solo noticias publicadas.

---

#### Paso 7: Ver Mis Noticias

**GET** `http://localhost:3000/api/noticias/usuario/mis-noticias`  
**Header:** `Authorization: Bearer TOKEN_MARIA`

Muestra todas las noticias de María (publicadas y borradores).

---

#### Paso 8: Actualizar Noticia

**PUT** `http://localhost:3000/api/noticias/1`  
**Header:** `Authorization: Bearer TOKEN_MARIA`

```json
{
  "id_estado": 4
}
```

Publica la noticia que estaba en borrador.

---

## 📚 Caso 2: Portal de Noticias Multi-Categoría

### Crear Portal Completo

#### 1. Crear Categorías Detalladas

**POST** `http://localhost:3000/api/categorias`  
**Header:** `Authorization: Bearer TOKEN_ADMIN`

```json
[
  {
    "nombre": "Política",
    "descripcion": "Noticias políticas nacionales e internacionales",
    "icono": "🏛️",
    "color": "#dc3545"
  },
  {
    "nombre": "Economía",
    "descripcion": "Finanzas, bolsa y economía mundial",
    "icono": "💰",
    "color": "#ffc107"
  },
  {
    "nombre": "Cultura",
    "descripcion": "Arte, cine, música y literatura",
    "icono": "🎨",
    "color": "#6610f2"
  },
  {
    "nombre": "Ciencia",
    "descripcion": "Descubrimientos científicos y tecnológicos",
    "icono": "🔬",
    "color": "#17a2b8"
  }
]
```

(Enviar cada una por separado)

---

#### 2. Crear Noticias Variadas

**Noticia Económica:**
```json
{
  "titulo": "El precio del petróleo alcanza máximos históricos tras conflicto en Oriente Medio",
  "resumen": "Los mercados reaccionan con volatilidad ante la escalada de tensiones",
  "contenido": "Los precios del crudo Brent superaron hoy la barrera de los $120 por barril, alcanzando niveles no vistos desde hace más de una década. Esta escalada se produce en un contexto de creciente incertidumbre geopolítica en Oriente Medio, donde las tensiones entre diferentes actores regionales han intensificado los temores sobre posibles interrupciones en el suministro global de petróleo...",
  "imagen": "https://picsum.photos/800/600?random=3",
  "id_categoria": 5,
  "id_estado": 4
}
```

**Noticia Cultural:**
```json
{
  "titulo": "Museo del Prado inaugura exposición sobre los maestros del Renacimiento",
  "resumen": "La muestra reúne obras nunca antes expuestas en España",
  "contenido": "El Museo Nacional del Prado ha inaugurado hoy una ambiciosa exposición temporal titulada 'Maestros del Renacimiento: De Florencia a Roma', que permanecerá abierta al público hasta el próximo mes de septiembre. La muestra, fruto de más de tres años de preparación y negociaciones con museos internacionales, reúne más de 80 obras de artistas como Leonardo da Vinci, Miguel Ángel y Rafael...",
  "imagen": "https://picsum.photos/800/600?random=4",
  "id_categoria": 8,
  "id_estado": 4
}
```

---

#### 3. Filtrar Noticias

**Por categoría:**
```
GET http://localhost:3000/api/noticias?categoria=5
```

**Búsqueda de texto:**
```
GET http://localhost:3000/api/noticias?buscar=petróleo
```

**Combinado:**
```
GET http://localhost:3000/api/noticias?categoria=1&estado=4&limite=5
```

---

## 📚 Caso 3: Sistema de Gestión de Autores

### Control de Permisos

#### Escenario: Editor revisa artículos

**1. Login como Editor**

```json
{
  "email": "editor@blog.com",
  "password": "editor123"
}
```

**2. Ver todas las noticias pendientes**

```
GET http://localhost:3000/api/noticias?estado=3
```

**3. Aprobar una noticia (cambiar a publicado)**

```
PUT http://localhost:3000/api/noticias/5
```
```json
{
  "id_estado": 4
}
```

**4. Rechazar una noticia (agregar comentario)**

En una implementación real, podrías agregar un campo `comentarios_editor`:

```json
{
  "id_estado": 2,
  "comentarios_editor": "Por favor, revisa la ortografía y agrega fuentes"
}
```

---

## 📚 Caso 4: Analytics y Estadísticas

### Consultas Avanzadas

#### 1. Noticias más populares

**Query SQL en phpMyAdmin:**

```sql
SELECT 
    n.id,
    n.titulo,
    n.vistas,
    c.nombre AS categoria,
    u.nombre AS autor
FROM noticias n
INNER JOIN categorias c ON n.id_categoria = c.id
INNER JOIN usuarios u ON n.id_usuario = u.id
WHERE n.id_estado = 4
ORDER BY n.vistas DESC
LIMIT 10;
```

#### 2. Productividad por autor

```sql
SELECT 
    u.nombre AS autor,
    COUNT(n.id) AS total_noticias,
    SUM(n.vistas) AS total_vistas,
    AVG(n.vistas) AS promedio_vistas
FROM usuarios u
LEFT JOIN noticias n ON u.id = n.id_usuario
GROUP BY u.id, u.nombre
ORDER BY total_noticias DESC;
```

#### 3. Noticias por categoría

```sql
SELECT 
    c.nombre AS categoria,
    COUNT(n.id) AS total_noticias,
    SUM(n.vistas) AS total_vistas
FROM categorias c
LEFT JOIN noticias n ON c.id = n.id_categoria
WHERE n.id_estado = 4
GROUP BY c.id, c.nombre
ORDER BY total_noticias DESC;
```

---

## 📚 Caso 5: Integración con Frontend

### Ejemplos de Fetch en JavaScript

#### 1. Login y guardar token

```javascript
async function login(email, password) {
  try {
    const response = await fetch('http://localhost:3000/api/auth/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ email, password })
    });
    
    const data = await response.json();
    
    if (data.success) {
      // Guardar token en localStorage
      localStorage.setItem('token', data.token);
      localStorage.setItem('usuario', JSON.stringify(data.data));
      return data;
    }
  } catch (error) {
    console.error('Error en login:', error);
  }
}
```

#### 2. Obtener noticias

```javascript
async function obtenerNoticias(categoria = null) {
  try {
    let url = 'http://localhost:3000/api/noticias?estado=4';
    if (categoria) url += `&categoria=${categoria}`;
    
    const response = await fetch(url);
    const data = await response.json();
    
    return data.data;
  } catch (error) {
    console.error('Error:', error);
  }
}
```

#### 3. Crear noticia (con autenticación)

```javascript
async function crearNoticia(noticiaData) {
  const token = localStorage.getItem('token');
  
  try {
    const response = await fetch('http://localhost:3000/api/noticias', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
      },
      body: JSON.stringify(noticiaData)
    });
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error:', error);
  }
}
```

#### 4. Ejemplo de componente React

```jsx
import React, { useState, useEffect } from 'react';

function ListaNoticias() {
  const [noticias, setNoticias] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    const fetchNoticias = async () => {
      try {
        const response = await fetch('http://localhost:3000/api/noticias?estado=4');
        const data = await response.json();
        setNoticias(data.data);
      } catch (error) {
        console.error('Error:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchNoticias();
  }, []);
  
  if (loading) return <div>Cargando...</div>;
  
  return (
    <div className="noticias-grid">
      {noticias.map(noticia => (
        <div key={noticia.id} className="noticia-card">
          <img src={noticia.imagen} alt={noticia.titulo} />
          <h3>{noticia.titulo}</h3>
          <p>{noticia.resumen}</p>
          <div className="meta">
            <span>{noticia.autor.nombre}</span>
            <span>{noticia.categoria.nombre}</span>
            <span>👁️ {noticia.vistas}</span>
          </div>
        </div>
      ))}
    </div>
  );
}
```

---

## 📚 Caso 6: Implementar Búsqueda Avanzada

### Endpoint personalizado

Agrega esto a `noticiaController.js`:

```javascript
const busquedaAvanzada = async (req, res, next) => {
  try {
    const { 
      texto, 
      categoria, 
      autor, 
      fechaDesde, 
      fechaHasta,
      ordenarPor = 'fecha',
      orden = 'DESC'
    } = req.query;
    
    const where = { id_estado: 4 }; // Solo publicadas
    
    // Búsqueda de texto
    if (texto) {
      where[Op.or] = [
        { titulo: { [Op.like]: `%${texto}%` } },
        { contenido: { [Op.like]: `%${texto}%` } }
      ];
    }
    
    // Filtrar por categoría
    if (categoria) where.id_categoria = categoria;
    
    // Filtrar por autor
    if (autor) where.id_usuario = autor;
    
    // Filtrar por rango de fechas
    if (fechaDesde || fechaHasta) {
      where.fecha_publicacion = {};
      if (fechaDesde) where.fecha_publicacion[Op.gte] = new Date(fechaDesde);
      if (fechaHasta) where.fecha_publicacion[Op.lte] = new Date(fechaHasta);
    }
    
    // Definir ordenamiento
    let orderBy;
    switch(ordenarPor) {
      case 'vistas':
        orderBy = [['vistas', orden]];
        break;
      case 'titulo':
        orderBy = [['titulo', orden]];
        break;
      default:
        orderBy = [['fecha_publicacion', orden]];
    }
    
    const noticias = await Noticia.findAll({
      where,
      include: [
        { model: Usuario, as: 'autor', attributes: ['id', 'nombre'] },
        { model: Categoria, as: 'categoria' }
      ],
      order: orderBy,
      limit: 20
    });
    
    res.json({
      success: true,
      count: noticias.length,
      data: noticias
    });
  } catch (error) {
    next(error);
  }
};
```

**Uso:**
```
GET http://localhost:3000/api/noticias/buscar?texto=tecnología&ordenarPor=vistas&orden=DESC
```

---

## 💡 Tips y Trucos

### 1. Renovar Token Automáticamente

```javascript
// En el frontend
function verificarToken() {
  const token = localStorage.getItem('token');
  if (!token) return false;
  
  // Decodificar token (necesitas jwt-decode)
  const decoded = jwt_decode(token);
  const ahora = Date.now() / 1000;
  
  // Si expira en menos de 1 hora, renovar
  if (decoded.exp - ahora < 3600) {
    renovarToken();
  }
  
  return true;
}
```

### 2. Cachear Categorías

```javascript
// Las categorías no cambian mucho, cachearlas
let categoriasCache = null;

async function obtenerCategorias() {
  if (categoriasCache) return categoriasCache;
  
  const response = await fetch('http://localhost:3000/api/categorias');
  const data = await response.json();
  
  categoriasCache = data.data;
  
  // Invalidar caché después de 1 hora
  setTimeout(() => { categoriasCache = null; }, 3600000);
  
  return categoriasCache;
}
```

### 3. Paginación en Frontend

```javascript
function Paginador({ paginaActual, totalPaginas, cambiarPagina }) {
  return (
    <div className="paginador">
      <button 
        disabled={paginaActual === 1}
        onClick={() => cambiarPagina(paginaActual - 1)}
      >
        ← Anterior
      </button>
      
      <span>Página {paginaActual} de {totalPaginas}</span>
      
      <button 
        disabled={paginaActual === totalPaginas}
        onClick={() => cambiarPagina(paginaActual + 1)}
      >
        Siguiente →
      </button>
    </div>
  );
}
```

---

## 🎉 Conclusión

Estos ejemplos cubren los casos de uso más comunes. Puedes combinarlos y adaptarlos a tus necesidades específicas.

**Próximos pasos sugeridos:**
1. Implementar sistema de comentarios
2. Agregar likes/reacciones a noticias
3. Crear panel de administración
4. Implementar notificaciones
5. Agregar sistema de etiquetas (tags)

**¡Experimenta y diviértete construyendo! 🚀**
