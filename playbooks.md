# Stack-specific playbooks

Consulted by `SKILL.md` steps 5 and 8. Pick the section matching the stack detected in step 2. Each section lists the concrete mechanisms for the remediation strategies in `audits.md`.

All code snippets are reference shapes — adapt to the target repo's actual file names, import paths, and existing config.

---

## nextjs

Detect via `next.config.{ts,js,mjs}`. Check `package.json` → `dependencies.next` for the major version; recipes below target **Next.js 14–16 (App Router, Turbopack-default in 16)**. Flag Pages Router by the presence of `pages/_document.*` — a few recipes differ.

### Build config

**Tighten `browserslist`** — drops a portion of legacy transforms. Add to `package.json`:
```json
"browserslist": [
  "chrome >= 94",
  "edge >= 94",
  "firefox >= 92",
  "safari >= 15.4"
]
```
Caveat: the four `Array.prototype.at`, `Object.hasOwn`, etc. fixes land at Safari 15.4 — don't go lower if you care about the `legacy-javascript` audit.

**Alias the hard-coded polyfill bundle** (Next 16 with Turbopack still ships `@next/polyfill-module` inlined into every client bundle, ~14 KiB, even with a modern browserslist). In `next.config.ts`:
```ts
turbopack: {
  resolveAlias: {
    'next/dist/build/polyfills/polyfill-module': './lib/empty-polyfill.js',
  },
},
```
And create `lib/empty-polyfill.js` with a single line: `// stub replacing @next/polyfill-module`. For webpack-mode builds (Next 14/15 or Next 16 without `turbopack: {}`), use the `webpack` hook with `config.resolve.alias` instead — Turbopack ignores webpack config and vice-versa.

**Upgrade `tsconfig.json` `target`** — only affects DX/type-checking in modern Next, but helpful when mixing libraries:
```json
"target": "ES2022"
```

### Images

**Extend `images.imageSizes`** — default is `[16, 32, 48, 64, 96, 128, 256, 384]`; the 128→256 gap forces tiny logos onto oversized variants. Add intermediate slots:
```ts
images: {
  imageSizes: [16, 32, 48, 64, 96, 128, 192, 224, 256, 384],
},
```

**Per-component `sizes` + `quality`** — `sizes` must describe the *rendered CSS width*, not the source. For a logo that renders at ~120 px:
```tsx
<Image src={src} alt={name} width={w} height={h} sizes="120px" quality={60} />
```

**Mark the LCP image `priority`** — `next/image` otherwise defers it:
```tsx
<Image src="/hero.webp" alt="" priority fetchPriority="high" />
```

### LCP entrance animations

Common cause of `largest-contentful-paint-element` flags: the LCP text is inside a CSS animation that starts at `opacity: 0`. Keep the slide-in but drop the fade:
```css
/* Before: @keyframes fadeSlideUp { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; ... } } */
/* After — transform only, element is visible from first paint: */
@keyframes slideUp { from { transform: translateY(16px); } to { transform: translateY(0); } }
.animate-fade-slide-up { animation: slideUp 0.6s ease both; }
```

### Third-party deferral

Gate widgets (chat, scheduling, AEO, GTM, etc.) on first interaction so their CSS/font requests never appear on the critical path:
```tsx
'use client'
import dynamic from 'next/dynamic'
import { useEffect, useState } from 'react'

const Widget = dynamic(() => import('some-widget').then(m => ({ default: m.Widget })), { ssr: false })

export function GatedWidget() {
  const [mount, setMount] = useState(false)
  useEffect(() => {
    if (mount) return
    const events: (keyof WindowEventMap)[] = ['scroll', 'pointermove', 'touchstart', 'keydown']
    const trigger = () => { setMount(true); cleanup() }
    const cleanup = () => { events.forEach(e => window.removeEventListener(e, trigger)); clearTimeout(timer) }
    events.forEach(e => window.addEventListener(e, trigger, { passive: true, once: true }))
    const timer = setTimeout(trigger, 15000)
    return cleanup
  }, [mount])
  return mount ? <Widget /> : null
}
```
The 15 s fallback ensures the widget does eventually load for real users who don't interact. Lighthouse's audit window closes well before that.

### Preconnects

Remove preconnects Lighthouse flags as "Unused preconnect" — they cost a connection for no benefit. Common offender: Sanity / Contentful preconnects copied from docs into root layout when the homepage doesn't hit those origins. Add them only on routes that actually fetch from the origin at first paint.

### Fonts

`next/font/google` already self-hosts and sets `font-display: swap`. If `fonts.googleapis.com` still shows on the critical path, a third-party widget is injecting `@import url(https://fonts.googleapis.com/...)` into a `<style>` tag. The deferral pattern above removes that from the critical path.

### Render-blocking CSS

Try `experimental.inlineCss: true` to inline critical CSS in the SSR'd HTML (Next 15+). Monitor: this inflates the HTML document weight, so only a net win if it removes a ≥200 ms CSS request.

### Example config shape (composite)

```ts
// next.config.ts
const nextConfig: NextConfig = {
  turbopack: {
    resolveAlias: {
      'next/dist/build/polyfills/polyfill-module': './lib/empty-polyfill.js',
    },
  },
  images: {
    imageSizes: [16, 32, 48, 64, 96, 128, 192, 224, 256, 384],
  },
  experimental: {
    inlineCss: true,
  },
}
```

---

## vite

Detect via `vite.config.{ts,js,mjs}` (and not `astro.config.*` or `svelte.config.*`).

### Build config

**`build.target`** — drops legacy transforms:
```ts
export default defineConfig({
  build: { target: 'es2022' },
})
```

**Modern module preload** — enabled by default in Vite 4+; confirm `build.modulePreload: { polyfill: false }` if the polyfill audit flags `vite/modulepreload-polyfill`.

### Images

No built-in equivalent of `next/image`. Use `vite-imagetools` or `unplugin-image-optimizer` for responsive srcsets. For logos / static assets, pre-process to WebP/AVIF with a short Node script at build time:
```bash
npx @squoosh/cli --webp '{quality:70}' public/logos/*.png
```

### Render-blocking / third-party

Same interaction-gated pattern as Next.js — Vite has no framework opinion here. For route-level splitting, use `React.lazy()` + `Suspense` (or framework equivalent).

---

## astro

Detect via `astro.config.{ts,js,mjs}`.

### Images

Use `astro:assets`:
```astro
---
import { Image } from 'astro:assets'
import heroImg from '../assets/hero.png'
---
<Image src={heroImg} alt="" widths={[400, 800, 1200]} sizes="(max-width: 800px) 100vw, 1200px" format="avif" />
```

### Hydration

Astro's default is zero JS. For interactive components, pick the smallest `client:*` directive that works:
- `client:visible` for below-fold widgets (IntersectionObserver gate).
- `client:idle` for after-idle hydration.
- `client:only` for components that require no SSR.

Replace `client:load` with `client:visible` wherever the component is not above the fold — usually a free LCP win.

### Build target

`vite.build.target` passthrough:
```ts
export default defineConfig({
  vite: { build: { target: 'es2022' } },
})
```

---

## sveltekit

Detect via `svelte.config.{js,ts}`.

### Prerender

Prefer prerender over SSR for static content — flips TTFB to CDN-fast:
```ts
// +page.ts
export const prerender = true
```

### Images

Use `@sveltejs/enhanced-img` for responsive variants:
```svelte
<enhanced:img src="./hero.png?enhanced" alt="" sizes="min(1280px, 100vw)" />
```

### Build target

`vite.build.target` in `vite.config.ts`, same as above.

---

## nuxt

Detect via `nuxt.config.{ts,js}`.

- **`@nuxt/image`** for responsive images (`<NuxtImg>`).
- **`routeRules`** to prerender / ISR routes: `routeRules: { '/': { prerender: true } }`.
- **Tighten Vite target:** `vite: { build: { target: 'es2022' } }` inside `nuxt.config`.
- Defer third-party scripts with `useScript()` from Nuxt Scripts module, which includes IntersectionObserver and idle-time triggers out of the box.

---

## wordpress

Detect via `wp-config.php` at project root.

Most perf wins are plugin / server config, not direct code edits. Flag these in the plan and suggest:
- **Convert images** via the Media Library with a plugin like `webp-express` or `imagify`.
- **Defer JS** via `async`/`defer` attributes — can be done via `wp_enqueue_script( ..., [], null, true )` and filters, or via a plugin.
- **Unload unused plugins' assets** per-page with `Asset Cleanup` or equivalent.
- **Enable page caching** via WP Rocket / LiteSpeed / W3 Total Cache.
- **CDN + Brotli** at the hosting / Cloudflare layer.

Treat most edits as `advisory` unless the user explicitly asks for code-level changes in `wp-content/themes/<theme>`.

---

## generic (static HTML, unknown stacks)

Detect when no framework marker matches.

### Images

```html
<picture>
  <source type="image/avif" srcset="/img/hero-480.avif 480w, /img/hero-960.avif 960w" sizes="(max-width: 600px) 100vw, 960px">
  <source type="image/webp" srcset="/img/hero-480.webp 480w, /img/hero-960.webp 960w" sizes="(max-width: 600px) 100vw, 960px">
  <img src="/img/hero-960.jpg" alt="" width="960" height="540" loading="lazy" decoding="async">
</picture>
```
LCP image: drop `loading="lazy"` and add `fetchpriority="high"` + a `<link rel="preload" as="image">` in `<head>`.

### Scripts

```html
<!-- Defer non-critical: -->
<script src="/js/analytics.js" defer></script>

<!-- Gate on interaction: -->
<script>
  ['scroll','pointermove','touchstart','keydown'].forEach(e =>
    addEventListener(e, () => {
      const s = document.createElement('script')
      s.src = 'https://widget.example.com/embed.js'
      document.head.appendChild(s)
    }, { once: true, passive: true })
  )
</script>
```

### CSS

Inline critical CSS in `<style>` in `<head>`, load the rest async:
```html
<link rel="preload" as="style" href="/css/main.css" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/css/main.css"></noscript>
```

### Fonts

Self-host — don't rely on `fonts.googleapis.com`. `@font-face` with `font-display: swap`, preload the primary:
```html
<link rel="preload" as="font" type="font/woff2" href="/fonts/inter-variable.woff2" crossorigin>
```

### Preconnect / preload

Max four `preconnect` entries. Each should be provably used on the critical path — otherwise remove.

---

## When the stack is ambiguous

A repo can match multiple markers (e.g., an Astro repo contains `vite.config.ts` because Astro is Vite-based). The detection order in `SKILL.md` step 2 resolves this: check Next → Nuxt → Astro → SvelteKit → Vite. The first match wins.

For monorepos with multiple apps, require `<url>` to be specified and resolve the app directory by matching the URL against each app's config. If still ambiguous, ask the user which workspace to target.
