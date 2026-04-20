# PSI audit → remediation map

Consulted by `SKILL.md` step 4. Key is the Lighthouse audit `id` as it appears in `lighthouseResult.audits`. Columns:

- **Category** — where the audit lands in the plan grouping (`LCP critical path`, `Payload reduction`, `Images`, `Fonts`, `Third-party`, `Build config`, `Advisory`).
- **Fix strategy** — the general remediation action. Stack-specific recipes live in `playbooks.md`.
- **Stack notes** — concrete mechanisms per stack when they differ.
- **Verify** — how to know the fix landed.

If an audit id is not in the table, bucket it `Advisory` for the current run and extend this file after the session.

## LCP critical path

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `largest-contentful-paint-element` | Identify the element. If it has entrance animation starting at `opacity:0`, switch to transform-only (`translateY`/`scale`) keyframes so paint fires immediately. If it's an `<img>`, add `fetchpriority="high"` and preload it. | Next.js: `priority` prop on `next/image`. Generic: `<link rel="preload" as="image">`. | LCP time drops; the element's opacity is `1` from first paint. |
| `lcp-lazy-loaded` | Remove `loading="lazy"` from the LCP image; it must be eager. | All | PSI stops flagging; LCP improves. |
| `render-blocking-resources` | For each blocking CSS/JS: inline critical, defer the rest, or gate third-party widgets on interaction so their `@import`s leave the critical path. | Next.js: `experimental.inlineCss` for critical Tailwind. Generic: inline `<style>` for above-fold styles, move the rest to `<link rel="preload" as="style" onload="this.rel='stylesheet'">`. | `render-blocking-resources` savings ≈ 0 ms. |
| `network-dependency-tree-insight` / `critical-request-chains` | Flatten the chain: remove CSS `@import`, preconnect to any origin still on the critical path, preload the LCP asset. | All | Max critical-path latency drops. |
| `server-response-time` | Advisory only — typically infra. Flag slow routes; suggest converting dynamic routes to SSG/ISR where the content allows. | Next.js: move route to `generateStaticParams` / `revalidate`. Nuxt/SvelteKit: prerender. | TTFB <600 ms server-side. |

## Payload reduction

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `legacy-javascript` | Tighten `browserslist` to evergreen browsers so transpilers stop emitting polyfills. For Next.js specifically, also alias the hard-coded polyfill bundle (`next/dist/build/polyfills/polyfill-module`) to an empty stub — the browserslist change alone does not remove it. | Next.js: `turbopack.resolveAlias` in `next.config.ts`. Vite: `build.target: 'es2022'`. Astro: `vite.build.target`. Nuxt: `vite.build.target`. | `legacy-javascript` wasted bytes ≈ 0 KiB in post-run PSI. |
| `unused-javascript` | Dynamic-import heavy or below-fold components; split vendor chunks; remove unused imports flagged by the bundler analyzer. | Next.js: `next/dynamic({ ssr: false })` for non-critical client components. Vite: `import()` for route-level splits. | `unused-javascript` savings drop; initial JS payload shrinks. |
| `unused-css-rules` | Trust Tailwind's JIT purge by confirming `content`/source globs cover all template directories; remove dead CSS modules; drop unused Tailwind plugins. | Tailwind 4: make sure `@source` / implicit detection sees all files. | `unused-css-rules` savings <10 KiB. |
| `duplicated-javascript` | Check for multiple versions of the same lib (`react`, `lodash`) via `npm ls` / `bun pm ls`; de-duplicate. | All | Audit passes. |
| `total-byte-weight` | Compound fix — typically resolves when the above three do. Only act if still failing after others. | All | Transfer size <1.6 MB. |

## Images

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `uses-responsive-images` | Tighten `sizes` attribute to actual display width. If Lighthouse is choosing too large a variant, extend the available sizes array so a tighter slot exists. Lower `quality` for decorative imagery. | Next.js: `sizes` prop + `images.imageSizes` in `next.config.*` (the default skips 192/224, which is why tiny logos land on 256/384). Generic: `<picture>`/`srcset` with explicit widths. | Per-image `est. savings` drops to <5 KiB. |
| `uses-optimized-images` | Re-export source files to WebP/AVIF. Lossy for photos, lossless for logos. | All | Source file size drops by 50–80 %. |
| `modern-image-formats` | Serve AVIF when supported, WebP fallback, JPG/PNG last. | Next.js: already handled by `next/image` if source is modern. Generic: `<picture>` with multiple `<source>`. | Audit passes. |
| `offscreen-images` | Add `loading="lazy"` and explicit `width`/`height` to below-fold images. | Next.js: skip — `next/image` handles it except when `priority` is set. | Audit passes. |
| `unsized-images` | Always provide `width` and `height` (or aspect-ratio CSS) to prevent CLS. | All | CLS <0.1. |
| `efficient-animated-content` | Convert GIFs to MP4/WebM. | All | Source is no longer `.gif` for flagged items. |

## Fonts

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `font-display` | Use `font-display: swap` (or `optional` for hero fonts). Self-host Google Fonts instead of linking `fonts.googleapis.com` — the `@import` adds a render-blocking CSS chain. | Next.js: `next/font/google` self-hosts automatically; ensure third-party widgets aren't importing Google Fonts separately. Generic: `@font-face` with local woff2. | No `fonts.googleapis.com` on the critical path. |
| `preload-fonts` | Preload the one or two woff2 files used above-the-fold; skip others. | Next.js: `next/font` handles this. Generic: `<link rel="preload" as="font" crossorigin>`. | Font request does not appear as a late dependency of LCP. |
| `font-size` | Body text ≥ 12 px (mobile usability audit). Usually a Tailwind config / typography issue. | All | Audit passes. |

## Third-party

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `third-party-summary` | For each heavy origin, evaluate: needed above the fold? If no, gate mount on first interaction (scroll, pointermove, touchstart, keydown) or IntersectionObserver. Common offenders: chat widgets (Intercom, Drift, Crisp), video embeds (YouTube), scheduling (Cal.com, Calendly), analytics (GTM loaded synchronously), ad tags. | React: `useEffect` + `addEventListener(..., { once: true })` gating a `useState`-driven mount. Plain HTML: `<script>` dynamically inserted in an `addEventListener` callback. | Third-party main-thread time drops; widget's requests no longer show on critical path. |
| `third-party-facades` | Replace embed with a static facade (poster image + play button); hydrate on click. | YouTube: `lite-youtube-embed`. Intercom: custom launcher button that inserts the Intercom script on click. | Audit passes; facade HTML is well under 5 KiB. |
| `bootup-time` / `mainthread-work-breakdown` | Often resolved by the deferral above. Also check for synchronous GTM / Segment snippets. | All | Main-thread total <3 s on mid-tier mobile. |

## Network / connection hygiene

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `uses-rel-preconnect` | Add `<link rel="preconnect" crossorigin>` for origins actually used on first paint. Remove preconnects flagged as unused — they cost a connection and don't help. | Next.js: `<head>` in `app/layout.tsx` or page-level. | No "Unused preconnect" warnings; listed "Preconnect candidates" moves to "Preconnected origins." |
| `uses-rel-preload` | Preload the LCP image and/or hero woff2. Don't preload everything — four entries max. | All | LCP element loads before first paint. |
| `redirects` | Resolve redirect chains; update internal links to final URL. | All | Redirect chain depth ≤ 1. |
| `uses-http2` | Advisory — CDN/server config. | All | Infra check. |
| `uses-long-cache-ttl` | Advisory — server headers. Suggest `Cache-Control: public, max-age=31536000, immutable` for hashed assets. | Next.js: handled automatically for `_next/static`. Generic: update server config. | Audit passes. |

## Layout stability

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `cumulative-layout-shift` | Find shifting elements via `layout-shift-elements` details; add `width`/`height` or `aspect-ratio`. Reserve space for dynamically-inserted content (banners, cookie notices, embeds). | All | CLS <0.1. |
| `non-composited-animations` | Animate only `transform` and `opacity`; avoid animating `width`/`height`/`top`/`left`. | All | Audit passes. |

## Build config

| Audit id | Fix strategy | Stack notes | Verify |
|---|---|---|---|
| `uses-text-compression` | Enable gzip or brotli on server / CDN. | Infra — advisory. | Text assets served with `content-encoding: br` or `gzip`. |
| `no-document-write` | Remove `document.write` from any inline scripts. | All | Audit passes. |

## Advisory (flag only, do not auto-fix)

`time-to-first-byte` (infra), `viewport` (meta tag sanity check — almost always already present in a framework), `csp-xss`, `geolocation-on-start`, `notification-on-start`, `deprecations`, `errors-in-console`, `charset`, `doctype`, `html-has-lang`, `meta-description`. Report these in the plan but do not propose an automatic edit.
