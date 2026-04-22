# Genzai Design System

Sistema de diseño oficial de la marca Genzai. Documento de referencia para que agentes de diseño generen UI consistente con la identidad de Genzai. Todos los tokens son exactos y están extraídos del código fuente en producción.

**Archivo complementario:** `AGENTS.md` — cubre la parte de implementación (stack, setup, patrones de código, convenciones, reglas anti-patrón). Este archivo (`DESIGN.md`) se ocupa solo de **cómo debe lucir** el producto; `AGENTS.md` de **cómo construirlo**.

---

## 1. Visual Theme & Atmosphere

> *Sección redactada desde los tokens reales del sistema. El equipo puede reescribirla con la voz de marca oficial cuando exista un documento de brand voice — el contenido técnico se mantendrá igual.*

Genzai se construye sobre un contraste deliberado: un **azul profundo** (`#2863AD` brand, `#000022` dark) que aporta autoridad y confianza tecnológica, puntuado por un **rojo carmesí vibrante** (`#E32636` accent) reservado estrictamente para la acción. El sistema no es minimalista en el sentido aséptico del término — es **enfocado**: cada decisión de color, peso tipográfico y radio está al servicio de mover al usuario hacia una conversión concreta.

La paleta neutra huye del blanco clínico. El fondo de aplicación es **azul Alice** (`#f0f8ff`), un tono casi imperceptible que tiñe el canvas y suaviza la lectura sin restar autoridad. Las superficies elevadas sí usan blanco puro (`#ffffff`), creando una jerarquía visual donde el contenido importante "flota" por encima del ambiente. Las sombras refuerzan esta jerarquía con **tinte de marca** (`shadow-brand/10`), evitando el gris neutro que aplanaría la identidad.

La tipografía combina tres familias con roles específicos: **Poppins Bold** para titulares hero (autoridad), **Roboto Condensed** para estructura de lectura rápida (H2/H3, badges), y **Roboto** en pesos 300-400 para cuerpo. Los radios son **generosos y consistentes** (`rounded-full` en botones, `rounded-2xl`/`rounded-3xl` en tarjetas), reforzando una sensación moderna y accesible. El movimiento — presets de Motion con spring equilibrado — añade energía sin distraer: la UI responde, no baila.

**Key Characteristics:**
- Paleta dual: azul profundo (`#2863AD` brand, `#000022` dark) + rojo carmesí (`#E32636` accent) como señal de acción exclusiva
- Fondo azul Alice (`#f0f8ff`) en lugar de blanco clínico — micro-tinte cálido para la atmósfera general
- Tres familias tipográficas con roles estrictos: Poppins (display), Roboto Condensed (heading), Roboto (body)
- Radios generosos: `rounded-full` para elementos interactivos, `rounded-2xl`/`rounded-3xl` para contenedores
- Sombras con tinte de marca (`shadow-brand/10`) en lugar de negro neutro
- Animaciones basadas en Motion con presets spring reutilizables, siempre respetando `prefers-reduced-motion`
- Stack Tailwind v4 con `@theme` en CSS (sin `tailwind.config.js`)
- Feature cards sobre fondo `dark` (`#000022`) con iconos accent — contraste alto para destacar capacidades

---

## 2. Color Palette & Roles

### Primary
- **Brand** (`#2863AD`): Azul primario. Headers, fondos de sección CTA, acentos estructurales, links activos, color base del botón primario.
- **Accent** (`#E32636`): Rojo carmesí. Botones CTA, highlights de texto, iconos de acción, elementos de urgencia. Color de acción reservado — no usar como decoración.
- **Surface** (`#ffffff`): Blanco puro. Tarjetas, header, superficies elevadas sobre el fondo de aplicación.

### Brand Secondary
- **Dark** (`#000022`): Azul profundo casi negro. Texto principal del body, titulares, fondo de feature cards.
- **Secondary** (`#2A2756`): Azul oscuro. Estados hover de botones primarios, focus rings de inputs.

### Neutral Scale
- **BG / Alice Blue** (`#f0f8ff`): Fondo general de la aplicación. Tinte azul cálido muy sutil.
- **Dark @ 70%** (`text-dark/70`): Texto secundario, links de navegación, subtítulos.
- **Dark @ 50%** (`text-dark/50`): Texto terciario, footer, copyright.
- **Dark @ 40%** (`text-dark/40`): Placeholders de inputs.
- **Dark @ 10%** (`border-dark/10`): Líneas divisorias sutiles (footer, separadores).
- **Dark @ 5%** (`border-dark/5`): Bordes de tarjetas apenas visibles.

### Semantic Accents

> **[PROPUESTA — validar con el equipo de diseño]**
> El sistema original no define colores semánticos. Abajo se proponen tokens alineados con la identidad Genzai (armonía con el azul brand y diferenciación clara del rojo accent). Cada color tiene tres derivados para permitir patrones de notificación, badges y borders.

- **Success** (`#16A34A`): verde medio, armoniza con el azul brand sin competir.
  - `bg-success/10` — fondo de notificación o badge de éxito
  - `text-success` — texto de confirmación
  - `border-success/20` — bordes sutiles de tarjetas de éxito
  - Uso actual: el estado `success` del formulario reutiliza `bg-brand` + `CheckCircle` blanco. Mantener ese patrón por coherencia con el CTA, y usar los tokens de success para notificaciones pequeñas fuera de contexto de CTA.

- **Warning** (`#F59E0B`): ámbar. Diferenciado claramente del accent rojo para evitar confusión semántica.
  - `bg-warning/10`, `text-warning`, `border-warning/20`

- **Error** (`#DC2626`): rojo más frío y oscuro que el accent (`#E32636`) para diferenciar **acción** (accent) de **problema** (error).
  - `bg-error/10`, `text-error`, `border-error/20`
  - *Alternativa a discutir:* reutilizar `accent` como token de error y no crear uno nuevo. Contra: en una pantalla con CTA rojo + mensaje de error rojo idéntico, el usuario no distingue acción de alerta. A favor: menos tokens, paleta más pura.

- **Info** (`#0EA5E9`): azul celeste, diferenciado del brand (`#2863AD`) que es más oscuro/institucional.
  - `bg-info/10`, `text-info`, `border-info/20`

### Interactive
- **Button Primary Base** (`#2863AD` brand) → **Hover** (`#2A2756` secondary).
- **Button Accent Base** (`#E32636` accent) → **Hover** (`#c92131`). *El tono hover del accent está hardcodeado — considerar tokenizarlo como `accent-hover` o derivado.*
- **Button Outline Base** (`transparent` + `1px brand` border) → **Hover** (fondo `brand`, texto blanco).
- **Nav Link** (`dark/70`) → **Hover** (`brand`).
- **Footer Link** (`dark/50`) → **Hover** (`brand`).
- **Focus Ring** (inputs): `ring-2 ring-secondary` (`#2A2756`).
- **Focus Ring** (nav links): `ring-2 ring-brand rounded-sm`.

### Shadows & Depth
- **Header Shadow** (`shadow-sm`): Sombra mínima para elevación del navbar sticky.
- **Card Shadow Brand-Tinted** (`shadow-2xl shadow-brand/10`): Sombra intensa con tinte azul de marca para tarjetas destacadas (tarjeta PDF).
- **CTA Section Shadow** (`box-shadow: 0 25px 50px -12px rgba(40,99,173,0.25)`): Sombra custom grande con tinte brand al 25% para la sección de formulario CTA.
- **Inner Shadow** (`shadow-inner`): Sombra interior para efecto hundido en el contenedor del email form.

### Gradients & Decorations
```css
/* Gradiente sutil para tarjeta PDF (overlay decorativo) */
background: radial-gradient(
  ellipse at 60% 20%,
  rgba(40, 99, 173, 0.07) 0%,
  transparent 70%
);

/* Orbe decorativo rojo en sección de formulario */
background: rgba(227, 38, 54, 0.1);
/* Forma: círculo de 160x160px, posición: esquina inferior derecha */
```

---

## 3. Typography Rules

### Font Family
- **Display**: `Poppins`, con fallback `sans-serif`. Pesos: 700 (Bold).
- **Heading**: `Roboto Condensed`, con fallback `sans-serif`. Pesos: 400 (Regular), 700 (Bold).
- **Body**: `Roboto`, con fallback `sans-serif`. Pesos: 300 (Light), 400 (Regular).
- **OpenType Features** (recomendado): activar `"lnum"` (lining numerals) en tamaños display y heading — mejora el alineado vertical de números en titulares sin afectar la legibilidad. Se activa en CSS con `font-feature-settings: "lnum";` sobre los selectores de display/heading. No se aplica a body porque en texto corrido las cifras proporcionales son preferibles.
- **Importación** (Google Fonts):
  ```css
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@700&family=Roboto+Condensed:wght@400;700&family=Roboto:wght@300;400&display=swap');
  ```
- **Restricción**: No sustituir por Inter, System UI u otras alternativas. Estas tres familias son oficiales del manual de marca.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero (H1) | Poppins | `text-4xl` → `text-5xl` → `text-6xl` (36 → 48 → 60px) | 700 | `leading-tight` | `tracking-tight` | Titular principal, escala responsive |
| Display Highlight | Poppins | hereda de H1 | hereda | hereda | hereda | Aplica `text-accent` (`#E32636`) sobre H1 |
| CTA Title | Poppins | `text-2xl` → `text-3xl` (24 → 30px) | 700 | normal | `tracking-tight` | Título dentro de la sección de formulario CTA, sobre `bg-brand` |
| Section Heading (H2) | Roboto Condensed | `text-xl` → `text-2xl` (20 → 24px) | 700 | normal | `tracking-tight` | Centrado por defecto |
| Card Title (H3) | Roboto Condensed | `text-lg` (18px) | 700 | normal | `tracking-tight` | Título de feature cards |
| Success Text | Roboto Condensed | `text-xl` (20px) | 700 | normal | normal | Texto de estado de éxito, centrado, sobre `bg-brand` |
| Badge / Tag | Roboto Condensed | `text-xs` (12px) | 700 | normal | `tracking-widest` + `uppercase` | Badges de categoría (ej: PDF) |
| Hero Subtitle | Roboto | `text-base` → `text-lg` (16 → 18px) | 400 | `leading-relaxed` | normal | Color `text-dark/70` |
| CTA Subtitle | Roboto | `text-base` → `text-lg` (16 → 18px) | 400 | normal | normal | Color `text-white/80`, sobre `bg-brand` |
| Body | Roboto | `text-base` (16px) | 400 | normal | normal | Texto general |
| Feature Card Description | Roboto | `text-sm` (14px) | 400 | `leading-relaxed` | normal | Color `text-white/60`, sobre `bg-dark` |
| Input Text | Roboto | `text-base` (16px) | 400 | normal | normal | Placeholder `text-dark/40` |
| Nav Link | Roboto (hereda) | `text-sm` (14px) | 500 | normal | normal | Color `text-dark/70`, hover `text-brand` |
| Footer Text | Roboto (hereda) | `text-sm` (14px) | 400 | normal | normal | Color `text-dark/50` |
| Social Proof | Roboto | `text-xs` (12px) | 400 | normal | normal | Color `text-white/60`, centrado |
| Button Text | hereda del contenedor | según variante (12 / 14 / 18px) | 600 | normal | normal | `font-semibold` |

### Principles

- **Roles estrictos por familia**: Poppins es exclusivamente display (H1, CTA title). Roboto Condensed para estructura de lectura rápida (H2, H3, badges, labels). Roboto para cuerpo e inputs. No mezclar roles entre familias.
- **Tres pesos expresivos**: 400 (cuerpo), 500 (interactivo / nav), 700 (heading / display). El peso 600 (`font-semibold`) se reserva para texto de botones — punto de énfasis dentro de componentes interactivos.
- **Escalado responsive por saltos explícitos**: los headings escalan con breakpoints Tailwind (`md:` y `lg:`) en lugar de clamp/vw. Esto preserva control fino en mobile-first.
- **Tracking diferencial**: `tracking-tight` en displays y titulares (densidad visual), `tracking-widest` + `uppercase` solo en badges pequeños (legibilidad micro).

---

## 4. Component Stylings

### Buttons

Sistema de variantes con `class-variance-authority` (CVA). Clases base (siempre presentes):

```
inline-flex items-center justify-center rounded-full font-semibold
transition-colors duration-150
focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2
disabled:pointer-events-none disabled:opacity-50
cursor-pointer select-none
```

**Primary**
- Background: `#2863AD` (brand)
- Text: `#ffffff`
- Radius: `rounded-full` (9999px)
- Hover: background `#2A2756` (secondary)
- Active / Tap: `scale(0.96) translateY(0)` (Motion spring 400/20)
- Hover animation: `scale(1.04) translateY(-1px)`
- Focus: `ring-2 ring-offset-2` (color contextual)
- Disabled: `opacity-50 pointer-events-none`
- Use: CTA principal, acciones primarias de navegación.

**Accent**
- Background: `#E32636` (accent)
- Text: `#ffffff`
- Radius: `rounded-full`
- Hover: background `#c92131` *[hardcodeado — considerar tokenizar]*
- Resto de estados idénticos a Primary.
- Use: CTA de conversión (envío de formulario). Reservado para el momento de acción más importante.

**Outline**
- Background: `transparent`
- Text: `#2863AD` (brand)
- Border: `2px solid #2863AD`
- Radius: `rounded-full`
- Hover: background `#2863AD`, text `#ffffff`
- Use: Acciones secundarias que no deben competir visualmente con el primary.

**Tamaños**

| Size | Padding | Font size |
|------|---------|-----------|
| `sm` | `px-4 py-2` (16 × 8px) | `text-xs` (12px) |
| `default` | `px-6 py-2.5` (24 × 10px) | `text-sm` (14px) |
| `lg` | `px-8 py-4` (32 × 16px) | `text-lg` (18px) |

**Defaults**: `variant: 'primary'`, `size: 'default'`.

### Inputs

```
flex-grow px-6 py-4 rounded-xl bg-gray-50 border border-transparent
focus:outline-none focus:ring-2 focus:ring-secondary
text-dark placeholder:text-dark/40 text-base font-body
transition-shadow duration-150
```

- Border `transparent` reserva el espacio sin ser visible hasta `focus`.
- Acepta `className` override vía `cn()` (clsx + tailwind-merge).
- Extiende `React.ComponentProps<'input'>`.

### Cards & Containers

**PDF Card (tarjeta destacada)**
- Background: `#ffffff` (surface)
- Border: `1px solid rgba(0,0,34,0.05)` (`border-dark/5`)
- Radius: `rounded-3xl` (24px)
- Padding: `p-10` (40px)
- Shadow: `shadow-2xl shadow-brand/10`
- Layout: `flex flex-col items-center justify-center gap-5`
- Decoration: gradiente radial suave (ver sección 2 — Gradients & Decorations)
- Logo: `h-28 w-28` (112px)
- Badge interior: `rounded-full bg-accent/10 text-accent text-xs font-bold tracking-widest uppercase`
- Download icon container: `w-12 h-12 rounded-full bg-accent/10` + icono `w-6 h-6 text-accent`
- Hover (Motion): `scale(1.03) translateY(-4px)`, spring 300/22.

**Feature Card (tarjeta sobre dark)**
- Background: `#000022` (dark)
- Text: `#ffffff`
- Radius: `rounded-2xl` (16px)
- Padding: `p-8` (32px)
- Layout: `flex flex-col gap-4`
- Icon row: `flex items-center gap-3`
- Icon container: `w-10 h-10 rounded-xl bg-accent/15` + icono `w-5 h-5 text-accent`
- Title (H3): `font-heading text-lg font-bold tracking-tight`
- Description: `font-body text-white/60 text-sm leading-relaxed`

**CTA Section (sección de formulario)**
- Background: `#2863AD` (brand)
- Radius: `rounded-[2rem]` (32px)
- Padding: `p-10 md:p-16` (40 / 64px)
- Shadow: `0 25px 50px -12px rgba(40,99,173,0.25)`
- Layout (estado form): `grid md:grid-cols-2 gap-10 items-center`
- Layout (estado éxito): `flex flex-col items-center gap-4 text-center`
- Decoración: orbe rojo `w-40 h-40 rounded-full` con `rgba(227,38,54,0.1)`, posición `absolute -bottom-10 -right-10`.

**Email Form Container (envoltorio input + botón)**
- Background: `#ffffff`
- Radius: `rounded-2xl` (16px)
- Padding: `p-2` (8px)
- Shadow: `shadow-inner`
- Layout: `flex flex-col sm:flex-row gap-3`
- Botón dentro: variante `accent`, size `default`, con override a `rounded-xl` para encajar con el contenedor.

### Navigation (Header)
- Position: `sticky top-0 z-50`
- Background: `#ffffff` (surface)
- Shadow: `shadow-sm`
- Container: `max-w-6xl mx-auto px-6 md:px-10 py-4`
- Layout: `flex items-center justify-between`
- Logo: `h-10 w-auto`
- Nav links: `text-dark/70 hover:text-brand text-sm font-medium transition-colors duration-150`
- Focus nav links: `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand rounded-sm`
- CTA opcional alineada a la derecha.

### Footer
- Separador superior: `border-t border-dark/10`
- Margen superior: `mt-16` (64px)
- Container: `max-w-6xl mx-auto px-6 md:px-10 py-8`
- Layout: `flex flex-col sm:flex-row items-center justify-between gap-4`
- Copyright: `text-sm text-dark/50`
- Links: `text-sm text-dark/50 hover:text-brand transition-colors duration-150`

### Icon System

**Librería oficial**: Lucide React (`lucide-react`). No usar otras librerías de iconos.

**Tamaños**

| Contexto | Clase | Tamaño | strokeWidth |
|----------|-------|--------|-------------|
| Dentro de feature card | `w-5 h-5` | 20px | 2 |
| Descarga en tarjeta PDF | `w-6 h-6` | 24px | 2.5 |
| Estado de éxito | `w-14 h-14` | 56px | 1.5 |
| Loading spinner | `w-4 h-4` | 16px | default |
| Error / not found | `w-12 h-12` | 48px | 1.5 |

**Contenedores de iconos**

| Contexto | Tamaño contenedor | Forma | Fondo |
|----------|-------------------|-------|-------|
| Feature card | `w-10 h-10` (40px) | `rounded-xl` | `bg-accent/15` |
| Descarga en PDF card | `w-12 h-12` (48px) | `rounded-full` | `bg-accent/10` |

**Resolución dinámica por nombre**

```typescript
import { resolveIcon } from '@/lib/icon-map'
const Icon = resolveIcon('Target') // Retorna el componente LucideIcon
// Fallback: AlertTriangle si el nombre no existe en el mapa
```

**Iconos disponibles en el sistema**: `Target`, `Briefcase`, `FileCheck`, `Download`, `Loader2`, `CheckCircle`, `AlertTriangle`, `MessageCircleWarning`, `PackageOpen`, `Clock`, `TrendingDown`, `ShieldAlert`, `Users`, `Zap`.

---

## 5. Layout Principles

### Spacing System
- **Base unit**: 4px (sistema Tailwind estándar).
- **Escala en uso**: 2, 3, 4, 5, 6, 8, 10, 16, 20px para gaps internos; 24, 32, 40, 64, 80, 96px para paddings de sección y separación entre bloques.
- **Padding tokens por contexto**:

| Contexto | Clases | Valor |
|----------|--------|-------|
| Botón default | `px-6 py-2.5` | 24 × 10px |
| Botón large | `px-8 py-4` | 32 × 16px |
| Botón small | `px-4 py-2` | 16 × 8px |
| Input de email | `px-6 py-4` | 24 × 16px |
| Tarjeta PDF | `p-10` | 40px todos los lados |
| Feature card | `p-8` | 32px todos los lados |
| Sección formulario | `p-10 md:p-16` | 40px mobile, 64px tablet+ |
| Contenedor email form | `p-2` | 8px |
| Header | `px-6 md:px-10 py-4` | 24/40 horizontal, 16 vertical |
| Footer | `px-6 md:px-10 py-8` | 24/40 horizontal, 32 vertical |
| Página principal | `px-6 md:px-10 py-16 md:py-24` | 24/40 horizontal, 64/96 vertical |
| Badge PDF | `px-4 py-1.5` | 16 × 6px |

### Grid & Container
- **Max content width**: `max-w-6xl` (1152px) para la página principal.
- **Hero text wrapper**: `max-w-3xl` (768px).
- **Hero subtitle**: `max-w-lg` (512px).
- **Feature cards grid**: `grid grid-cols-1 md:grid-cols-3 gap-4` — stack en mobile, 3 columnas desde tablet.
- **CTA section grid**: `grid md:grid-cols-2 gap-10 items-center` — stack en mobile, texto + form al lado en tablet+.
- **Estrategia mobile-first**: breakpoints Tailwind (`sm:` 640, `md:` 768, `lg:` 1024). No se usan `xl:` ni `2xl:`.

### Whitespace Philosophy

- **Gaps grandes entre secciones**: `gap-20` (80px) entre las secciones principales de la página. La narrativa se construye con respiración generosa entre bloques.
- **Densidad interna controlada**: dentro de cada componente, los gaps son de 3–6 (12–24px) — información cercana pero no apelmazada.
- **Padding vertical de sección escala con breakpoint**: `py-16 md:py-24` (64px → 96px). El desktop respira más que el mobile.
- **Separación footer**: `mt-16` (64px) desde el contenido previo + `border-t border-dark/10` — separación explícita sin romper el flujo.

### Border Radius Scale

| Token | Valor | Uso |
|-------|-------|-----|
| `rounded-sm` | 2px | Focus ring de links de navegación |
| `rounded-xl` | 12px | Inputs, contenedores de iconos en feature cards |
| `rounded-2xl` | 16px | Feature cards, contenedor del email form, override del botón CTA dentro del form |
| `rounded-3xl` | 24px | Tarjeta PDF, gradiente overlay de tarjeta PDF |
| `rounded-[2rem]` | 32px | Sección de formulario CTA |
| `rounded-full` | 9999px | Botones, badges, orbes decorativos, contenedores de iconos circulares |

---

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | Sin sombra, sin borde | Fondo de página (`bg-bg`), bloques de texto |
| Hairline (Level 1) | `border border-dark/5` o `border border-dark/10` | Tarjetas apenas marcadas, separadores (footer) |
| Header Lift (Level 2) | `shadow-sm` | Navbar sticky — elevación mínima para separar del contenido |
| Card Branded (Level 3) | `shadow-2xl shadow-brand/10` | Tarjeta PDF — elevación fuerte con tinte azul de marca |
| Section Branded (Level 4) | `0 25px 50px -12px rgba(40,99,173,0.25)` | Sección de formulario CTA — sombra más amplia y saturada |
| Inset (auxiliar) | `shadow-inner` | Contenedor del email form — efecto hundido para invitar a escribir |
| Focus (Accessibility) | `ring-2 ring-offset-2` + color contextual | Foco de teclado en todos los elementos interactivos |

**Shadow Philosophy**: Genzai rechaza la sombra gris neutra. El sistema tiñe las sombras con el color de marca (`shadow-brand/10`, `rgba(40,99,173,0.25)`) para reforzar identidad incluso en la elevación. Las sombras grandes (`shadow-2xl`, 50px blur) aparecen solo en los dos componentes más importantes comercialmente: la tarjeta PDF y la sección CTA. El resto del sistema vive en Flat/Hairline/Header Lift — jerarquía restringida que destaca los puntos de conversión.

### Decorative Depth
- Tarjeta PDF: gradiente radial interno (`rgba(40,99,173,0.07)` → transparente) para volumetría sutil sin sombra adicional.
- Sección CTA: orbe decorativo rojo (`rgba(227,38,54,0.1)`, 160×160px) en esquina inferior derecha — profundidad por capas de color, no por sombras.
- Sin bordes duros de sección: la separación entre bloques es por gap vertical (80px), no por líneas.

---

## 7. Responsive Behavior

### Breakpoints

| Nombre | Ancho mínimo | Cambios clave |
|--------|--------------|---------------|
| Mobile | 0px | Base mobile-first. Stack vertical, tipografía comprimida (`text-4xl` H1), paddings reducidos (`px-6 py-16`) |
| `sm:` | 640px | Email form pasa a horizontal, footer en fila distribuida |
| `md:` | 768px | Grids de 2-3 columnas, tipografía escalada (`text-5xl` H1, `text-2xl` H2), paddings ampliados (`px-10 py-24`) |
| `lg:` | 1024px | Título hero al tamaño máximo (`text-6xl`) |

No se usan `xl:` ni `2xl:` en el sistema actual.

### Touch Targets

- Botones default: altura efectiva ~42px (`py-2.5` + texto 14px) — justo por debajo del guideline iOS (44px). **Recomendación**: en contextos mobile-first o donde el botón sea la acción principal, usar `size="lg"` (altura ~56px) o ampliar el padding vertical a `py-3`.
- Botones large: altura ~56px (`py-4` + texto 18px) — amplio margen sobre guideline.
- Nav links: `text-sm` con `py-4` en el header → área táctil confortable (~48px efectivos).
- Inputs: `py-4` (16px vertical) con `text-base` → 48px+ efectivos, cómodos.
- Badges PDF: `py-1.5` — no son interactivos, no requieren target táctil.

### Collapsing Strategy
- **Tipografía hero**: `text-4xl` (36px mobile) → `text-5xl` (48px tablet) → `text-6xl` (60px desktop). Proporción preservada, nunca salta más de un paso.
- **Navegación**: horizontal por defecto. En viewports `< md:` (<768px), los links de navegación deben colapsar en un menú hamburguesa. **Propuesta de patrón** (pendiente validación):
  - Disparador: icono `Menu` de Lucide (`w-6 h-6`, color `text-dark`) alineado a la derecha.
  - Al abrir: icono cambia a `X`; panel de menú en `absolute top-full left-0 w-full bg-surface shadow-sm`.
  - Links dentro del panel: mismo token (`text-dark/70 hover:text-brand`), apilados con `flex flex-col gap-4 p-6`.
  - Animación: `initial={{ opacity: 0, y: -8 }}`, `animate={{ opacity: 1, y: 0 }}`, `transitions.smooth`.
  - Respeta `useReducedMotion()`.
- **Feature cards**: 3 columnas en `md:` → single column apilado en mobile.
- **CTA section**: 2 columnas (texto + form) en `md:` → stack vertical en mobile.
- **Email form interno**: input sobre botón en mobile → input + botón en línea desde `sm:`.
- **Footer**: stack centrado en mobile → fila distribuida con `justify-between` desde `sm:`.
- **Padding vertical de página**: `py-16` (64px) mobile → `py-24` (96px) desde `md:`.

### Image Behavior

> **[PROPUESTA]** El sistema actual solo documenta logos (SVG). Esta guía anticipa la incorporación de imágenes de contenido (screenshots, ilustraciones, fotografías).

- **Aspect ratios estándar**: 16:9 para screenshots y thumbnails de producto; 1:1 para avatares y assets decorativos; 4:5 para hero illustrations verticales.
- **Border radius**: heredar del contenedor. Si la imagen va dentro de una feature card (`rounded-2xl`), usar `rounded-xl` (12px) sobre la imagen para mantener anidación visual. Si reemplaza la cara de una card, usar el radio del contenedor con `rounded-t-2xl` para que encaje edge-to-edge en la parte superior.
- **Formato**: preferir AVIF con fallback WebP y JPEG. Vite los transpila automáticamente con `import img from '@/assets/foo.png'`.
- **Atributos obligatorios**: `loading="lazy"`, `decoding="async"`, `alt` descriptivo (no `alt=""` salvo que sea decorativa y puramente ornamental).
- **Ratio preservation**: usar `aspect-[16/9]` o similar en el contenedor junto con `object-cover` para evitar shift de layout durante la carga.
- **Bordes duplicados**: si el contenedor padre ya tiene `border border-dark/5` o `border border-dark/10`, no añadir borde a la imagen hija. Un solo borde por pila.
- **Sombras**: las imágenes dentro de cards no reciben sombra propia — la sombra es responsabilidad del contenedor.

---

## 8. Accessibility & States

### Focus System
- Todos los elementos interactivos reciben focus indicators visibles.
- **Botones**: `ring-2 ring-offset-2` — color del ring según contexto.
- **Nav links**: `ring-2 ring-brand rounded-sm` — focus ring con el color de marca.
- **Inputs**: `ring-2 ring-secondary` (`#2A2756`) — focus ring en azul oscuro.
- Navegación por teclado soportada en todos los componentes interactivos (botones, links, inputs).
- Sistema `focus-visible` en todos los casos — no se muestran anillos por click de ratón.

### Interactive States

**Botones**

| Estado | Efecto |
|--------|--------|
| Default | Estilos base de la variante |
| Hover | `scale(1.04) translateY(-1px)` + cambio de color de fondo |
| Active / Tap | `scale(0.96) translateY(0)` |
| Focus visible | `ring-2 ring-offset-2` (color contextual) |
| Disabled | `opacity-50 pointer-events-none` |

**Links de navegación**

| Estado | Efecto |
|--------|--------|
| Default | `text-dark/70` |
| Hover | `text-brand` con `transition-colors duration-150` |
| Focus visible | `ring-2 ring-brand rounded-sm` |

**Inputs**

| Estado | Efecto |
|--------|--------|
| Default | `bg-gray-50 border-transparent` |
| Focus | `ring-2 ring-secondary` |
| Disabled | Estilos nativos del browser |

**Formulario**

| Estado | Comportamiento visual |
|--------|----------------------|
| `idle` | Formulario visible. Input habilitado. Botón con texto configurable |
| `loading` | Input deshabilitado. Botón deshabilitado con spinner `Loader2` + texto "Enviando..." |
| `success` | Formulario reemplazado por icono `CheckCircle` (w-14 h-14) + título y subtítulo de éxito. Transición con `AnimatePresence` |
| `error` | Formulario visible (permite reintentar). Feedback visual adicional pendiente |

### Reduced Motion
Cada componente animado debe respetar `prefers-reduced-motion`:

```typescript
import { useReducedMotion } from 'motion/react'

const reduced = useReducedMotion()
const initial = reduced ? { opacity: 1, y: 0 } : { opacity: 0, y: 24 }
```

- Si `reduced === true`: el estado `initial` se iguala al `animate`, eliminando el movimiento.
- Las transiciones de estado (éxito, error) siguen usando fade (opacity), aceptable bajo reduced motion.
- Los hover effects de botones y tarjetas se aplican siempre (no causan problemas vestibulares).

### Color Contrast

Ratios WCAG 2.1 calculados con los tokens del sistema (fórmula de luminancia relativa estándar). Los colores con opacidad se evalúan tras blending sobre su fondo real.

| Combinación | Ratio | Normal | Grande (≥18pt o 14pt bold) | Notas |
|-------------|-------|--------|----------------------------|-------|
| Dark sobre BG (`#f0f8ff`) | 19.13:1 | **AAA** | AAA | Texto principal — excelente |
| Dark sobre Surface (`#ffffff`) | 20.53:1 | **AAA** | AAA | Texto sobre tarjetas — excelente |
| Dark @ 70% sobre BG | 8.03:1 | **AAA** | AAA | Texto secundario, nav links — muy bien |
| Dark @ 50% sobre BG | 3.85:1 | ❌ FAIL | AA | ⚠️ **Footer `text-sm text-dark/50` NO cumple AA en texto normal** |
| Dark @ 40% sobre BG/Surface/gray-50 | ~2.8:1 | ❌ FAIL | FAIL | Placeholder — WCAG exime placeholders, pero revisar |
| White sobre Brand (`#2863AD`) | 6.04:1 | **AA** | AAA | Botón primario — correcto |
| White sobre Accent (`#E32636`) | 4.57:1 | **AA** | AAA | Botón accent — justo por encima del umbral |
| White sobre Secondary (`#2A2756`) | 13.79:1 | **AAA** | AAA | Hover de botón primario — excelente |
| White sobre Dark (`#000022`) | 20.53:1 | **AAA** | AAA | Feature cards — excelente |
| White @ 80% sobre Brand | 4.52:1 | **AA** | AAA | Subtítulos CTA — cumple justo |
| White @ 70% sobre Brand | 3.84:1 | ❌ FAIL | AA | ⚠️ Si se usa para texto normal sobre brand, no pasa |
| White @ 60% sobre Dark | 7.30:1 | **AAA** | AAA | Descripciones en feature cards — excelente |
| Brand sobre BG (link en texto) | 5.63:1 | **AA** | AAA | Links — correcto |
| Accent sobre BG (texto accent) | 4.26:1 | ❌ FAIL | AA | ⚠️ **Badge PDF `text-xs text-accent` NO cumple AA — es texto muy pequeño** |

### Hallazgos críticos — requieren decisión

Tres combinaciones del sistema actual **no cumplen WCAG AA** para texto normal y conviene corregirlas antes de que escalen:

1. **Footer con `text-sm text-dark/50` (3.85:1)**
   Opciones: subir a `text-dark/60` (≈5:1) o aumentar a `text-base` para cualificar como texto grande. La primera es más limpia y no rompe el layout.

2. **Badge PDF con `text-xs text-accent` (4.26:1)**
   El texto es `uppercase tracking-widest`, lo que compensa algo perceptualmente, pero WCAG no lo contempla. Opciones: aumentar el peso a `font-extrabold`, oscurecer el accent solo en este contexto, o cambiar a `text-dark` con `bg-accent/10` de fondo (mejor contraste).

3. **Token `text-white/70` sobre brand (3.84:1)**
   Si no se usa en producción, simplemente no usarlo en contextos con fondo brand. Si se usa, sustituir por `text-white/80` (4.52:1, pasa AA justo) o `text-white` (AAA).

### Política sugerida

Añadir al Iteration Guide y al AGENTS.md: **antes de introducir un nuevo color o combinación, validar el ratio WCAG AA (4.5:1 para texto normal, 3:1 para texto grande).** Herramientas: WebAIM Contrast Checker, Stark (Figma plugin).

---

## 9. Agent Prompt Guide

### Quick Color Reference
- Primary CTA base: Brand (`#2863AD`) → hover Secondary (`#2A2756`)
- Accent CTA base: Accent (`#E32636`) → hover `#c92131`
- App background: BG / Alice Blue (`#f0f8ff`)
- Elevated surface: Surface (`#ffffff`)
- Heading & body text: Dark (`#000022`)
- Secondary text: `text-dark/70`
- Muted text: `text-dark/50`
- Placeholder: `text-dark/40`
- Hairline border: `border-dark/5` (cards) / `border-dark/10` (separadores)
- Focus ring (inputs): Secondary (`#2A2756`)
- Focus ring (nav): Brand (`#2863AD`)
- Card shadow (branded): `shadow-2xl shadow-brand/10`

### Example Component Prompts

Prompts listos para copiar y pegar en un agente de diseño/código:
- **"Create a hero section: H1 in Poppins 700, `text-4xl md:text-5xl lg:text-6xl`, `leading-tight tracking-tight`, color `#000022`, with one highlighted word in `text-accent` (`#E32636`). Subtitle in Roboto 400, `text-base md:text-lg`, `text-dark/70 leading-relaxed`, `max-w-lg`. Container `max-w-3xl` centered with `gap-6`. Animate with Motion: `initial={{opacity:0, y:24}}`, spring 300/24, delay 0.1s."**

- **"Design a feature card: background `#000022` (dark), `rounded-2xl` (16px), `p-8`. Layout `flex flex-col gap-4`. Top row `flex items-center gap-3`: icon container `w-10 h-10 rounded-xl bg-accent/15` with a Lucide icon `w-5 h-5 text-accent`, next to H3 in Roboto Condensed 700, `text-lg tracking-tight`, white. Description in Roboto 400, `text-sm text-white/60 leading-relaxed`."**

- **"Build a primary button: `.btn-primary` (background `#2863AD`, text white, hover `#2A2756`), `rounded-full`, `px-6 py-2.5 text-sm font-semibold`. Add Motion hover `scale(1.04) translateY(-1px)` and tap `scale(0.96)`, spring 400/20. Focus visible `ring-2 ring-offset-2`."**

- **"Create the CTA section: background `#2863AD`, `rounded-[2rem]` (32px), `p-10 md:p-16`. Custom shadow `0 25px 50px -12px rgba(40,99,173,0.25)`. Grid `md:grid-cols-2 gap-10 items-center`. Left column: title in Poppins 700 `text-2xl md:text-3xl tracking-tight text-white`, subtitle in Roboto `text-base md:text-lg text-white/80`. Right column: email form (white `rounded-2xl p-2 shadow-inner`, flex with input + accent button, `rounded-xl` button override). Decorative orb `w-40 h-40 rounded-full` `rgba(227,38,54,0.1)` absolute `-bottom-10 -right-10`."**

- **"Design the navigation header: sticky top, `z-50`, background white, `shadow-sm`, container `max-w-6xl mx-auto px-6 md:px-10 py-4`, flex between logo (`h-10 w-auto`) and nav links. Links in Roboto 500 `text-sm text-dark/70 hover:text-brand` with `focus-visible:ring-2 ring-brand rounded-sm`."**

### Iteration Guide
1. **El accent (`#E32636`) es solo para acción**: CTA de conversión, iconos interactivos, highlights de texto. Nunca como decoración gratuita.
2. **El fondo de aplicación es azul Alice (`#f0f8ff`), no blanco**: las superficies elevadas sí usan blanco puro para contrastar.
3. **Radios generosos**: `rounded-full` en elementos interactivos, `rounded-2xl`/`rounded-3xl` en contenedores. No usar radios pequeños salvo en focus rings.
4. **Tres familias, roles estrictos**: Poppins solo para display/H1/CTA title. Roboto Condensed para H2/H3/badges. Roboto para body/inputs. No mezclar.
5. **Sombras con tinte de marca**: `shadow-brand/10` en lugar de sombra gris neutra. Las sombras grandes se reservan para los 2-3 componentes más importantes comercialmente.
6. **Feature cards van sobre dark (`#000022`)**, no sobre blanco: contraste alto con iconos accent para destacar capacidades.
7. **Animaciones con presets centralizados** (`transitions.ts`): `spring` para entradas, `smooth` para transiciones de estado. Nunca valores ad-hoc.
8. **Solo animar `opacity` y `transform`**: mantener 60fps. Nunca `width`, `height`, `padding`, `margin`, `border`, `background-color`, `box-shadow`.
9. **Respetar siempre `useReducedMotion()`** en cualquier componente con Motion.
10. **`cn()` obligatorio** en cualquier componente que acepte `className` como prop.

---

## 10. Animations & Motion

> **Sección extendida fuera del estándar Stitch 9.** Se preserva porque el sistema Motion es un activo distintivo de Genzai. En sistemas Stitch puros, esta información se dispersaría dentro de los estados de cada componente.

### Librería
**Motion** v12+ (antes Framer Motion). Import obligatorio desde `motion/react`, nunca desde `framer-motion`.

### Presets de Transición

Definidos en `transitions.ts`. Reutilizar siempre, nunca valores ad-hoc.

```typescript
const transitions = {
  spring:       { type: 'spring', stiffness: 300, damping: 24 },
  springBouncy: { type: 'spring', stiffness: 500, damping: 15 },
  smooth:       { type: 'tween',  duration: 0.3,  ease: 'easeInOut' },
  slow:         { type: 'tween',  duration: 0.5,  ease: 'easeInOut' },
}
```

| Preset | Tipo | Comportamiento | Uso |
|--------|------|---------------|-----|
| `spring` | Spring | Fluido, sin rebote perceptible | Entradas de secciones, transiciones generales |
| `springBouncy` | Spring | Energético, rebote visible | Elementos lúdicos, notificaciones, badges |
| `smooth` | Tween | 300ms easeInOut | AnimatePresence, cambios de estado (idle ↔ éxito) |
| `slow` | Tween | 500ms easeInOut | Transiciones lentas, overlays, modales |

### Presets de Movimiento

```typescript
const fadeUp = {
  initial: { opacity: 0, y: 24 },
  animate: { opacity: 1, y: 0 },
}

const staggerContainer = {
  animate: { transition: { staggerChildren: 0.1 } },
}
```

### Animaciones por Componente

**Header — entrada al cargar**
```typescript
initial={{ opacity: 0, y: -16 }}
animate={{ opacity: 1, y: 0 }}
transition={{ type: 'spring', stiffness: 300, damping: 28 }}
```

**Hero — entrada al cargar**
```typescript
initial={{ opacity: 0, y: 24 }}
animate={{ opacity: 1, y: 0 }}
transition={{ ...transitions.spring, delay: 0.1 }}
```

**Feature Cards — entrada escalonada al scroll**
```typescript
// Contenedor
viewport={{ once: true, margin: '-60px' }}
variants={{ animate: { transition: { staggerChildren: 0.12, delayChildren: 0.1 } } }}

// Cada tarjeta
variants={{
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
}}
```

**CTA Section — entrada al scroll**
```typescript
initial={{ opacity: 0, y: 32 }}
whileInView={{ opacity: 1, y: 0 }}
viewport={{ once: true, margin: '-60px' }}
transition={{ ...transitions.spring, delay: 0.1 }}
```

**Botón — hover y tap**
```typescript
whileHover={{ scale: 1.04, y: -1 }}
whileTap={{ scale: 0.96, y: 0 }}
transition={{ type: 'spring', stiffness: 400, damping: 20 }}
```

**Tarjeta PDF — hover**
```typescript
whileHover={{ scale: 1.03, y: -4 }}
transition={{ type: 'spring', stiffness: 300, damping: 22 }}
```

**Estado de éxito del formulario — transición**
```typescript
initial={{ opacity: 0, scale: 0.9 }}
animate={{ opacity: 1, scale: 1 }}
exit={{ opacity: 0, scale: 0.9 }}
transition={transitions.smooth}
```
Usa `AnimatePresence mode="wait"` para transición limpia entre estados.

### Configuración de Viewport (scroll-triggered)

| Propiedad | Valor | Descripción |
|-----------|-------|-------------|
| `once` | `true` | La animación se ejecuta solo la primera vez que entra en viewport |
| `margin` | `'-60px'` | Se anticipa 60px antes del borde del viewport |

### Restricciones GPU
Solo animar `opacity` y `transform` (via `scale`, `y`, `x`, `rotate`).
**No animar**: `width`, `height`, `padding`, `margin`, `border`, `background-color`, `box-shadow`.

---

## Changelog de reestructuración

> **Notas para el equipo sobre qué cambió vs. el prototipo original**

**Se reorganizó** (contenido preservado, solo recolocado):
- Colores: ahora agrupados por rol (Primary / Brand Secondary / Neutral / Interactive / Shadows) en lugar de por origen (principales / derivados / hovers).
- Tipografía: tabla de jerarquía reconstruida por **rol tipográfico** (Display Hero, Section Heading, Body…) en lugar de por componente — así agentes y diseñadores pueden reusar estilos sin buscar el componente original.
- Espaciado + Bordes + Radios: fusionados en "Layout Principles" (§5).
- Sombras: promovidas a sección propia "Depth & Elevation" (§6) con tabla de niveles y philosophy paragraph — alineado con Stitch.
- Componentes: reorganizados en formato Stitch (bg / text / padding / radius / border / states / use).
- Iconografía: movida dentro de §4 como "Icon System" (subsección de componentes).
- Estados de UI: consolidados en §8 "Accessibility & States".
- Animaciones: preservadas como §10 fuera del estándar Stitch por ser activo distintivo.

**Se separó a `AGENTS.md`** (archivo nuevo):
- CSS global (Tailwind v4 + `@theme` + `@layer components`).
- Utilidad `cn()`.
- Stack técnico y versiones.
- Convenciones de código (imports, alias, TypeScript, derivación de estado, JSX condicional).
- Patrones de componente (CVA, Motion, resolución dinámica de iconos).
- Reglas y anti-patrones (checklist Do / Don't).
- Assets de marca.

Razón: estos contenidos son de **implementación**, no de diseño. El repo awesome-design-md establece que `DESIGN.md` es para agentes de diseño y `AGENTS.md` para agentes de código. Mantener los dos archivos sincronizados cuando se añada/modifique un token.

**Se añadió** (propuestas listas para validar con el equipo):
- §1 Visual Theme & Atmosphere — redactado desde los tokens reales. Listo para reescribir con voz de marca cuando exista.
- §2 Semantic Accents — propuesta de success / warning / error / info con sus derivados `@/10` para bg, color base para text, `@/20` para border.
- §3 OpenType Features — recomendación de activar `lnum` en display y heading.
- §3 Typography Principles — 4 principios destilados del uso real.
- §5 Whitespace Philosophy — inferido de los gaps documentados.
- §7 Touch Targets — calculado desde paddings reales, con recomendación de mejora en botón default.
- §7 Collapsing Strategy — patrón completo de hamburger menu con tokens Genzai (disparador, panel, animación, reduced motion).
- §7 Image Behavior — guía forward-looking (aspect ratios, formato, atributos, borde único por pila).
- §8 Color Contrast — ratios WCAG reales calculados para 20 combinaciones, con **3 hallazgos críticos** que requieren decisión del equipo (ver sección).
- §9 Agent Prompt Guide completo (Quick Color Reference + 5 Example Prompts + Iteration Guide de 10 puntos).

**Decisiones críticas pendientes para la próxima versión**

La auditoría de contraste (§8) reveló tres combinaciones del sistema actual que no cumplen WCAG AA para texto normal. Resolverlas antes de que el sistema escale:

1. `text-sm text-dark/50` en el footer (3.85:1).
2. `text-xs text-accent` en el badge PDF (4.26:1).
3. `text-white/70` sobre brand si se usa (3.84:1).

Otras decisiones que el equipo debe tomar:
- ¿Se aceptan los semantic accents propuestos o se eligen otros tonos?
- ¿Se adopta el `error` como token nuevo (`#DC2626`) o se reutiliza `accent`?
- ¿Se activa `lnum` en display/heading?
- ¿Se refuerza el botón default a `py-3` en mobile?
- ¿Se adopta el patrón de hamburger menu propuesto o ya hay uno en producción no documentado?

**Huecos que quedan**

Ninguno estructural. Todas las secciones del estándar Stitch están cubiertas. Los marcadores `[PROPUESTA]` que quedan en el documento son material listo para validar, no huecos sin resolver.
