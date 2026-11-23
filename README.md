# Siete Colores — Equipo Terapéutico

Landing one-page para el equipo interdisciplinario **Siete Colores** (Burzaco, Almirante Brown).
Sitio estático, sin frameworks ni CDNs, optimizado para carga instantánea y SEO local.

## Estructura

| Archivo / Carpeta | Descripción |
| :-- | :-- |
| `index.html` | Página completa: HTML semántico, SEO Local Schema.org y JavaScript. |
| `estilos.css` | CSS de producción con tokens de diseño. |
| `assets/` | Imágenes en producción (WebP optimizado, favicons, OG image). |
| `imagenes/` | Imágenes originales y fuentes sin uso (backup y archivo de material gráfico). |
| `robots.txt` | Directivas de rastreo de motores de búsqueda. |
| `sitemap.xml` | Mapa de sitio indexable canónico. |
| `manifest.json` | Web App Manifest para instalación como PWA y Splash Screen en móviles. |
| `vercel.json` | Cabeceras de seguridad y caché inmutable de assets. |

### Assets usados por la página

| Archivo | Uso | Dimensiones |
| :-- | :-- | :-- |
| `assets/fte_hd_cartel_1600.jpg` | Fachada Sede Central (Hero LCP) | 1600 × 1025 |
| `assets/abordaje-integral.webp` | Sección Abordaje (Intervención y juego) | 600 × 400 |
| `assets/instalacion-sala-sensorial_7c.webp` | Sección Abordaje (Sala sensorial con mural Siete Colores) | 600 × 424 |
| `assets/instalacion-sala-sensorial.webp` | Galería de Instalaciones (Sala de T.O. e Integración Sensorial) | 600 × 800 |
| `assets/instalacion-recepcion.webp` | Galería de Instalaciones (Sala de espera y recepción de familias) | 800 × 600 |
| `assets/instalacion-sala-psicomotricidad.webp` | Galería de Instalaciones (Sala de psicomotricidad y motriz) | 450 × 600 |
| `assets/instalacion-consultorio-psicopedagogia.webp` | Galería de Instalaciones (Consultorio de psicopedagogía) | 600 × 800 |
| `assets/instalacion-consultorio-clinico.webp` | Galería de Instalaciones (Consultorio terapéutico individual) | 800 × 600 |
| `assets/servicio-*.webp` | Fotos de las 8 especialidades terapéuticas | 600–700 × ~400 |
| `assets/adriana-rotela.webp` | Ficha Lic. Adriana Rotela (Directora) | 400 × 400 |
| `assets/monica-belottini.webp` | Ficha Lic. Mónica Belottini (Terapia Ocupacional) | 400 × 400 |
| `assets/jimena-delmoral.webp` | Ficha Lic. Jimena Delmoral (Psicología UBA) | 400 × 400 |
| `assets/mariaeugenia-martin.webp` | Ficha Lic. María Eugenia Martín (Psicopedagogía) | 400 × 400 |
| `assets/isotipo.webp` | Logo del header en móvil y favicon webp | 120 × 91 |
| `assets/logo-horizontal.webp` | Logo del header en desktop y hero | 768 × 191 |
| `assets/apple-touch-icon.png` | Icono app PWA y favicon png | 323 × 246 |
| `assets/og-image.jpg` | Open Graph / JSON-LD / WhatsApp preview | 1200 × 630 |

## Imágenes provisorias

> **Importante:** las fotos actuales de `assets/` son **provisorias**. Se usan imágenes de stock
> y las fotos originales del equipo mientras el cliente envía el material definitivo.

Cuando lleguen las fotos finales:

1. Guardarlas en `assets/` con el **mismo nombre de archivo** (recomendado WebP, ancho ≤ 1200 px).
2. Mantener las proporciones o actualizar `width`/`height` en `index.html` para evitar CLS.
3. Regenerar `assets/og-image.jpg` a 1200 × 630.

Los logos están en WebP con transparencia porque no se dispone de vectoriales (SVG). Si el
cliente entrega el logo en SVG, reemplazar `isotipo.webp` y `logo-horizontal.webp` por el SVG
y actualizar las rutas en el `<head>` y en el sprite.

## Cómo editar los estilos

`estilos.css` se genera con Tailwind CSS a partir del contenido de `index.html`.
Si se agregan clases nuevas:

```bash
npx tailwindcss -c tailwind.config.js -i input.css -o estilos.css --minify
```

Los tokens de color (`brand-*`), tipografías del sistema, iconos SVG, `safe-area` y
`prefers-reduced-motion` viven en `input.css`.

## Cómo publicar

Es un sitio estático: basta con servir la carpeta.

- **Vercel / Netlify / GitHub Pages:** subir `index.html`, `estilos.css` y `assets/`.
- **Local:** cualquier servidor estático (por ejemplo `npx serve .`).
- No requiere build en producción ni variables de entorno.

## Checklist rápido

- [x] Zero-CDN: sin Tailwind CDN, FontAwesome ni Google Fonts.
- [x] Todas las imágenes locales, con `width`/`height` y `loading="lazy"` (salvo el hero).
- [x] Iconos como sprite SVG inline (`currentColor`, sin librería externa).
- [x] WhatsApp contextual por profesional y por sección.
- [x] FAQ con `aria-expanded` / `aria-controls`.
- [x] Formulario abre WhatsApp en el mismo gesto del usuario.
- [x] Navegación inferior con `safe-area` para iPhone con notch.
- [x] JSON-LD `MedicalClinic` + Open Graph con imagen local.
