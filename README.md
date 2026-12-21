# BMW Experience — Diseño de Interfaces Web (RA2)

Proyecto práctico de diseño y desarrollo de interfaces web que transforma un prototipo diseñado en **Figma** en una web multipágina **responsive**, **accesible** y basada en **Design Tokens**, utilizando **HTML5 semántico**, **CSS3 (Grid / Flexbox)** y **Bootstrap** de forma mínima (solo para menú móvil y formulario).

## 1. Enlaces del proyecto

- **Repositorio GitHub:** https://github.com/dereksxt/MCP-Interface-Design
- **Web publicada (GitHub Pages):** https://dereksxt.github.io/MCP-Interface-Design/
- **Prototipo en Figma:** https://www.figma.com/design/ixa7PlYPZoVzPR7U5ntvPp/BMW---DISE%C3%91O

## 2. Estructura del proyecto

```text
MCP-Interface-Design/
├── index.html          # Página principal (Home)
├── modelos.html        # Catálogo de modelos con CSS Grid auto-fit
├── detalles.html       # Ficha técnica del BMW M4 Competition
├── formulario.html     # Solicitud de prueba de conducción (Bootstrap tematizado)
├── css/
│   ├── tokens.css      # Variables CSS (colores, tipografía, espaciados, radios)
│   └── styles.css      # Layout responsive, estados, animaciones y accesibilidad
├── img/                # Imágenes del proyecto
├── docs/
│   └── captures/       # Capturas comparativas Figma vs Web
├── mcp-export/         # Exportación original generada por Figma MCP (intacta desde el commit #1)
└── README.md
```

## 3. Design Tokens (`css/tokens.css`)

Todas las propiedades de color, tipografía, espaciado y radios se han centralizado en variables CSS dentro de `:root`, sobrescribiendo también las variables principales de Bootstrap (`--bs-primary`, `--bs-body-font-family`, `--bs-body-color`, `--bs-body-bg`).

| Categoría  | Token                         | Valor                                           | Uso                                                  |
| :--------- | :---------------------------- | :---------------------------------------------- | :--------------------------------------------------- |
| Color      | `--color-primary`             | `#0066b1`                                       | Botones principales, enlaces activos y foco          |
| Color      | `--color-primary-hover`       | `#004f8a`                                       | Estado hover de botones principales                  |
| Color      | `--color-bg-dark`             | `#0f1318`                                       | Sección Hero y pie de página                         |
| Color      | `--color-bg-light`            | `#ffffff`                                       | Fondo general y tarjetas de formulario               |
| Color      | `--color-surface-card`        | `#f4f5f7`                                       | Fondo de tarjetas de modelos y sección de formulario |
| Color      | `--color-text-main`           | `#1a1a1a`                                       | Textos principales                                   |
| Color      | `--color-text-muted`          | `#5c626a`                                       | Textos secundarios y etiquetas                       |
| Color      | `--color-error`               | `#c8102e`                                       | Mensajes y bordes de error en validación             |
| Tipografía | `--font-sans`                 | `'Inter', system-ui, -apple-system, sans-serif` | Tipografía base del proyecto                         |
| Espaciado  | `--space-1` a `--space-8`     | `0.25rem` – `6rem`                              | Escala coherente de márgenes, paddings y gaps        |
| Radios     | `--radius-sm` / `--radius-md` | `0.25rem` / `0.5rem`                            | Bordes de botones, inputs y tarjetas                 |

## 4. Auditoría crítica: `mcp-export/` vs código final

La carpeta `mcp-export/` se mantiene intacta desde el primer commit como referencia. Al analizar el código generado automáticamente por el servidor **Figma MCP**, se detectaron y corrigieron los siguientes problemas:

| #   | Problema detectado en `mcp-export/`                                | Solución aplicada en el proyecto final                                                                            |
| :-- | :----------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| 1   | Uso excesivo de `<div>` genéricos sin jerarquía semántica          | Sustituidos por `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<dl>` y `<footer>`           |
| 2   | Posicionamiento rígido (`position: absolute` / anchos fijos en px) | Reemplazado por **CSS Grid** (`grid-template-areas` y `auto-fit`) y **Flexbox** mobile-first                      |
| 3   | Ausencia de variables CSS (valores repetidos a mano)               | Centralización total en `css/tokens.css` usando `var(--...)`                                                      |
| 4   | Falta de adaptación real a pantallas pequeñas (`360px`–`390px`)    | Breakpoints con `min-width` (`48rem` y `62rem`), `overflow-x: hidden` e imágenes fluidas (`max-width: 100%`)      |
| 5   | Sin estados interactivos ni foco visible de teclado                | Añadidos `:hover`, `:focus-visible`, `:active`, `:disabled`, `:invalid` y mensajes de error textuales             |
| 6   | Sin soporte para preferencia de movimiento reducido                | Añadidas transiciones suaves (`150–300 ms`), `@keyframes` escalonados y `@media (prefers-reduced-motion: reduce)` |

## 5. Responsive y Breakpoints

- **Base (`< 768px`):** Diseño mobile-first en una columna, navegación colapsable con Bootstrap y áreas táctiles mínimas de `44px` (`2.75rem`).
- **`48rem` (`768px`):** La barra de navegación se despliega horizontalmente, el banner CTA y el footer se alinean en fila, y el formulario organiza nombre y apellidos en dos columnas.
- **`62rem` (`992px`):** El Hero pasa a dos columnas asimétricas (`1fr 1.2fr`) y la página de formulario muestra la introducción a la izquierda y la tarjeta a la derecha.

## 6. Accesibilidad e interacción

- Navegación completa por teclado con anillo de foco de alto contraste (`:focus-visible`).
- Etiquetas `<label>` vinculadas a cada campo del formulario mediante `for`/`id` y mensajes de error visibles que no dependen únicamente del color.
- Atributos `alt` descriptivos en todas las imágenes y `aria-current="page"` en el enlace activo.
- Soporte para `@media (prefers-reduced-motion: reduce)`.

## 7. Capturas comparativas

Las capturas guardadas durante el proceso se encuentran en la carpeta `docs/captures/`:

- `docs/captures/figma-desktop.png`
- `docs/captures/figma-mobile.png`
- `docs/captures/web-desktop.png`
- `docs/captures/web-mobile.png`

## 8. Autocrítica y mejoras futuras

- **Qué funciona bien:** La coherencia visual mediante `tokens.css`, el paso limpio de escritorio a móvil sin desbordamientos horizontales y la separación clara entre el código generado por MCP y la implementación final.
- **Qué mejoraría con más tiempo:** Añadir validación interactiva completa con JavaScript para mostrar un resumen de confirmación al enviar el formulario, y ampliar las variantes de estado documentadas en el archivo de Figma.
