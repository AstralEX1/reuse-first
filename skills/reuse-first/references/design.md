# Design and UI: components, inspiration, design systems, assets

Checked 2026-11-19. `{q}` is the URL-encoded query.

Status terms:
- **Web:** the HTML works with a plain fetch.
- **JS:** a plain fetch gets an empty app shell.
- **Blocked:** bot wall; use a browser tool or a `site:` web search.

## Contents
1. Copy-paste components and registries
2. Inspiration galleries
3. Design systems and patterns
4. Icons, fonts, illustrations, colors, motion
5. Dead or moved

## 1. Copy-paste components and registries

| Source | How to search | License |
|---|---|---|
| shadcn registries | Index of 593 third-party registries with health scores: `https://ui.shadcn.com/r/registries.json`. CLI: `npx shadcn@latest search @magicui -q "{q}"`, then `view` / `add @ns/item`. MCP: `npx shadcn@latest mcp init --client claude`. Directory UI: `/docs/directory` | MIT for shadcn; others vary |
| 21st.dev (12k+ React/Tailwind components) | Search as markdown: `https://21st.dev/community/components/s/{q-slug}.md` (for example `pricing-table`). Component: `https://21st.dev/@{author}/components/{slug}.md`. 21st MCP: `https://21st.dev/api/mcp` (`search` is free, `get_component` is paid). Installing needs an API key | per component, often unknown: check before using |
| Magic UI (animated marketing components) | `https://magicui.design/r/registry.json`, namespace `@magicui`, `/llms.txt` | MIT (Pro under EULA) |
| Aceternity UI | `https://ui.aceternity.com/registry/registry.json`, namespace `@aceternity` | use in end products allowed; no reselling |
| coss ui (formerly Origin UI; Base UI + Tailwind) | `https://coss.com/ui/r/registry.json`, `/ui/llms.txt` | open source |
| React Bits (1,278 animated components) | `https://reactbits.dev/r/registry.json`, namespace `@react-bits` | MIT + Commons Clause: fine in products, no reselling |
| Animate UI, Kokonut UI | `/r/registry.json` on each site | MIT (Animate UI + Commons Clause) |
| More registries listed in registries.json | @shadcnblocks (mostly paid), @tailark, @cult-ui, @motion-primitives, @kibo-ui, @diceui, @reui, @smoothui, @lucide-animated | varies |
| tweakcn (shadcn themes) | `https://tweakcn.com/r/themes/registry.json`; install with `npx shadcn add https://tweakcn.com/r/themes/{name}.json` | Apache-2.0 |
| No React | DaisyUI `https://daisyui.com/llms.txt`; HyperUI `https://www.hyperui.dev/components/marketing/{category}`; Preline `https://preline.co/blocks/marketing/{block}/`; Flowbite `https://flowbite.com/blocks/marketing/{block}/` (curl with a browser UA) | MIT / free (Flowbite Pro paid) |
| v0 templates | `https://v0.app/templates/{category}` (e.g. `dashboards`; `?q=` doesn't filter) | per template |
| uiverse.io | blocked | MIT |
| Tailwind Plus | closed to new customers since 2026-09 | commercial |

## 2. Inspiration galleries

These are references only: the screenshots belong to the products shown, so never copy their assets.

| Source | How to search |
|---|---|
| Mobbin (about 620k app screens and flows) | Web: `https://mobbin.com/explore/web/screens/{pattern}`. MCP: `https://api.mobbin.com/mcp` (paid plan, OAuth) |
| Refero | MCP: `https://api.refero.design/mcp` (paid); the site is JS-only |
| SaaS Landing Page | `https://saaslandingpage.com/?s={q}` |
| Awwwards | `https://www.awwwards.com/websites/?text={q}` |
| One Page Love | `https://onepagelove.com/?s={q}` |
| Minimal Gallery | `https://minimal.gallery/tag/{q}/` |
| Page Flows | `https://pageflows.com/{web\|ios\|android}/flows/{flow}/` (search doesn't filter; browse) |
| Recent (formerly Godly) | `https://recent.design`, by category |
| Dribbble, Behance, Land-book, Lapa Ninja | blocked |
| Figma Community | JS-only |

## 3. Design systems and patterns

| Source | Address |
|---|---|
| component.gallery | `https://component.gallery/components/{name}/` shows how one component (tabs, combobox, toast…) is built across dozens of design systems |
| Design system catalogues | Adele `https://adele.uxpin.com/`, `https://designsystemsrepo.com/design-systems/`, `https://designsystems.surf`, Storybook showcase `https://storybook.js.org/showcase` |
| Open Props (MIT) | design tokens as CSS: `https://cdn.jsdelivr.net/npm/open-props/open-props.min.css` |
| Awesome lists | `birobirobiro/awesome-shadcn-ui`, `aniftyco/awesome-tailwindcss`, `alexpate/awesome-design-systems` |

## 4. Icons, fonts, illustrations, colors, motion

| Asset | Source and how to search |
|---|---|
| Icons | Iconify (280 sets, 555k icons): `https://api.iconify.design/search?query={q}&limit=32&prefixes=lucide,tabler`; SVG at `/{prefix}/{name}.svg`; sets at `/collections`. Common sets: `lucide` (ISC), `heroicons`, `ph` (Phosphor), `tabler` (MIT). Lucide tags: `https://lucide.dev/api/tags` |
| Fonts | Google Fonts: `https://fonts.google.com/metadata/fonts` (all families, unofficial JSON); CSS `https://fonts.googleapis.com/css2?family={Family}:wght@400;700&display=swap`. Fontshare: `https://api.fontshare.com/v2/fonts?q={q}` (free for commercial use) |
| Illustrations | unDraw: `https://undraw.co/search/{q}` (commercial use, no attribution; no redistributing packs). Storyset: `https://storyset.com/search?q={q}` (free tier needs attribution) |
| Colors | Coolors: `https://coolors.co/palettes/trending`. Realtime Colors: `https://www.realtimecolors.com/?colors={text}-{bg}-{primary}-{secondary}-{accent}` previews a palette on a sample site |
| Animations | LottieFiles: `https://lottiefiles.com/free-animations/{q}`; MCP at `https://mcp.lottiefiles.com/mcp` (OAuth). Motion: `https://motion.dev/examples?search={q}` (some need Motion+) |
| 3D, Rive | Spline community and the Rive marketplace (both JS-only) |

## 5. Dead or moved (don't recommend)

| Source | Status |
|---|---|
| Tailwind Plus (ex-Tailwind UI) | closed to new customers 2026-09-09 |
| Origin UI | now coss ui (coss.com/ui); the old version lives at coss.com/origin |
| Godly | now Recent (recent.design) |
| 21st "Magic MCP" | now 21st MCP; old keys reset |
| v0.dev | now v0.app; "community" became `/templates` |
| Rive community | now `/marketplace` |
| Preline `/examples` | now `/blocks` |
| uiverse GitHub mirror, gztchan/awesome-design | stale since 2024 |
