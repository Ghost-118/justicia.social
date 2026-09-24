# 🏛️ Justicia Social - Intranet y Portal Web (En Desarrollo)

Plataforma web e intranet en desarrollo para la organización **Justicia Social**. Este proyecto integra una interfaz publica interactiva y un backend con API REST conectado a PostgreSQL para la gestión interna de colectivos, mapas interactivos y volanteo.

> ⚠️ **Estado del proyecto:** En desarrollo activo (*Work in Progress*).

---

## 🚀 Características principales

- 🌐 **Portal Web Oficial:** Interfaz pública para difusión de causas, colectivos y mapas interactivos (`index.html`).
- 🔐 **Backend & API REST:** Servidor construido sobre **Node.js** y **Express** (`server.js` / `app.js`).
- 🗄️ **Conexión a Base de Datos:** Persistencia de datos en **PostgreSQL** mediante módulo dedicado (`db.js`).
- 🏷️ **Dominio Personalizado:** Desplegado mediante GitHub Pages apuntando a un dominio custom (`CNAME`).

---

## 🛠️ Tecnologías Utilizadas

- **Frontend:** HTML5, CSS3 (`styles.css`), JavaScript nativo (`index.html`, imágenes)
- **Backend:** Node.js, Express.js
- **Base de Datos:** PostgreSQL
- **Despliegue:** GitHub Pages + CNAME

---

## 📁 Estructura del Repositorio

```text
justicia.social/
├── CNAME           # Configuración de dominio personalizado para GitHub Pages
├── app.js          # Configuración principal de la aplicación Express
├── db.js           # Módulo de conexión a la base de datos PostgreSQL
├── index.html      # Página principal y estructura de la intranet/portal
├── logo.png        # Recursos multimedia
├── package.json    # Dependencias y scripts de Node.js
├── server.js       # Punto de entrada del servidor backend
└── styles.css      # Estilos visuales del portal
