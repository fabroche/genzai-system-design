# Genzai — AGENTS.md

Documento de referencia para **agentes de código** (Claude, Cursor, Copilot) y para desarrolladores que trabajen sobre el codebase de Genzai. Define **cómo construir** proyectos que cumplen el sistema de diseño.

**Relación con DESIGN.md:**
- `DESIGN.md` → **cómo debe lucir** (colores, tipografía, componentes, espaciado). Lo lee un agente de diseño.
- `AGENTS.md` → **cómo construirlo** (stack, setup, patrones de código, convenciones). Lo lee un agente de código.

Los dos archivos son complementarios y deben mantenerse sincronizados: si se añade un token en DESIGN.md, se refleja aquí en §2.2. Si se añade una nueva convención de código aquí, no impacta en DESIGN.md.

---

## 1. Stack & Versions

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| React | 19+ | UI |
| TypeScript | 5.x | Tipado estático |
| Vite | 8+ | Bundler + dev server |
| Tailwind CSS | **v4** | Estilos — `@theme` en CSS, **sin** `tailwind.config.js` |
| Motion | 12+ | Animaciones — import desde `'motion/react'`, **nunca** desde `'framer-motion'` |
| class-variance-authority | 0.7+ | Variantes de componentes UI |
| clsx | latest | Composición condicional de clases |
| tailwind-merge | latest | Resolución de conflictos de clases Tailwind |
| lucide-react | latest | Iconografía |

> El sistema está construido específicamente sobre **Tailwind v4**. No degradar a v3 — el patrón `@theme` en CSS no funciona en v3.

---

## 2. Project Setup

### 2.1. Estructura de `index.css`

Orden obligatorio de los bloques:

```css
/* 1. Fuentes de Google Fonts (antes de Tailwind para que las variables estén disponibles) */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@700&family=Roboto+Condensed:wght@400;700&family=Roboto:wght@300;400&display=swap');

/* 2. Tailwind v4 */
@import "tailwindcss";

/* 3. Tokens del tema (mapeo 1:1 con DESIGN.md §2 y §3) */
@theme {
  --color-brand:     #2863AD;
  --color-accent:    #E32636;
  --color-dark:      #000022;
  --color-secondary: #2A2756;
  --color-bg:        #f0f8ff;
  --color-surface:   #ffffff;

  --font-display: 'Poppins', sans-serif;
  --font-heading: 'Roboto Condensed', sans-serif;
  --font-body:    'Roboto', sans-serif;
}

/* 4. Estilos base globales */
@layer base {
  html {
    font-family: var(--font-body);
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-rendering: optimizeLegibility;
    color: var(--color-dark);
    background-color: var(--color-bg);
  }
  body { min-height: 100vh; }
}

/* 5. Variantes de botón como clases CSS reutilizables */
@layer components {
  .btn-primary { background-color: var(--color-brand); color: #fff; }
  .btn-primary:hover { background-color: var(--color-secondary); }

  .btn-accent { background-color: var(--color-accent); color: #fff; }
  .btn-accent:hover { background-color: #c92131; }

  .btn-outline {
    background-color: transparent;
    color: var(--color-brand);
    border: 2px solid var(--color-brand);
  }
  .btn-outline:hover { background-color: var(--color-brand); color: #fff; }
}
```

### 2.2. Mapeo design tokens → código

Cualquier cambio en los valores de color o tipografía de DESIGN.md debe reflejarse aquí. Los tokens CSS (`--color-brand`, `--font-display`, etc.) generan automáticamente clases Tailwind (`bg-brand`, `text-brand`, `font-display`, etc.) en v4.

**Nota sobre custom fonts en Tailwind v4**: para aplicar familias tipográficas, usar `style={{ fontFamily: 'var(--font-display)' }}` directamente en el elemento. Tailwind v4 no genera utilidades automáticas del tipo `font-display` a partir de tokens custom.

---

## 3. Code Conventions

### 3.1. Utilidad `cn()` — obligatoria

Todo componente que acepte `className` como prop debe componer sus clases con `cn()`:

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

```typescript
// Uso en componentes
import { cn } from '@/lib/utils'

export function Card({ className, ...props }: CardProps) {
  return (
    <div
      className={cn('rounded-2xl bg-surface p-8', className)}
      {...props}
    />
  )
}
```

Razón: `tailwind-merge` resuelve conflictos entre clases (`p-8` vs `p-4`) respetando la última, en vez de aplicar ambas.

### 3.2. Imports y alias

- Usar alias `@/*` para todo import interno del proyecto:
  ```typescript
  import { Button } from '@/components/ui/Button'
  import { cn } from '@/lib/utils'
  import logo from '@/assets/genzai-logo-rectangular.svg'
  ```
- Motion **solo** desde `'motion/react'`:
  ```typescript
  import { motion, useReducedMotion, AnimatePresence } from 'motion/react'
  ```
  **Nunca** `from 'framer-motion'` — la librería se renombró.
- No usar template literals para clases dinámicas de Tailwind:
  ```typescript
  // ❌ MAL — el JIT no las detecta
  className={`text-${color}-500`}

  // ✅ BIEN — mapa explícito
  const colorMap = { brand: 'text-brand', accent: 'text-accent' } as const
  className={colorMap[color]}
  ```

### 3.3. TypeScript

- Definir interfaces explícitas para props de componentes:
  ```typescript
  interface ButtonProps extends React.ComponentProps<'button'> {
    variant?: 'primary' | 'accent' | 'outline'
    size?: 'sm' | 'default' | 'lg'
  }
  ```
- **Prohibido** usar `any`. Si no se sabe el tipo, usar `unknown` y estrechar.
- Extender tipos nativos con `React.ComponentProps<'element'>` cuando el componente envuelve un elemento HTML.

### 3.4. Estado: derivar en render, no en `useEffect`

```typescript
// ❌ MAL
const [fullName, setFullName] = useState('')
useEffect(() => { setFullName(`${first} ${last}`) }, [first, last])

// ✅ BIEN
const fullName = `${first} ${last}`
```

`useEffect` solo para efectos externos (fetch, subscripción, manipulación del DOM fuera de React), nunca para derivar estado.

### 3.5. Renderizado condicional en JSX

Usar ternario explícito con `null`, no `&&`:

```typescript
// ❌ MAL — si count === 0, renderiza el número 0
{count && <Badge count={count} />}

// ✅ BIEN
{count > 0 ? <Badge count={count} /> : null}
```

---

## 4. Component Patterns

### 4.1. Variantes con `class-variance-authority` (CVA)

Patrón estándar para componentes con múltiples variantes (botones, badges, alertas):

```typescript
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@/lib/utils'

const buttonVariants = cva(
  // Clases base (siempre presentes)
  [
    'inline-flex items-center justify-center rounded-full font-semibold',
    'transition-colors duration-150',
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
    'disabled:pointer-events-none disabled:opacity-50',
    'cursor-pointer select-none',
  ],
  {
    variants: {
      variant: {
        primary: 'btn-primary',
        accent: 'btn-accent',
        outline: 'btn-outline',
      },
      size: {
        sm: 'px-4 py-2 text-xs',
        default: 'px-6 py-2.5 text-sm',
        lg: 'px-8 py-4 text-lg',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'default',
    },
  }
)

interface ButtonProps
  extends React.ComponentProps<'button'>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```

Las variantes de color (`primary`, `accent`, `outline`) se mapean a las clases `.btn-*` definidas en `@layer components` (§2.1). Esto permite que los hovers y estados vivan en CSS, manteniendo el componente limpio.

### 4.2. Motion / animaciones

**Presets centralizados en `transitions.ts`** — nunca valores ad-hoc:

```typescript
// src/lib/transitions.ts
export const transitions = {
  spring:       { type: 'spring', stiffness: 300, damping: 24 },
  springBouncy: { type: 'spring', stiffness: 500, damping: 15 },
  smooth:       { type: 'tween',  duration: 0.3,  ease: 'easeInOut' },
  slow:         { type: 'tween',  duration: 0.5,  ease: 'easeInOut' },
} as const

export const fadeUp = {
  initial: { opacity: 0, y: 24 },
  animate: { opacity: 1, y: 0 },
} as const

export const staggerContainer = {
  animate: { transition: { staggerChildren: 0.1 } },
} as const
```

**Reglas de uso:**
- Solo animar `opacity` y `transform` (`scale`, `y`, `x`, `rotate`). Estas propiedades son GPU-accelerated. **Nunca** animar `width`, `height`, `padding`, `margin`, `border`, `background-color`, `box-shadow`.
- Para SVGs (iconos), envolverlos en `<div>` antes de animar con Motion — Motion no anima directamente sobre elementos SVG sin wrapper.
- Para transiciones de estado con `AnimatePresence`, no envolver el contenedor en `overflow-hidden` — corta la animación de salida.

**Respeto de reduced motion — obligatorio en todo componente animado:**

```typescript
import { motion, useReducedMotion } from 'motion/react'

export function HeroSection() {
  const reduced = useReducedMotion()

  return (
    <motion.section
      initial={reduced ? { opacity: 1, y: 0 } : { opacity: 0, y: 24 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ ...transitions.spring, delay: 0.1 }}
    >
      {/* ... */}
    </motion.section>
  )
}
```

Patrón: si `reduced === true`, el estado `initial` se iguala al `animate` — desaparece el movimiento pero el componente sigue visible.

### 4.3. Resolución dinámica de iconos

Los iconos se resuelven por nombre (string) desde un mapa centralizado, con fallback:

```typescript
// src/lib/icon-map.ts
import {
  Target, Briefcase, FileCheck, Download, Loader2, CheckCircle,
  AlertTriangle, MessageCircleWarning, PackageOpen, Clock,
  TrendingDown, ShieldAlert, Users, Zap,
  type LucideIcon,
} from 'lucide-react'

const iconMap: Record<string, LucideIcon> = {
  Target, Briefcase, FileCheck, Download, Loader2, CheckCircle,
  AlertTriangle, MessageCircleWarning, PackageOpen, Clock,
  TrendingDown, ShieldAlert, Users, Zap,
}

export function resolveIcon(name: string): LucideIcon {
  return iconMap[name] ?? AlertTriangle
}
```

Razón: permite que los datos (p. ej. feature cards desde CMS o JSON) usen nombres de icono como strings sin acoplar el componente a imports estáticos.

---

## 5. Rules Checklist

### ✅ Hacer

- [ ] Usar `cn()` en todo componente con prop `className`.
- [ ] Importar Motion desde `'motion/react'`.
- [ ] Usar `@theme` en `index.css` para tokens (Tailwind v4).
- [ ] Ternario `condición ? <Componente /> : null` en JSX.
- [ ] `useReducedMotion()` en componentes animados.
- [ ] Derivar estado en el render, no en `useEffect`.
- [ ] Envolver SVGs en `<div>` antes de animar con Motion.
- [ ] Definir interfaces TypeScript explícitas para props.
- [ ] Usar alias `@/*` para imports internos.
- [ ] Usar nombres semánticos para tokens de color (brand, accent, etc.).
- [ ] Centralizar presets de animación en `transitions.ts`.

### ❌ No hacer

- [ ] `&&` para render condicional en JSX.
- [ ] Importar desde `'framer-motion'` (usar `'motion/react'`).
- [ ] Crear `tailwind.config.js` (Tailwind v4 usa `@theme` en CSS).
- [ ] Usar `any` en tipos TypeScript.
- [ ] Usar Inter u otras fuentes distintas a Poppins, Roboto, Roboto Condensed.
- [ ] Animar propiedades que no sean `opacity` y `transform`.
- [ ] Poner `overflow-hidden` en wrappers de `AnimatePresence`.
- [ ] Usar template literals para clases dinámicas de Tailwind.
- [ ] Usar React Hook Form para un solo input.
- [ ] Definir valores de animación ad-hoc (usar presets de `transitions.ts`).

---

## 6. Assets

| Asset | Archivo | Formato | Uso |
|-------|---------|---------|-----|
| Logo rectangular | `genzai-logo-rectangular.svg` | SVG | Header / Navbar |
| Logo redondo | `genzai-logo-redondo.svg` | SVG | Tarjeta PDF, elementos decorativos |

Ubicación en el proyecto: `src/assets/`.

Import vía alias:

```typescript
import logo from '@/assets/genzai-logo-rectangular.svg'
import logoRedondo from '@/assets/genzai-logo-redondo.svg'
```

Para uso en `<img>`:

```tsx
<img src={logo} alt="Genzai" className="h-10 w-auto" />
```

Para uso como fondo o manipulación programática, importar como componente con `?react` de Vite:

```typescript
import Logo from '@/assets/genzai-logo-rectangular.svg?react'
// <Logo className="h-10 w-auto text-brand" />
```
