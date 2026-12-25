# Contexto del proyecto — Blog

**Última actualización**: 2026-12-25 (Decoración navideña: componente aislado nieve + luces, activo 6 dic → 6 en)
**Stack**: Astro 6.4 + Svelte 5 + Tailwind CSS 4.3 | Vercel static | Node >= 22
**Idioma**: Español
**Deploy**: `blog-jorbencas.vercel.app`
**Guía detallada de diseño/componentes**: `AGENTS.md` (Design System, Component Patterns, MDX Syntax, Build Verification)

## Timeline de cambios significativos

| Fecha | Cambio |
|---|---|
| 2025-04 | Recursos masivo (482+ cards), Pagefind, overflow safety, tags simplificado |
| 2025-04 | n8n integrado, TOC con fallback DOM, iconos SVG sin CDN |
| 2025-04 | Anti-flash dark mode, CopyPost dropdown→botones, light theme bg más suave |
| 2025-04 | Botones "Ver más" en móvil, Query Unsplash mejorada |
| 2025-05 | 15 guías 0-100 expandidas (~1500–3700 líneas c/u), skill de formato creada |
| 2025-05 | Errores MDX preexistentes fixeados (`<Fragment>`, `<1ms`, `<T>`, `<100ms`) |
| 2025-06 | **UI/UX audit**: Fase 1 (TOC colapsable mobile, breadcrumbs, max-w-4xl), Fase 2 (footer opacidad, cards sin quotes), Fase 3 (transición main, archive limitado), Fase 4 (buscador en hamburguesa, scroll-to-top desktop) |
| 2025-06 | **Retos multi-lenguaje**: 58 reformulados con 4 lenguajes (Python, JS, Java, TS), 85 archivados como draft. CodeTabs component |
| 2025-06 | **E2E audit completo**: 94 tests — navegación, listados, detalle, interactivos, responsive, contraste, visual regression. CodeTabs language detection fix (Shiki `pre[data-language]`). Navbar backdrop click handler |
| 2025-06 | **GFM tables + Shiki + Archive + Navbar**: GFM fix (Astro 6.4.x regression), Shiki `github-light`/`github-dark`, Archive sin toggle, Navbar con botón X dedicado sin cierre por backdrop/Escape |
| 2025-06 | **Refactor cards**: PreviewPost, ToolCard, ChallengeCard, ProjectCard unificados en un solo `Card.astro` paramétrico por acento |
| 2025-06 | **TOC scroll tracking fix**: querySelector reemplazado por getAttribute("href") para IDs con U+FE0F; observer reinicializado en cada navigation; primer heading activo por defecto; rootMargin ajustado |
| 2025-06 | **TOC overflow-y-auto**: max-h + scroll interno cuando la lista de enlaces excede el viewport |
| 2025-07 | **resources.mdx fix + merge free-for.dev**: restaurado .bak, fix `{name_escaped}`, merge curado (+348 recursos free-for.dev). Build timeout >6 min con >700 tarjetas — se opta por mantener ~500 tarjetas/.bak |
| 2025-07 | **Auto-paginación resources**: `test_githubActions/manage_resources.py` creado. Cuando resources.mdx >500 cards, crea resources2.mdx automáticamente. Workflow diario `daily_resources.yml` |
| 2025-07 | **Dashboard unificado**: filtros RSS unificados, divs separados noticias/multimedia, YouTube fix, fecha dinámica |
| 2026-07 | **fix_images.py fix**: Corregido bug que eliminaba `import ResponsiveImage` de posts. Nueva lógica preserva import cuando componente se usa |
| 2026-07 | **Node.js 22**: Actualizado `test.yml` workflow de Node 20 a 22 (requerido por Astro 6.4) |
| 2026-07 | **Migración scripts**: Soluciones y tests migrados a test_githubActions. Blog sin scripts Python. README actualizado |
| 2026-07 | **Tests eliminados**: Playwright E2E y workflow test.yml eliminados. Blog simplificado |
| 2026-07 | **Cross-references retos + posts**: 58 retos y 45 posts con secciones "Retos relacionados" / "Posts relacionados" al final de cada contenido, agrupados por temática (números, strings, lógica, cifrado, estructuras, algoritmos, APIs, patrones, concurrencia, compresión, optimización). Scripts Python en /tmp/. URLs desde frontmatter slug. Build verificado sin errores |
| 2026-07 | **Post comandos CLI**: Nuevo post recopilatorio de comandos de terminal poco comunes (xxd, nl, fold, comm, join, sponge, pee, etc.) con ejemplos prácticos |
| 2026-07 | **Resources dedup + translate**: `manage_resources.py` añade flags `--dedup` (fusiona secciones duplicadas, elimina cards repetidas por URL) y `--translate` (traduce descripciones inglés→español vía Gemini). `daily_resources.yml` ejecuta `--dedup` diariamente |
| 2026-07 | **Related posts hover fix**: `hover:prose-a:underline` → `a:hover` en PostLayout.astro (Tailwind `hover:prose-a:` aplicaba a todos los links al hoverear cualquier parte del contenedor) |
| 2026-07 | **README actualizado**: sección Resource Management reescrita como API pipeline, eliminados detalles de script Python interno |
| 2026-07 | **Post Docker**: Nuevo post `docker-instalacion-primeros-pasos.mdx` — instalación Linux/Windows, primer contenedor, Dockerfile, containerizar el blog paso a paso (9 pasos), Docker Desktop, complementos (Compose multi-servicio, volúmenes, redes, .env, comandos día a día, buenas prácticas). Dockerfile + docker-compose.yml + .dockerignore creados en raíz del blog |
| 2026-07 | **Disqus comments**: Componente `Disqus.astro` añadido a `PostLayout.astro` — comentarios en todos los posts. Shortname: `jorbencas` |
| 2026-11 | **Tech Pulse actualizado**: páginas del proyecto/guía reescritas (gestor de fuentes, 572 fuentes, 214 tests, estrenos y enlaces Telegram), enlaces mdtools retirados |
| 2026-11 | **Tech Pulse contadores**: sincronizados con test_githubActions — 628 fuentes en FUENTES, 637 en el snapshot del gestor, 224 tests (añadidos Movistar+, 3 RSS de noticias y 55 fuentes al pipeline) |
| 2026-12 | **Mejora SEO**: `updatedDate` real en myprojects (schema + ContentLayout → `dateModified` en articles), JSON-LD `CreativeWork` con `codeRepository`/`sameAs` para proyectos, cover real como `og:image` (fallback `/api/og`), canónico con barra final (alineado al sitemap), meta `robots`/`author`/`article:section`, sitemap sin rama `/retos/`, `Disallow: /api/` en robots.txt, frontmatter de daci-i-dalla optimizado (title 59 / description 146 chars) |
| 2026-12 | **Post canónico Project Generator**: nuevo `myprojects/project-generator.mdx` (doc completa de `project_generator/` de test_githubActions: arquitectura, módulos, workflow, secrets, cuota Gemini compartida, CLI, resiliencia, troubleshooting); sección obsoleta de devjobs-automation-suite reescrita como resumen + link; fix 10 enlaces rotos `](/myprojects/` → `](/proyectos/` |
| 2026-12 | **Tech Pulse tipo→Telegram**: nueva §7 en `myprojects/tech-pulse-dashboard.mdx` documentando cómo el campo `tipo` de `FUENTES` enruta cada fuente a los 3 reports (noticia/default→scrape_news→report tech; herramienta→scrape_tools→Report herramientas; tips no lee FUENTES→tips_generator→report tips), con tabla de cadencias y workflows. Secciones renumeradas (AI Skills→8, Conclusiones→9), `updatedDate`→2026-12-17 |
| 2026-12 | **Post Mecano actualizado**: `myprojects/mi-primer-proyecto.mdx` — `updatedDate`→2026-12-21; sección Docker corregida (build multi-stage dentro de Docker, backend expuesto :3001, sintaxis `docker compose`, nuevo bloque de arranque por servicio `up -d <svc>`); nueva § "Actualización: Diciembre 2026" (alias `mc_*` + `docker_help.txt`, fix progreso de niveles guiados: refreshKey en MenuLevels, numeración 0-based consistente en level_progress/practice_stats, notificación "nivel N"); build `astro build` verificado sin errores |
| 2026-12 | **Decoración navideña**: `ChristmasDecoration.astro` — nieve + luces header/footer, inyectado en cliente solo del 6 dic al 6 en (cualquier año), `prefers-reduced-motion`, montado en `Layout.astro` |

## Mejoras implementadas

### 1. Refactor retos con multi-lenguaje ✅
- **scripts/constants_retos.py**: template actualizado de 1 a 4 lenguajes con CodeTabs
- **scripts/hunt_challenges.py**: adaptado para generar los 4 lenguajes + slug + `languages` field
- **scripts/rewrite_challenges.py**: nuevo script que procesa 143 retos — 58 reescritos con formato multi-lenguaje, 85 marcados como `draft: true`
- **src/components/CodeTabs.svelte**: nuevo componente con tabs interactivos para Python, JS, Java, TypeScript
- **src/content.config.ts**: schema extendido con campo `languages: string[]`
- **src/content/auto-challenges/**: 58 retos reformulados con descripciones, pasos, tests y código en 4 lenguajes
- **85 drafts eliminados**: retos redundantes o boilerplate eliminados del repositorio
- Commit: `[retos] Refactor multi-lenguaje: 58 reformulados, 85 eliminados, CodeTabs component`
- Build verificado sin errores

### 2. E2E audit completo + CodeTabs/Navbar fixes ✅
- **CodeTabs.svelte (onMount)**: language detection cambiado de `code.className.match(/language-(\w+)/)` a `pre.getAttribute('data-language')` — Shiki no añade clases `language-` al `<code>`, usa `data-language` en `<pre>`
- **CodeTabs.svelte (switchTab)**: bug `:scope > .code-panels > pre` corregido a `codePanels.querySelectorAll('pre')` (Astro envuelve slotted content en `<astro-slot>`)
- **Navbar.astro**: backdrop `#menu-backdrop` con click listener que cierra el menú mobile
- **8 spec files E2E**: `navigation.spec.mjs`, `listing-pages.spec.mjs`, `detail-pages.spec.mjs`, `interactive.spec.mjs`, `responsive.spec.mjs`, `contrast.spec.mjs`, `visual-regression-full.spec.mjs`, más fixes en `content.spec.mjs` y `navbar.spec.mjs`
- 93/94 tests passing (1 flaky: Ctrl+K focus por timing de Pagefind async)
- Build verificado sin errores

### 3. Varios fixes: GFM tables, Shiki, Archive, Navbar ✅
- **astro.config.mjs**: añadido `gfm: true` — corrige regresión de Astro 6.4.x donde tablas GFM no se renderizaban en `.mdx` (cambio de schema `.default(true)` a `.optional()`)
- **astro.config.mjs**: Shiki themes cambiados a `github-light`/`github-dark`
- **CodeEnhancer.astro**: filtra `<pre>` dentro de `<th>`/`<td>` para no romper tablas con wrapper `my-6`/`border`
- **CodeEnhancer.astro**: eliminado filtro `brightness(1.4) saturate(1.25)` en dark mode (sobresaturaba texto)
- **global.css**: eliminadas reglas duplicadas de `::-webkit-scrollbar` en `.details-content pre`
- **Archive.astro**: eliminada toda la lógica de ocultar años (toggle "Ver archivo completo", `hidden-archive-year`, `data-year-archived`, JS asociado) — todos los años visibles siempre
- **Navbar.astro**: eliminada animación de spans del hamburguer (rotar/opacidad); añadido botón X dedicado `#menu-close` dentro del panel; menú solo se abre con hamburguer, solo se cierra con X. Eliminados handlers de backdrop click, Escape key y resize. JS simplificado
- **tests/navigation.spec.mjs**: tests actualizados — Escape ya no cierra el menú, resize ya no cierra, nuevo test para botón X
- 39 tests funcionales pasan + 4 visual regression snapshots actualizadas
- Build verificado sin errores

### 5. TOC scroll tracking fix ✅
- **TableOfContents.astro**: reemplazado `document.querySelector('.toc-link[href="#${id}"]')` por `link.getAttribute("href") === `#${id}`` para evitar fallos con caracteres unicode (U+FE0F) en IDs de headings
- Desconectado `observer.disconnect()` antes de crear nuevo observer en cada `initTOC()` para evitar acumulación en navegaciones con `astro:page-load`
- Primer heading ahora se activa siempre como estado por defecto (no solo cuando `scrollY < 100`)
- `rootMargin` cambiado de `"-100px 0px -70% 0px"` a `"-120px 0px -60% 0px"` para tracking más natural
- Eliminado plugin `remark-clean-headings` innecesario de `astro.config.mjs`
- Eliminado TOC inline manual de `src/content/posts/n8n.mdx`
- Añadido `max-h-[calc(100vh-8rem)] overflow-y-auto` al contenedor sticky del TOC para scroll interno cuando hay muchos headings
- Build verificado sin errores

### 6. Actualización blog post Tech Pulse Dashboard ✅
- **src/content/myprojects/tech-pulse-dashboard.mdx**: añadidas secciones "Refactor SOLID del Frontend JavaScript" (store observable, fábrica genérica de chips, helpers puros, filtros unificados) y "Externalización de Configuración" (prompts IA, plantillas, config JS, constantes de dict keys movidos a `constants_downloadfile.py`)
- Eliminadas todas las referencias a "Becas" (badges ahora Tech/RSS, categorías de 7 a 6)
- Añadida sección de "Referencia Tech" en el feature set
- Dashboard renderizado actualizado con store observable y config externalizada
- Build verificado sin errores

### 4. Refactor cards: PreviewPost + ToolCard + ChallengeCard + ProjectCard → Card.astro ✅
- **Card.astro**: nuevo componente unificado que reemplaza 4 cards anteriores. Acepta `accent` ("cyan" | "emerald" | "purple"), `aspectRatio`, `overlay`, `difficulty` (badge opcional), `repository` (icono GitHub opcional), `tags`, `pubDate`. Misma estructura `<a>` wrapping que PreviewPost
- **4 componentes eliminados**: `PreviewPost.astro`, `ToolCard.astro`, `ChallengeCard.astro`, `ProjectCard.astro` — 457 líneas eliminadas, 249 añadidas
- **9 páginas actualizadas**: `index.astro`, `posts/[page].astro`, `posts/index.astro`, `herramientas/index.astro`, `herramientas/[page].astro`, `retos/[page].astro`, `proyectos/[page].astro`, `tags/[tag]/[page].astro`
- **ToolCard y ProjectCard**: ahora con `<a>` wrapping (antes tenían link "Detalles_") — todo el card es clickeable, mismo comportamiento que PreviewPost
- 59 tests pasan (incluyendo visual regression — sin cambios visuales)
- Build verificado sin errores

### 7. Actualización Tech Pulse (gestor de fuentes + Telegram) ✅
- **src/content/myprojects/tech-pulse-dashboard.mdx**: título → "Tech Pulse: Pipeline Automatizado de Noticias Tech con IA"; actualizados 572 fuentes / 214 tests; eliminadas subsecciones obsoletas "Refactor SOLID del Frontend JavaScript" y "Renderizado SSR del Dashboard"; notas de retiro en "Reorganización de Scripts"; secciones 5 y 6 reescritas ("Web: Gestor de Fuentes" y "Telegram: estrenos y enlaces correctos"); conclusiones sin mdtools/timeline (821 → ~350 líneas)
- **src/content/posts/instalacion-tech-pulse.mdx**: title/description sin "Dashboard"; 515 → 572 fuentes, 134 → 214 tests; typo "su purpose" → "propósito"; sección 9 "Generar el dashboard" → "El gestor de fuentes (estático, deploy en push a public/**)"; tabla de workflows actualizada a nombres/crons reales (scrape_all, scraper_workflow, daily_content, daily_resources, send_email_workflow, send_telegram_workflow, formulatv_telegram, movie_scrapers, dashboard_update, tests)
- **src/content/posts/ia-markdown-configuracion.mdx**: enlaces muertos a `/mdtools/` (vercel y surge → 404) sustituidos por nota de retirada y alternativas
- **src/content/myprojects/devjobs-automation-suite.mdx** y **src/components/home/MostReadSection.astro**: link text/label al nuevo título ("Tech Pulse")
- Build verificado sin errores

### 8. Mejora SEO (daci-i-dalla + pipeline global) ✅
- **src/content.config.ts**: schema `myprojects` con `updatedDate` (antes Zod lo descartaba; `article:modified_time` = publicación en todos los proyectos)
- **src/layouts/ContentLayout.astro**: reenvía `dateModified`, `image` (resuelta), `repository`, `url` y `pageType` (`blog`/`project`) a `Layout`
- **src/components/SEO.astro**: props `image`/`repository`/`url`; `pageType` con `"project"` → JSON-LD `CreativeWork` (+`codeRepository`, `sameAs`) en vez de `BlogPosting`; `og:image` = cover real del frontmatter con `og:image:type` por extensión (fallback `/api/og/og.png`); canónico **con** barra final (igual que sitemap/hreflang/breadcrumbs); `<meta name="robots">` (`index, follow, max-image-preview:large, max-snippet:-1`); `<meta name="author">` en todas las páginas; `article:section`
- **src/layouts/Layout.astro**: acepta/pasa `image`, `repository`, `url`; `pageType: "blog" | "tool" | "project"`
- **astro.config.mjs**: serialize del sitemap sin la rama `/retos/` (sección inexistente)
- **public/robots.txt**: `Disallow: /api/`
- **src/content/myprojects/daci-i-dalla.mdx**: title → 59 chars, description → 146 chars (sin truncar), `updatedDate: 2026/12/09`
- Commits: `[seo] usar updatedDate real en la colección myprojects` … `[seo] ajustar title y description del proyecto daci-i-dalla` (6 en total)
- Build verificado sin errores; HTML de `/proyectos/daci-i-dalla/` validado (title/description completos, canónico = sitemap, `og:image` cover webp 1200×630, JSON-LD `CreativeWork`)

### 9. Post canónico Project Generator + fix enlaces rotos ✅
- **src/content/myprojects/project-generator.mdx**: nuevo post — documentación canónica de `project_generator/` (test_githubActions): arquitectura, flujo paso a paso (preflight Telegram, inspiración, cadena AI_MODEL, validación/rescate, dedup hash+Jaccard, historial, envío), módulos, `generate-projects.yml` + `tests.yml`, secrets/vars, cuota Gemini compartida con ~11 workflows, CLI, resiliencia, 99 tests, migración desde devjobs, troubleshooting, ejemplo JSON. Sin portada (opcional en schema)
- **src/content/myprojects/devjobs-automation-suite.mdx**: sección «Project Generator (NUEVO 24/09)» (workflow_call cross-repo, cron lunes, OPENAI/ANTHROPIC — todo obsoleto) → resumen de ~6 líneas + link a `/proyectos/project-generator`; nota «Novedad 24/09» de la arquitectura actualizada corregida; tabla stack y «guía de instalación» sin referencias viejas; `updatedDate: 2026/12/10`
- **Enlaces rotos**: 10 enlaces `](/myprojects/` → `](/proyectos/` en 5 archivos (`devjobs-automation-suite`, `instalacion-devjobs`, `instalacion-ffmpeg`, `instalacion-tech-pulse`, `instalacion-telegram`) — no existía ruta `/myprojects/` (la colección `myprojects` se sirve en `/proyectos/`)
- Build verificado sin errores (`npx astro build` exit 0; página `/proyectos/project-generator/` generada y en sitemap)

### 10. Decoración navideña estacional ✅
- **src/components/ChristmasDecoration.astro**: nuevo componente autocontenido (CSS global `.xmas-*` + script `is:inline`). Nieve en overlay fijo (`z-[110]`, `pointer-events-none`) y tiras de luces (rojo/verde/dorado/azul) en `#site-header` y `<footer>`
- **Activación**: en cliente `(mes===12 && día>=6) || (mes===1 && día<=6)` — cualquier año, sin rebuild. Fuera de temporada no se inyecta DOM (cero markup SSR)
- **Accesibilidad**: `prefers-reduced-motion` → sin animación de nieve/luces; todo `aria-hidden="true"`
- **ClientRouter**: re-inyección en `astro:page-load` con guard `data-xmas` para no duplicar
- **src/layouts/Layout.astro**: import + `<ChristmasDecoration />` tras `<Header />` (cubre todas las páginas vía ContentLayout/ToolLayout/etc.)
- Build verificado sin errores

## Contenido

5 colecciones MDX en `src/content/`:
- `posts/` — incluye `resources.mdx` (482+ recursos), `n8n.mdx`, 15 guías 0-100, `docker-instalacion-primeros-pasos.mdx`, etc.
- `auto-news/` — noticias automáticas
- `auto-challenges/` — 58 retos multi-lenguaje (Python, JS, Java, TS)
- `myprojects/` — proyectos personales
- `tools/` — herramientas interactivas

`draft: true` filtra en desarrollo. Schemas con `astro/zod` en `src/content.config.ts`.

## Página de inicio (`index.astro`)

Orden de secciones: Mis_Proyectos → Mini_Herramientas → Retos → Últimos_Posts → Resúmenes_Semanales. Cada sección muestra 3-6 items con su card type correspondiente.

## Pipeline de imágenes

`scripts/fix_images.py`: Unsplash + Gemini banners → WebP/AVIF con compresión SSIM. Cachea en `image_cache.json` (auto-pruning: >365 días, max 200 entradas). `build_unsplash_query()` combina tags + título + tech hints contextuales.

## Tailwind v4 (notas clave)

- CSS-first: `src/styles/global.css` con `@plugin "@tailwindcss/typography"` + `@custom-variant dark`
- `html { scrollbar-gutter: stable }` evita layout shift en menú móvil
- Sin `tailwind.config.mjs` ni `postcss.config.mjs`
- `@apply` **no soportado** en `<style>` blocks de componentes

## Archivos relevantes

- **Layouts**: `PostLayout.astro` (TOC en grid), `Layout.astro` (tema, anti-flash), `ProjectLayout.astro`, `ContentLayout.astro` (orquesta SEO: pageType/image/dateModified → Layout)
- **SEO**: `src/components/SEO.astro` (title/description truncados 60/155, canónico, hreflang, OG/Twitter, JSON-LD por pageType: home/tool/project/blog, `og:image` cover→fallback `/api/og`), sitemap vía `@astrojs/sitemap` en `astro.config.mjs`, `public/robots.txt`
- **Componentes clave**: `TableOfContents.astro` (mobile details + desktop sidebar), `Breadcrumbs.astro`, `Navbar.astro` (slot para buscador mobile, botón X dedicado para cerrar menú, sin cierre por backdrop/Escape/resize), `Header.astro`, `Buscador.astro`, `CopyPost.astro` (3 botones), `ScrollToTop.astro`, `Archive.astro` (todos los años visibles, sin toggle), `CodeTabs.svelte` (4-lang tabs interactivos), `Disqus.astro` (comentarios), `ChristmasDecoration.astro` (nieve + luces 6 dic→6 en, solo cliente)
- **Cards**: `Card.astro` (unificado, paramétrico por acento: cyan/emerald/purple, aspectRatio, overlay, difficulty badge, repository icon)
- **Guías**: 15 archivos `src/content/posts/guia-0-100-*.mdx`
- **Docker**: `Dockerfile` (multi-stage build: node:22-alpine builder → serve estático), `docker-compose.yml` (servicio blog con healthcheck), `.dockerignore`
- **Scripts**: `fix_images.py`, `image_cache.json`, `rewrite_challenges.py`, `solutions_db.py`, `constants_retos.py`, `hunt_challenges.py`
- **CI/CD**: `spelling.yml`, `issues_handel.yml`, `trigger-optimize.yml`
- **Resources**: `resources.mdx` (~500 cards), `resources2.mdx` (~392 cards), auto-gestionados desde test_githubActions via `manage_resources.py` (flags: `--dedup`, `--translate`, `--reorder`, `--fix-spacing`, `--clean`, `--convert`). Pipeline diario `daily_resources.yml` a las 06:00 UTC
- **Skills**: `.opencode/skills/expand-guia-formato/SKILL.md`
