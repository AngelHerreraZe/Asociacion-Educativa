# 🎓 Asociación Educativa — Plataforma de aprendizaje

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?logo=framer&logoColor=white)

Frontend de una plataforma educativa con contenido por secciones y control de acceso por roles. Desarrollado de forma iterativa en **sprints** (Scrum).

## ✨ Características

- **Autenticación simulada con roles**: `guest`, `student`, `moderator` y `admin`.
- **Rutas protegidas** con un componente `RequireRole` que restringe secciones según el rol.
- Secciones: Clases, Videos, Artículos, Cuestionarios, Ejercicios, Simuladores, Foros y Recursos.
- Cuestionarios y ejercicios interactivos.
- Componentes de UI reutilizables estilo **shadcn/ui** (Radix Slot + class-variance-authority).
- Animaciones con **Framer Motion** e íconos de **Lucide**.
- Diseño responsivo con **Tailwind CSS**.

## 🛠️ Stack

React · TypeScript · Vite · React Router · Tailwind CSS · Framer Motion · Lucide React

## 🗂️ Estructura

```text
src/
├── auth/         contexto de autenticación y RequireRole
├── components/   Navbar, Footer, tarjetas y componentes ui/
├── routes/       una página por sección
└── lib/          utilidades (cn)
```

## 🚀 Cómo ejecutarlo

```bash
npm install
npm run dev      # servidor de desarrollo
npm run build    # build de producción
```

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
