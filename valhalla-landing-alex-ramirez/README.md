# Valhalla Landing - Alex Ramirez

Landing page informativa para **Valhalla**, un servicio enfocado en auditoría de código, detección de vulnerabilidades y acompañamiento técnico para equipos de desarrollo.

El sitio está construido únicamente con **HTML5** y **CSS3** (sin JavaScript), apoyado con la grilla/tarjetas de **Bootstrap 4.1.3** para los testimonios y la fuente **Inter** de Google Fonts.

## Características principales

- **Diseño con variables CSS (`:root`)**: paleta oscura (`#0D121C`, `#1C2333`, `#1E293B`), acentos en verde lima (`#D6F98A`), texto principal blanco, textos secundarios en `#8A93A6` y estado de error (`#FF6B6B`) para correos inválidos.
- **Componentes reutilizables**: botones e inputs estilo píldora (`999px`) y tarjetas con bordes redondeados (`24px`).
- **Maquetación con Flexbox y Responsive**: todas las secciones se adaptan a pantallas pequeñas (`<= 768px`).
- **Menú hamburguesa sin JS**: en dispositivos móviles el menú se abre y cierra únicamente con HTML y CSS (`checkbox` + `:checked`).

## Estructura de carpetas y archivos

```text
valhalla-landing-alex-ramirez/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md
```

## Orden recomendado de lectura de los archivos

1. **`README.md`**: visión general del proyecto, tecnologías usadas y estructura.
2. **`index.html`**: estructura semántica de las secciones de la página (`header`, `hero`, `About_us`, `Services`, `Preguntas`, `Testimonials` y `footer`).
3. **`css/styles.css`**: variables de diseño, componentes (`.btn-pill`, `.input-pill`, `.email-form`), distribución Flexbox de cada sección y reglas `@media` para responsive.
4. **`assets/img/`**: recursos gráficos (logotipo de Valhalla, ilustración de auditoría y fotografías de testimonios).
5. **`PROMPTS.md`**: historial de prompts e indicaciones utilizadas durante el desarrollo.

## Cómo abrir el proyecto

Abre el archivo `index.html` directamente en tu navegador web. No requiere instalación ni ejecución de scripts.
