<div align="center">

# Julian Castellanos · Desarrollador de software

Portafolio de desarrollo web fullstack con JavaScript, Java y C#.

[![Ver sitio](https://img.shields.io/badge/Ver_sitio-itzjulians.github.io-fde047?style=for-the-badge&labelColor=080a0b)](https://itzjulians.github.io/software-portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-iTzJulians-ffffff?style=for-the-badge&logo=github&logoColor=white&labelColor=080a0b)](https://github.com/iTzJulians)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Julian_Castellanos-0a66c2?style=for-the-badge&labelColor=080a0b)](https://www.linkedin.com/in/julian-castellanos-/)

![Página de inicio del portafolio](docs/home.jpg)

</div>

## Sobre el proyecto

Sitio personal de una sola página con estética de terminal: retrato y títulos en arte ASCII, tipografía monoespaciada y navegación entre secciones sin recargar la página.

- **Inicio:** presentación como desarrollador fullstack.
- **Proyectos:** Safety for People, un e-commerce con carrito, autenticación y panel de administración (Java, PostgreSQL), y Sailor Food, una landing page hecha en una hackatón de 8 horas.
- **Sobre mí:** perfil, experiencia y habilidades técnicas.
- **Contacto:** GitHub, LinkedIn y correo.

![Sección de proyectos](docs/projects.jpg)

> ¿Buscas mi perfil como desarrollador de videojuegos y XR? Está en [web-portfolio](https://github.com/iTzJulians/web-portfolio).

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Maquetación | HTML semántico, accesibilidad (ARIA, navegación por teclado, `prefers-reduced-motion`) |
| Estilos | [Tailwind CSS v4](https://tailwindcss.com/) con CLI |
| Interacción | JavaScript sin frameworks |
| Rendimiento | Imágenes WebP con `srcset`, fuentes precargadas, carga diferida |
| Calidad | ESLint |
| Diseño | [Figma](https://www.figma.com/design/2gTzDjVJ0WsXEwL2S9VdbD/Portfolio?node-id=0-1&t=u30NMtk07F8Kgvls-1) |
| Despliegue | GitHub Pages |

## Ejecutarlo en local

Necesitas [Node.js](https://nodejs.org/) 20 o superior.

```bash
git clone https://github.com/iTzJulians/software-portfolio.git
cd software-portfolio
npm install
npm run dev
```

`npm run dev` recompila `assets/styles.css` cada vez que cambias `src/input.css` o las clases del HTML. Para ver la página, sírvela con cualquier servidor estático (por ejemplo, la extensión Live Server de VS Code o `npx serve .`). Si abres `index.html` con doble clic, el navegador bloquea el JavaScript y los íconos.

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Compila Tailwind en modo observación |
| `npm run build` | Genera el CSS minificado para producción |
| `npm run lint` | Revisa `main.js` con ESLint |

## Estructura

```
├── index.html        Página única con las cuatro secciones
├── main.js           Navegación entre secciones, pestañas y metadatos por sección
├── src/input.css     Estilos fuente de Tailwind
├── assets/
│   ├── styles.css    CSS compilado (lo genera npm run build)
│   ├── sprite.svg    Íconos SVG
│   └── fonts/        IBM Plex Mono
└── docs/             Capturas para este README
```

## Créditos

- Tipografía [IBM Plex Mono](https://github.com/IBM/plex), licencia SIL Open Font License (ver `assets/fonts/LICENSE-IBM-Plex-Mono.txt`).
- Íconos de [Iconify](https://icon-sets.iconify.design/).
