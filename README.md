# pagespeed-fix

A [Claude Code](https://claude.com/claude-code) skill that audits a URL with [Google PageSpeed Insights](https://pagespeed.web.dev/) and applies concrete speed fixes to the current working directory.

Detects your stack (Next.js, Vite, Astro, SvelteKit, Nuxt, WordPress, or plain HTML), maps each failing Lighthouse audit to a remediation recipe, produces a ranked plan with file paths + proposed changes, and — after you approve — applies the edits and re-runs PSI to verify.

## What it fixes

- **LCP** — entrance animations that start at `opacity: 0`, lazy-loaded LCP images, render-blocking CSS chains, third-party `@import`s on the critical path
- **Payload** — legacy JS polyfills (browserslist tightening, Next.js polyfill-module alias), unused JavaScript, unused CSS
- **Images** — oversized `sizes`, missing `width`/`height`, PNG/JPG where AVIF/WebP would do, missing `priority` / `fetchpriority` on the LCP image
- **Fonts** — third-party `fonts.googleapis.com` injections, missing preloads, `font-display` gaps
- **Third-party** — chat widgets, video embeds, analytics that load synchronously and can be gated on first user interaction
- **Network hygiene** — unused `<link rel="preconnect">`, missing preconnects, redirect chains
- **Build config** — `browserslist`, `tsconfig target`, `vite.build.target`

Every audit Lighthouse surfaces has an entry in [`audits.md`](./audits.md); per-stack recipes live in [`playbooks.md`](./playbooks.md).

## Install

```bash
git clone https://github.com/collindjohnson/pagespeed-fix.git ~/.claude/skills/pagespeed-fix
```

That's it. Restart Claude Code (or start a new session) and `/pagespeed-fix` will appear in the available skills list.

## Usage

```
/pagespeed-fix <url>                       # audit mobile, produce plan, wait for approval
/pagespeed-fix <url> --strategy desktop    # desktop audit
/pagespeed-fix <url> --strategy both       # both; plan from the worst-scoring audits
/pagespeed-fix <url> --apply               # skip the approval gate, edit + rebuild + verify
/pagespeed-fix                             # no URL → infer from repo config
```

Example:

```
> /pagespeed-fix https://example.com

stack: nextjs (next.config.ts)
mobile: Perf 62 | LCP 3.9s | CLS 0.04 | TBT 680ms | TTFB 280ms

Plan:
| # | audit                       | category         | savings | file                       |
|---|-----------------------------|------------------|---------|----------------------------|
| 1 | largest-contentful-paint... | LCP critical path| ~2.0s   | app/globals.css:113        |
| 2 | legacy-javascript           | Payload          | ~14 KiB | next.config.ts, package.json |
| 3 | uses-responsive-images      | Images           | ~48 KiB | components/ClientLogos.tsx |
...

Apply these fixes? (yes / pick / no)
```

On approval, the skill edits files, re-runs `typecheck` / `build`, re-fetches PSI, and emits before/after deltas. It never commits — you review the diff and commit yourself.

A run report is written to `.pagespeed-fix/<timestamp>.md` in your project (gitignored automatically).

## Google PageSpeed API key (optional, recommended)

Without a key, PSI is rate-limited to roughly 1 request per second, shared across everyone hitting it from your IP. Adding a free key bumps this to 400 queries per 100 seconds per user and 25,000 per day — plenty even for aggressive use.

**Get one:** <https://console.cloud.google.com/apis/credentials>

1. Pick or create a project
2. _Create credentials_ → _API key_
3. (Recommended) _Edit API key_ → _API restrictions_ → _Restrict key_ → check _PageSpeed Insights API_

**Install the key** — one of two options:

**Option A: environment variable** (shell-wide, persists across sessions)

```bash
echo 'export GOOGLE_PAGESPEED_API_KEY="AIza..."' >> ~/.zshrc   # or ~/.bashrc
source ~/.zshrc
```

**Option B: local `.env` file** (scoped to this skill, no shell config needed)

```bash
echo 'GOOGLE_PAGESPEED_API_KEY=AIza...' > ~/.claude/skills/pagespeed-fix/.env
chmod 600 ~/.claude/skills/pagespeed-fix/.env
```

The skill checks the env var first, then the `.env` file, then falls back to anonymous. The `.env` file is gitignored.

## Design

- **Plan-first.** Every fix is surfaced before it's applied. Some remediations (tightening `browserslist`, aliasing polyfill-module, enabling `experimental.inlineCss`) have non-obvious blast radius; a reviewable plan is the difference between "useful" and "catastrophic."
- **Skill is prompt, not code.** There's no bundled runtime, no install step beyond `git clone`, no version to keep in sync. Claude does the work with the tools it already has.
- **Verification closes the loop.** Re-running PSI after edits is what turns this from "checklist of advice" into "measurable improvement."

## Contributing

Real-world fixes that aren't in the playbook yet are the most valuable contribution. If `/pagespeed-fix` buckets an audit as `investigate` (not in `audits.md`), open a PR adding the row — include the audit id, what you did, and the stack.

## License

MIT — see [LICENSE](./LICENSE).

## Credits

Built with [Claude Code](https://claude.com/claude-code). Inspired by hand-cranking PSI reports one too many times.
