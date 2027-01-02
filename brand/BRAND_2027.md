# Identidad visual 2027 · Alberto Basalo

Decisiones cerradas. Este repo es la fuente única: el resto de sitios se vincula al contenido publicado en GitHub.

## Slogan

**Inteligencia aplicada** (decidido 30/12/2026). Sustituye “Learn to code smarter” y variantes. Español, sin variantes.

## Tipografía

| Uso | Fuente |
|---|---|
| Marca, anagrama, h1, h2, CTA y claims cortos | **Audiowide** (solo 400) |
| Cuerpo, h3, h4 y UI de lectura | **Inter** (400–700) |
| Código, editores, screencasts | **Fira Code** (400–700, ligaduras activas) |

- Las `.woff2` viven en `fonts/` y se declaran en `fonts/fonts.css`. Los sitios las cargan desde las URLs de GitHub de este repo.
- Eliminar `Roboto` y `Anonymous Pro`. Audiowide nunca en párrafos. h1 un poco más grande.
- CTA y `role="button"`: outline, sin fondo azul relleno. Hover: tinte suave del primario y texto `--ab-text`.

## Paleta · Atlántico Eléctrico

Uso de color (decidido 30/12/2026): **decora en verde, actúa en azul, resalta algo muy top en amarillo**. Rojo = solo errores.

| Rol | Token | Uso |
|---|---|---|
| Primario `--ab-primary` | Azul | Acción: enlaces, botones y controles interactivos (hover/focus). En el anagrama, la `A` azul identifica a AIDD y la `b` azul forma parte del logo personal `Ab_`. |
| Resalte `--ab-accent` | Verde | Solo decoración: acentos de sección, bordes de tarjeta, chips de icono, `//`, tintes, énfasis. |
| Aviso `--ab-warning` | Ámbar | Solo un CTA o anuncio excepcional (máximo uno; en duda, no). |
| Error `--ab-error` | Rojo | Solo errores. |

Contraste WCAG calculado: sobre fondo / sobre superficie.

| Rol | Token | Oscuro | Contraste | Claro | Contraste |
|---|---|---|---|---|---|
| Fondo | `--ab-bg` | `#070D19` | — | `#F8FAFC` | — |
| Superficie | `--ab-surface` | `#0F172A` | — | `#EDF2F7` | — |
| Texto | `--ab-text` | `#E2E8F0` | 15.76:1 / 14.48:1 | `#0F172A` | 17.06:1 / 15.85:1 |
| Texto apagado | `--ab-muted` | `#94A3B8` | 7.58:1 / 6.96:1 | `#475569` | 7.24:1 / 6.73:1 |
| Borde | `--ab-border` | `#1E293B` | — | `#CBD5E1` | — |
| Primario (acción) | `--ab-primary` | `#60A5FA` | 7.64:1 / 7.02:1 | `#2563EB` | 4.94:1 / 4.59:1 |
| Resalte (decoración) | `--ab-accent` | `#34D399` | 10.11:1 / 9.29:1 | `#047E58` | 4.86:1 / 4.51:1 |
| Aviso (CTA top) | `--ab-warning` | `#FBBF24` | 11.64:1 / 10.69:1 | `#B05109` | 4.98:1 / 4.63:1 |
| Error | `--ab-error` | `#F87171` | 7.03:1 / 6.45:1 | `#DC2626` | 4.62:1 / 4.29:1 |

Los CTA habituales son outline: texto `--ab-primary` sobre el fondo. `--ab-on-primary` queda para badges. Contraste de botón relleno, si se usa en una pieza plana: oscuro `#070D19` sobre `#60A5FA` = 7.64:1 · claro `#FFFFFF` sobre `#2563EB` = 5.17:1.
Todo supera WCAG AA (≥ 4.5:1) sobre el fondo. Única excepción sobre superficie: error claro #DC2626 sobre #EDF2F7 (≥ 3:1, válido para iconos y bordes; en texto de error usar el fondo).
No cycles de primario/ámbar en bordes o chips: la decoración es verde.

## Logo personal `Ab_` y símbolo `A_`

- `A` de Audiowide + cursor de terminal verde con esquinas redondeadas (y de paso, casi una L de ALberto). No redibujar el path.
- Los archivos oficiales son estáticos: el `_` queda siempre visible. Úsalos en PDF, Marp, GitHub, redes, favicon, impresión y cualquier `<img src="*.svg">`.
- El parpadeo es solo interactivo: `BlinkCursor` y el logo inlined en HTML, vía `tokens.css`. En impresión y `prefers-reduced-motion` el `_` queda visible y quieto.
- Desde el 02/01/2027 el logo personal, incluida la academia, es `Ab_`: `A` neutra, `b` azul y cursor `_` verde. Oscuro: A `#E2E8F0`, b `#60A5FA`, cursor `#34D399`. Claro: A `#0F172A`, b `#2563EB`, cursor `#047E58`. Favicon: Ab sobre cuadrado `#070D19` con barra verde en el borde inferior (`brand/assets/mark/ab-favicon.svg`).
- `A` azul + cursor verde = AIDD. `A` monocroma = Alberto Basalo Labs. La `A_` neutra queda como marca personal histórica.
- Por ahora `Ab_` se aplica solo en albertobasalo.com. aiddbot.com, las organizaciones de GitHub y las redes se revisarán más adelante.
- Archivos: `a-mark-dark.svg`, `a-mark-light.svg`, `a-mark-avatar-dark.svg`, `favicon.svg` y `favicon-blue.svg`, este para AIDD (los dos cambian solos con `prefers-color-scheme`). El favicon usa el mismo path, más grande y centrado, con el `_` más grueso. Vectores puros, sin dependencia de fuentes.
- Iconos de UI, slides y gráficos: **Lucide** (lucide.dev), trazo 2 px, `currentColor`.

## Arquitectura de marca

Decisión del 31/12/2026, revisada el 02/01/2027: la marca personal pasa a `Ab_`; AIDD y Labs mantienen `A_`. Archivos en `brand/assets/mark/`:

| Marca | Uso | Símbolo | Oscuro / claro |
|---|---|---|---|
| **Alberto Basalo** | Marca personal, consultoría y formación; incluye la academia. | `Ab_`: A neutra, b azul y cursor verde | [`ab-mark-on-dark.svg`](../brand/assets/mark/ab-mark-on-dark.svg) / [`ab-mark-on-light.svg`](../brand/assets/mark/ab-mark-on-light.svg) |
| **AIDD** | Metodología: AIDDbook, AIDDbot, AIDDlabs. | A azul + cursor verde | [`a-mark-blue-on-dark.svg`](../brand/assets/mark/a-mark-blue-on-dark.svg) / [`a-mark-blue-on-light.svg`](../brand/assets/mark/a-mark-blue-on-light.svg) |
| **Alberto Basalo Labs** | Experimentos y proyectos. Discreto, secundario. | A y cursor monocromos | [`a-mark-mono-on-dark.svg`](../brand/assets/mark/a-mark-mono-on-dark.svg) / [`a-mark-mono-on-light.svg`](../brand/assets/mark/a-mark-mono-on-light.svg) |

El cursor `_` es siempre verde: es la firma común de las marcas. La única excepción es la variante monocroma de Labs, que usa un solo color.

Organizaciones de GitHub, como guía: **AlbertoBasaloAcademy** → neutro (marca personal); **AIDDlabs** → azul; **AlbertoBasaloLabs** → monocromo.

Vista del conjunto: [brand-architecture.png](../brand/assets/mark/brand-architecture.png).

## CSS: de Pico a Blades

- Migrar a **Blades CSS** (`@sveti/blades` 3.1.4), fork modular de Pico que conserva `--pico-*`.
- Importar `tokens.css` justo después de Blades: define `--ab-*` y los mapea sobre `--pico-*`.
- Borrar `#0172ad` (azul de Pico) y los acentos violeta `#8b5cf6`.

## Estructura en `AlbertoBasalo/albertobasalo`

```
llms.txt        mapa de entrada para agentes
DESIGN.md       guía de diseño para agentes
brand/
  BRAND_2027.md
  tokens.css
  fonts/        fonts.css + audiowide, inter, fira-code (.woff2)
  assets/       a-mark-*.svg, favicon.svg
  marp/ab.css   tema Marp "ab" con estos tokens
README.md       perfil de GitHub
```

Cada sitio se vincula a `brand/` publicado desde este repo; los cambios se hacen solo aquí. Runtime: `https://cdn.jsdelivr.net/gh/AlbertoBasalo/albertobasalo@master/`

## Siguientes pasos en Grok Build

1. `brand/` con tokens, SVG, Marp y fuentes `.woff2` autoalojadas.
2. Tema Marp `ab`: `@brand/marp/ab.css`.
3. Migrar cada sitio a Blades + `tokens.css` + `favicon.svg`.
4. Exportar PNG 400×400 del avatar para X, LinkedIn y GitHub.
