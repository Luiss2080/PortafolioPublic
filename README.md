<div align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Logo del portafolio" />
  <h1>Portafolio Interactivo</h1>
  <p><b>Plantilla de portafolio personal de una sola página en React, lista para adaptar: presentación, conocimientos, casos, competencias, servicios, trayectoria, credenciales y sobre mí.</b></p>
  <img src="https://img.shields.io/badge/estado-funcional%20(en%20mejora)-0891b2?style=for-the-badge" alt="Estado: funcional, en mejora" />
  <img src="https://img.shields.io/badge/React-18-61dafb?style=for-the-badge&logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5-646cff?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Tailwind-3.4-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind 3" />
  <img src="https://img.shields.io/badge/deploy-GitHub%20Pages-222?style=for-the-badge&logo=github" alt="Deploy en GitHub Pages" />
  <img src="https://img.shields.io/badge/tests-ninguno-lightgrey?style=for-the-badge" alt="Sin tests" />
  <img src="https://img.shields.io/badge/licencia-MIT-blue?style=flat-square" alt="Licencia MIT" />
  <img src="https://img.shields.io/github/last-commit/Luiss2080/PortafolioPublic?style=flat-square" alt="Último commit" />
  <img src="https://img.shields.io/badge/PRs-bienvenidos-brightgreen?style=flat-square" alt="PRs bienvenidos" />
  <p>
    <a href="#-inicio-rápido">Inicio rápido</a> ·
    <a href="#-características">Características</a> ·
    <a href="#-arquitectura">Arquitectura</a> ·
    <a href="#-pruebas">Pruebas</a> ·
    <a href="#-lo-que-todavía-no-existe">Limitaciones</a>
  </p>
</div>

> ✏️ **Es una plantilla de ejemplo.** El nombre, los textos, la foto y los casos que trae son una muestra: cámbialos por los tuyos antes de publicar tu versión (ver [Cómo adaptarla](#-cómo-adaptarla)).

Sitio estático (SPA) construido con React, Vite y Tailwind. Toda la información está escrita directamente en los componentes: **no hay backend, base de datos ni CMS**. El «asistente IA» del sitio es un conjunto de respuestas predefinidas, no un modelo de lenguaje.

## 🎬 Vista rápida

🔗 [Ver el ejemplo en línea](https://luiss2080.github.io/PortafolioPublic/)

| **Competencias** | **Servicios** |
|:---:|:---:|
| <img src="docs/screenshots/web-competencias.jpg" width="420" alt="Sección de competencias en cuatro tarjetas" /> | <img src="docs/screenshots/web-servicios.jpg" width="420" alt="Sección de servicios con cuatro tarjetas" /> |

Recorrido de la página:

```text
Navbar
  └─ CommercialHero ........... presentación y llamadas a la acción
  └─ TechCarousel ............. conocimientos
  └─ CommercialProjects ....... casos con filtro por categoría
  └─ ProfessionalSkills ....... competencias
  └─ BusinessSolutions ........ servicios
  └─ ProfessionalTrajectory ... trayectoria
  └─ Certificates ............. credenciales
  └─ ExecutiveProfile ......... sobre mí
Footer · Widgets flotantes: WhatsApp y chat con respuestas predefinidas
```

## ✏️ Cómo adaptarla

1. Haz un fork o copia del repositorio.
2. Cambia los textos en los componentes de `src/components/` de la lista anterior.
3. Reemplaza la foto y las imágenes de `public/img/`.
4. Pon tus datos de contacto en `CommercialHero`, `BusinessSolutions`, `CommercialProjects`, `Navbar`, `FloatingWidgets` y `Footer`.
5. Si cambias el nombre del repositorio, actualiza `base` en `vite.config.js`.
6. Quita `pdf/CurriculumLuis.pdf` o reemplázalo por tu currículum.

## ✨ Características

| Característica | Detalle |
|---|---|
| Secciones | 8 componentes de sección en `src/components/` orquestados desde `src/App.jsx` |
| Animaciones | `framer-motion`, tarjetas con inclinación (`react-parallax-tilt`) y fondo de partículas (`@tsparticles`) |
| Tema | Interruptor claro/oscuro en la barra de navegación (estado local del componente `Navbar`) |
| Casos | Tarjetas con filtro por categoría (`CommercialProjects`) |
| Widgets flotantes | Botón de WhatsApp y chat con reglas por palabras clave (sin llamadas a ninguna API) |
| Despliegue | Workflow de GitHub Actions que compila y publica en GitHub Pages en cada push a `main` |

## 🏗️ Arquitectura

```mermaid
flowchart TD
    M["main.jsx"] --> A["App.jsx"]
    A --> N["Navbar"]
    A --> F["FloatingWidgets"]
    A --> H["CommercialHero"]
    A --> T["TechCarousel"]
    A --> P["CommercialProjects"]
    A --> S["ProfessionalSkills"]
    A --> SV["BusinessSolutions"]
    A --> E["ProfessionalTrajectory"]
    A --> C["Certificates"]
    A --> AB["ExecutiveProfile"]
    A --> FO["Footer"]
    H -.-> PB["ParticlesBackground"]
```

<details>
<summary>Estructura de carpetas</summary>

```text
.github/workflows/deploy.yml   # build + publicación en GitHub Pages
src/
  App.jsx, main.jsx, index.css
  components/                  # CommercialHero, CommercialProjects, ProfessionalSkills, ...
  public/img/                  # imágenes usadas por los componentes
pdf/                           # currículum en PDF
vite.config.js                 # base '/PortafolioPublic/' para GitHub Pages
tailwind.config.js             # paleta neón (cyan-glow, deep-black, ...)
```

</details>

## 🚀 Inicio rápido

| Requisito | Versión |
|---|---|
| Node.js | 20 en CI (probado también con Node 24) |
| npm | el incluido con Node |

```bash
npm install
npm run dev        # servidor de desarrollo (Vite); abre http://localhost:5173/PortafolioPublic/
npm run build      # genera dist/ (verificado: compila correctamente)
npm run preview    # sirve el build
```

La ruta base es `/PortafolioPublic/` (configurada en `vite.config.js` para GitHub Pages), así que en local la URL incluye ese prefijo.

## 🧪 Pruebas

No hay tests automatizados. El script `npm run lint` existe en `package.json`, pero el proyecto no declara ESLint ni tiene configuración, por lo que hoy no es utilizable. La única verificación automática es que `npm run build` compile en el workflow de despliegue.

## 🔒 Seguridad

Al ser un sitio estático no maneja secretos ni sesiones. Aviso de privacidad: el nombre, contacto y respuestas del asistente están escritos en el código fuente y quedan públicos al desplegar.

## 🚧 Lo que todavía no existe

- **Todo el contenido es de ejemplo**: textos, casos, cifras y foto están escritos en los componentes; no representan resultados verificados.
- **El asistente IA no usa IA**: responde por coincidencia de palabras clave.
- Sin ESLint configurado, sin tests, sin formulario de contacto funcional.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Leé la [guía de contribución](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un PR. Para bugs o ideas usá las [plantillas de issues](../../issues/new/choose); los problemas de seguridad se reportan según la [política de seguridad](SECURITY.md). ¿Dudas? Mirá [SUPPORT.md](SUPPORT.md). Los cambios por versión están en el [CHANGELOG](CHANGELOG.md).

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Ver [LICENSE](LICENSE).

<div align="center"><sub>Hecho por Luiss2080 · React + Vite + Tailwind</sub></div>
