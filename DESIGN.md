# DESIGN.md · Alberto Basalo 2027

Guía para agentes. El mapa de entrada del repo es [`llms.txt`](https://raw.githubusercontent.com/AlbertoBasalo/albertobasalo/master/llms.txt). Las decisiones cerradas de identidad viven en [`brand/BRAND_2027.md`](https://raw.githubusercontent.com/AlbertoBasalo/albertobasalo/master/brand/BRAND_2027.md). El CSS de runtime y los valores normativos viven en [`brand/tokens.css`](https://raw.githubusercontent.com/AlbertoBasalo/albertobasalo/master/brand/tokens.css).

## Overview

Este repositorio es la fuente única de verdad de la identidad visual 2027. Los sitios `albertobasalo.com`, `aicode.academy` y `aiddbot.com`, las slides de Marp y los gráficos de redes se vinculan al contenido publicado en GitHub. Los cambios de marca se hacen solo en este repo.

Fuente: `https://github.com/AlbertoBasalo/albertobasalo`  
Runtime: `https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/`

La interfaz es sobria: menos es más. Profesional, técnica y legible. El logo personal `Ab_`, tres familias tipográficas y la paleta Atlántico Eléctrico. Decora en verde, actúa en azul, resalta algo muy top en amarillo. El rojo queda para errores.

Antes de diseñar o implementar:

1. Lee `llms.txt` y este archivo completo.
2. Lee `brand/BRAND_2027.md` y `brand/tokens.css`.
3. Usa los SVG de `brand/assets/`.
4. Si un valor de este archivo y `brand/tokens.css` discrepan, corrige este archivo para que coincida con los tokens CSS y avisa. No inventes un tercer valor.

Los tokens `--ab-*` de primer nivel son el tema claro por defecto. En tema oscuro, `tokens.css` redefine esos mismos nombres.

## Cómo vincular

Los sitios de producto cargan la marca desde GitHub, a través de jsDelivr. Un cambio en `master` llega a todos los consumidores. GitHub raw sirve el CSS como `text/plain`; jsDelivr lo sirve como `text/css`.

```html
<link rel="icon" href="https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/brand/assets/mark/ab-favicon.svg" type="image/svg+xml">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/brand/tokens.css">
```

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/brand/assets/mark/ab-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/brand/assets/mark/ab-mark-light.svg">
  <img src="https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/brand/assets/mark/ab-mark-light.svg" alt="Ab_ Alberto Basalo" width="80" height="80">
</picture>
```

- El perfil de GitHub (`README.md`) usa rutas relativas: el README vive en este mismo repo.
- `tokens.css` importa `fonts/fonts.css` con ruta relativa, así que las `.woff2` se resuelven junto al CSS publicado.
- Marp y PDF pueden seguir leyendo los archivos del repo o las mismas URLs.
- No reescribas tokens, paleta ni logo en cada sitio.

## Colors

Paleta **Atlántico Eléctrico**. Uso de color (decidido 30/12/2026): **decora en verde, actúa en azul, resalta algo muy top en amarillo**. Rojo = solo errores.

Contraste WCAG AA: texto normal ≥ 4.5:1 sobre fondo. Los pares de `brand/BRAND_2027.md` ya están calculados.

| Rol | Token CSS | Claro | Oscuro | Uso |
|---|---|---|---|---|
| Fondo | `--ab-bg` | `#F8FAFC` | `#070D19` | Base |
| Superficie | `--ab-surface` | `#EDF2F7` | `#0F172A` | Tarjetas y bloques |
| Texto | `--ab-text` | `#0F172A` | `#E2E8F0` | Lectura |
| Texto apagado | `--ab-muted` | `#475569` | `#94A3B8` | Apoyo |
| Borde | `--ab-border` | `#CBD5E1` | `#1E293B` | Separación |
| Primario | `--ab-primary` | `#2563EB` | `#60A5FA` | Solo acción |
| Texto sobre primario | `--ab-on-primary` | `#FFFFFF` | `#070D19` | Badges / relleno |
| Resalte | `--ab-accent` | `#047E58` | `#34D399` | Solo decoración |
| Aviso | `--ab-warning` | `#B05109` | `#FBBF24` | Solo CTA top |
| Error | `--ab-error` | `#DC2626` | `#F87171` | Solo errores |

### Regla de uso (30/12/2026)

- **Verde (`--ab-accent`):** decora y destaca. Acentos de sección, bordes superiores de tarjeta, chips de icono, marcadores esmeralda `//`, énfasis, tintes decorativos (hero, blockquote, selección de texto). No uses azul ni ámbar para estas piezas.
- **Azul (`--ab-primary`):** solo actúa. Enlaces, botones, `role="button"` y cualquier control que pida interacción, con sus hover/focus. Nunca decorativo (ni bordes de tarjeta, ni chips, ni tintes de hero). En el anagrama, la `A` azul identifica a AIDD.
- **Ámbar (`--ab-warning`):** solo resalta algo muy top. Un CTA excepcional o un anuncio muy prominente. Como máximo uno por vista; en duda, no lo uses. No cycles de color ni decoración ordinaria en ámbar.
- Resumen: decora en verde, actúa en azul, resalta algo muy top en amarillo.
- Los CTA habituales son outline: texto y borde `--ab-primary` sobre el fondo. El par `--ab-on-primary` queda para badges y piezas rellenas, no para botones.
- Error claro `#DC2626` sobre superficie `#EDF2F7` solo llega a ≥ 3:1: válido para iconos y bordes. El texto de error va sobre el fondo.
- En CSS de producto, usa las variables `--ab-*`. No copies hex sueltos si el token existe.
- Borra el azul de Pico `#0172ad`, el violeta `#8b5cf6` y la paleta anterior (`#3B82F6`, `#22C55E`, `#8B5CF6`).

## Slogan

El slogan de marca es **Inteligencia aplicada** (decidido 30/12/2026). Sustituye “Learn to code smarter” y variantes. Úsalo tal cual, en español, sin variantes.

## Arquitectura de marca

Decisión del 31/12/2026, revisada el 02/01/2027: la marca personal pasa a `Ab_`; AIDD y Labs mantienen `A_`. Archivos en `brand/assets/mark/`:

| Marca | Uso | Símbolo | Oscuro / claro |
|---|---|---|---|
| **Alberto Basalo** | Marca personal, consultoría y formación; incluye la academia. | `Ab_`: A neutra, b azul y cursor verde | [`ab-mark-on-dark.svg`](brand/assets/mark/ab-mark-on-dark.svg) / [`ab-mark-on-light.svg`](brand/assets/mark/ab-mark-on-light.svg) |
| **AIDD** | Metodología: AIDDbook, AIDDbot, AIDDlabs. | A azul + cursor verde | [`a-mark-blue-on-dark.svg`](brand/assets/mark/a-mark-blue-on-dark.svg) / [`a-mark-blue-on-light.svg`](brand/assets/mark/a-mark-blue-on-light.svg) |
| **Alberto Basalo Labs** | Experimentos y proyectos. Discreto, secundario. | A y cursor monocromos | [`a-mark-mono-on-dark.svg`](brand/assets/mark/a-mark-mono-on-dark.svg) / [`a-mark-mono-on-light.svg`](brand/assets/mark/a-mark-mono-on-light.svg) |

El cursor `_` es siempre verde: es la firma común de las marcas. Los archivos `a-mark-neutral-*` quedan como marca personal histórica. La única excepción es la variante monocroma de Labs, que usa un solo color.

Organizaciones de GitHub, como guía: **AlbertoBasaloAcademy** → neutro (marca personal); **AIDDlabs** → azul; **AlbertoBasaloLabs** → monocromo.

Vista del conjunto: [brand-architecture.png](brand/assets/mark/brand-architecture.png).

## Typography

Tres familias, cada una con un trabajo:

- **Audiowide** (solo 400): marca, anagrama, h1, h2, botones/CTA y claims cortos tipo “Inteligencia aplicada”. Nunca en párrafos.
- **Inter** (400–700): cuerpo, h3, h4 y UI de lectura.
- **Fira Code** (400–700, ligaduras activas): código, editores, screencasts y el `_` de cursor.

Las `.woff2` viven en `brand/fonts/` y se publican con el CSS. Importa `brand/fonts/fonts.css` o `brand/tokens.css`, que ya incluye esas caras. No uses Google Fonts ni sustituyas por `Roboto` o `Anonymous Pro`.

En CSS:

- `brand/fonts/fonts.css` declara `@font-face` para Audiowide 400, Inter 400–700 y Fira Code 400–700
- `--ab-font-brand`, `--ab-font-body`, `--ab-font-code`
- `h1`, `h2`, `.ab-brand`, `.ab-claim` y los botones usan Audiowide 400
- `h1` es un poco más grande: `clamp(2.15rem, 1.7rem + 1.8vw, 2.75rem)`
- `h3` y `h4` siguen en Inter 600
- `code`, `kbd`, `pre` y `samp` usan Fira Code con `"calt" 1, "liga" 1`

## Layout

Composición clara: titular → texto de apoyo → acción principal. El espacio en blanco separa bloques antes que bordes o sombras.

- Escala de 4 px: 4 / 8 / 16 / 24 / 32 / 48.
- Ancho de lectura: `64rem`.
- Padding interno de tarjeta: 24 px.
- Ritmo vertical constante. Sin desplazamientos ad hoc.
- En rejillas de 3 o más columnas, reduce el tamaño del titular y permite el corte de palabra.

## Elevation & Depth

La jerarquía sale del contraste tonal, no de sombras pesadas. El fondo es `--ab-bg`. Las tarjetas y bloques usan `--ab-surface` y `--ab-border`. Evita glow, glassmorphism y degradados decorativos.

## Shapes

Radios de `brand/tokens.css`: 6 px (`--ab-radius-sm`), 10 px (`--ab-radius`), 16 px (`--ab-radius-lg`). Los símbolos `Ab_` y `A_` usan un rectángulo redondeado como cursor; no redibujes los trazados.

Iconos de UI, slides y gráficos: **Lucide** (lucide.dev), trazo 2 px, `currentColor`.

## Motion & Micro-interaction

Movimiento corto y funcional. Blades usa `--pico-transition: 0.2s ease-in-out`; mantén ese ritmo. La única animación en bucle permitida es el parpadeo del cursor `_` en la web interactiva, porque es la imagen de marca. Nada más se mueve por decoración. Respeta `prefers-reduced-motion`. Anima `transform` y `opacity`, no propiedades que fuercen layout.

- Los SVG oficiales de `Ab_` y `A_` son estáticos. Úsalos tal cual en PDF, Marp, GitHub, redes, favicon, impresión y `<img src="*.svg">`. El `_` queda siempre visible.
- El `_` de `BlinkCursor` parpadea como cursor de terminal, en `--ab-accent`, con `.ab-cursor` o `.blink-cursor`.
- En la web, si el sitio inlina el SVG del logo, `tokens.css` anima solo el rectángulo `.ab-cursor`. No metas la animación dentro del archivo SVG.
- Con `prefers-reduced-motion: reduce` y en `@media print`, el `_` queda visible y quieto.

Estados hover, focus-visible, active, disabled y loading deben verse. El foco usa `--ab-primary`.

## Voice & Content Strategy

- **Tono:** sobrio, preciso y cercano. Sin hipérbole, sin exclamaciones de marketing y sin relleno.
- **Idioma:** la UI pública de marca y formación va en español. Docs y código van en inglés, como en el perfil de GitHub.
- **Capitalización:** sentence case en titulares, botones y etiquetas. Los nombres propios de producto se escriben tal cual: AIDDbot, AI Code Academy.
- **Terminología:** AI-Driven Development, Human in the Loop, Rules Over Tools, Spec Driven Development. El logo personal se escribe `Ab_`; el símbolo de AIDD y Labs, `A_`.
- **Botones:** verbo + resultado (`Ver curso`, `Contactar`), nunca `OK` o `Submit`.
- **Errores:** di qué falló y el siguiente paso concreto.

## Components

Implementa con HTML semántico y Blades CSS (`@sveti/blades` 3.1.4). Carga `brand/tokens.css` justo después de Blades. Los nombres `--pico-*` de ese archivo coinciden con Blades 3.1.4.

- **CTA y `role="button"`:** outline. Fondo transparente, borde y texto `--ab-primary`, tipografía Audiowide 400, radio 10 px. Sin relleno azul.
- **Hover:** tinte suave `--ab-primary-hover-fill`, texto `--ab-text`, borde `--ab-primary`, sin relleno sólido.
- **Toggle de tema:** también sin fondo de superficie; clase `.ab-theme-toggle`.
- **Enlaces:** `--ab-primary`.
- **Tarjetas:** `--ab-surface`, borde `--ab-border`, radio 16 px. Acento superior decorativo en `--ab-accent` (verde).
- **Icon chips y tintes de hero:** `--ab-accent`.
- **Resalte / mark / `//`:** verde `--ab-accent`.
- **CTA top excepcional:** `--ab-warning` (ámbar), como máximo uno; en duda, no.
- **Errores:** `--ab-error`.
- **Inputs:** foco con primario; inválido con error; válido con accent.

Símbolos `Ab_` y `A_`:

- `Ab_` (02/01/2027) es el logo personal, incluida la academia: `A` neutra, `b` azul y cursor verde, en Audiowide pasado a trazados. Oscuro: A `#E2E8F0`, b `#60A5FA`, cursor `#34D399`. Claro: A `#0F172A`, b `#2563EB`, cursor `#047E58`. Archivos `brand/assets/mark/ab-mark-on-dark.svg` y `ab-mark-on-light.svg`; con el cuadrado redondeado de la cabecera, `ab-mark-dark.svg` y `ab-mark-light.svg`. Avatar circular: `ab-avatar-on-dark.svg`. Favicon y avatar pequeño: `ab-favicon.svg`, Ab sobre cuadrado `#070D19` con una barra verde en el borde inferior en lugar del cursor, para que se lea a 16 px. Aplicado por ahora solo en albertobasalo.com.

- `A` de Audiowide + cursor de terminal verde. Vectores puros, sin dependencia de fuentes. El rectángulo del cursor lleva `class="ab-cursor"`. El archivo oficial no incluye animación.
- `A_` con `A` azul y cursor verde = AIDD. `A_` monocromo = Alberto Basalo Labs. La `A_` neutra es la marca personal histórica. Ver [Arquitectura de marca](#arquitectura-de-marca).
- Un solo símbolo para todos los destinos; cambia solo el texto de al lado.
- Tema: `brand/assets/a-mark-dark.svg` en oscuro, `brand/assets/a-mark-light.svg` en claro.
- Favicon: `brand/assets/favicon.svg` (cambia solo con `prefers-color-scheme`). El mismo path de `A_`, escalado y centrado, con el `_` más grueso para que se lea a 16 px. Los sitios de AIDD usan `brand/assets/favicon-blue.svg`: la misma pieza con la `A` azul.
- En HTML estático o con `<img>`, usa `<picture>` y `prefers-color-scheme`. El `_` no parpadea.
- En la web interactiva, inlina el SVG para que `.ab-cursor` parpadee a 1.6 s. No recolorees el SVG a mano.

Badges de GitHub y piezas planas: azul primario `2563EB` y verde de resalte `047E58`.

Marp, PDF y piezas estáticas: usa el tema `ab` en `brand/marp/ab.css` y los SVG oficiales sin parpadeo. Ese archivo aplica estos mismos tokens y deja el `_` visible y quieto. Las slides claras son el valor por defecto; `<!-- class: invert -->` activa la paleta oscura. No inventes otra paleta para slides.

## Do's and Don'ts

- Do trata este repo como la única fuente: vincula a las URLs publicadas, no reescribas tokens en cada sitio.
- Do usa `--ab-*` en producto y `--pico-*` solo como puente hacia Blades.
- Do mantén WCAG AA y el texto de error sobre el fondo, no sobre la superficie clara.
- Do usa Audiowide en marca, h1, h2, CTA y claims cortos.
- Do usa Lucide a 2 px y `currentColor`.
- Don't introduzcas colores fuera de la paleta si un token ya resuelve el problema.
- Don't uses violeta, el azul de Pico `#0172ad` ni la paleta anterior.
- Don't pongas Audiowide en párrafos, ni Roboto, ni Anonymous Pro.
- Don't uses botones con fondo azul relleno.
- Don't redibujes `Ab_` ni `A_`. La `A` azul sola sigue siendo de AIDD; en `Ab_` el azul va en la `b`.
- Don't sobrecargues una vista con documentación interna de marca.
- Don't animes por decoración ni ignores `prefers-reduced-motion`. El parpadeo del `_` es la excepción de marca, y solo en la web interactiva.
- Don't metas animación en los SVG oficiales ni uses un fotograma a medias del parpadeo en PDF, Marp, redes o impresión.

## Agent protocol

Cuando trabajes en un sitio o pieza de Alberto Basalo:

1. Empieza por `llms.txt` y aplica esta guía antes de elegir color, tipo, icono o logo.
2. Vincula iconos, favicon, CSS y fuentes a las URLs de runtime de este repo.
3. Si falta un token, pregunta o reutiliza el más cercano. No abras una paleta nueva.
4. Si el encargo cambia la identidad, el cambio entra primero aquí y en `brand/`, y después se propaga.
5. En el perfil de GitHub (`README.md`) aplica la marca con el símbolo y los badges; deja la documentación en `brand/` y en este archivo.
