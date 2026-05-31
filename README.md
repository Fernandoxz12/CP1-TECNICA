# 🎮 GameZone 2026

Landing page de videojuegos desarrollada con **React + Vite** como proyecto universitario.

---

## 🚀 Tecnologías

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-JSX-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## 📁 Estructura

```
src/
├── App.jsx
├── main.jsx
├── index.css
└── components/
     ├── Navbar.jsx
     ├── Hero.jsx
     ├── Card.jsx
     └── Footer.jsx
```

---

## ⚙️ Instalación

```bash
# 1. Clona el repositorio
git clone https://github.com/TU_USUARIO/gamezone2026.git

# 2. Entra a la carpeta
cd gamezone2026

# 3. Instala las dependencias
npm install --registry https://registry.npmjs.org

# 4. Corre el proyecto
npm run dev
```

Abre **http://localhost:5173** en tu navegador.

> **Si aparece el error `@rollup/rollup-win32-x64-msvc`**, ejecuta esto:
> ```bash
> Remove-Item -Recurse -Force node_modules
> Remove-Item package-lock.json
> npm install --registry https://registry.npmjs.org
> ```

---

## 🧩 Componentes y eventos

| Componente | Eventos implementados |
|---|---|
| `Navbar` | Botón con `alert` dinámico |
| `Hero` | Cambia texto del botón + scroll suave |
| `Card` | Cambiar imagen · Mostrar descripción · Favorito ❤️ |
| `Footer` | Validación de correo + mensaje de éxito |

---

## 📚 Proyecto universitario — React + JavaScript
