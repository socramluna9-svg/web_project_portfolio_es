# Portafolio
# Portafolio Web | Marco Antonio Perez Luna

Proyecto desarrollado como parte del **Sprint 4** del programa de Desarrollo Web de **TripleTen** (`web_project_portfolio_es`). Consiste en un portafolio profesional responsivo diseñado a partir de una maqueta en Figma, enfocado en presentar perfil profesional, habilidades técnicas, proyectos destacados y medios de contacto.

## Enlace al proyecto en vivo

* **GitHub Pages:** git@github.com:socramluna9-svg/web_project_portfolio_es.git (https://socramluna9-svg.github.io/web_project_portfolio_es/)

## Características principales

* **Diseño responsivo (Adaptive & Responsive):** Adaptado para resoluciones de escritorio (`1440px`), tablet (`768px`) y dispositivos móviles (`320px`) sin desbordamientos horizontales.
* **Arquitectura modular BEM:** Organización de estilos por bloques independientes (`page`, `content`, `profile`, `skills`, `projects`, `card`, `footer`) centralizados en `pages/index.css`.
* **Maquetación moderna:** Uso combinado de **Flexbox** y **CSS Grid** para la alineación de secciones, íconos de habilidades y tarjetas de proyectos niveladas.
* **Identidad visual personalizada:** Tema oscuro (`#0b0b0d`) con iluminación ambiental radial y color de acento azul eléctrico (`#6d6dff`) aplicado de forma consistente en separadores, degradados y transiciones `hover`.
* **HTML5 semántico y optimización:** Uso de etiquetas semánticas (`main`, `section`, `article`, `footer`), atributos de accesibilidad (`aria-label`, `alt`) y hojas de estilo normalizadas con `normalize.css`.

## Tecnologías y herramientas utilizadas

* **HTML5**
* **CSS3** (Flexbox, CSS Grid, Media Queries, Variables/Transiciones)
* **Metodología BEM** (estructura de archivos y nomenclatura)
* **Figma** (interpretación de diseño y exportación de recursos SVG/PNG)
* **Git y GitHub / GitHub Pages** (control de versiones y despliegue)

## Estructura del proyecto

```text
web_project_portfolio_es/
├── blocks/
│   ├── card/
│   ├── content/
│   ├── footer/
│   ├── page/
│   ├── profile/
│   ├── projects/
│   └── skills/
├── fonts/
│   └── fonts.css
├── images/
├── pages/
│   └── index.css
├── vendor/
│   └── normalize.css
├── index.html
└── README.md

Autor
Marco Antonio Perez Luna — Desarrollador Web Frontend