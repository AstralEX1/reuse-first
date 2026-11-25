# Code, packages, templates, infrastructure

Checked 2026-11-19. `{q}` = URL-encoded query.
- **No key:** works with a plain GET.
- **Auth:** needs a token.
- **Web:** HTML only.
- **Blocked:** bot wall; use a browser tool or a `site:` web search.

## Contents
1. Code hosting and code search
2. Package registries
3. Vetting a chosen package
4. Templates, starters, ready apps
5. Infrastructure and editor extensions
6. Automation workflows
7. Q&A and snippets
8. Dead or moved

## 1. Code hosting and code search

| Source | How to search | Signals |
|---|---|---|
| GitHub repos | `https://api.github.com/search/repositories?q={q}+stars:>500+pushed:>2026-01-01+archived:false&sort=stars` (no key, 10 req/min). CLI: `gh search repos "{q}" --stars ">500" --sort stars --json fullName,stargazersCount,pushedAt` | stars, pushed_at, license, archived, open issues |
| GitHub qualifiers | `stars:>N forks:>N pushed:>YYYY-MM-DD language:X topic:X license:mit archived:false template:true in:name,description,readme org:X` | — |
| GitHub code search | `gh search code "{q}" --language ts --json repository,path` (auth; the REST API has no regex) | stars of matching repos |
| GitHub trending | `https://github.com/trending/{lang}?since=weekly` (web) | — |
| grep.app | MCP server `https://mcp.grep.app`, tool `searchGitHub` (query, language[], repo, path, useRegexp), no key. The web page is blocked. Best for "how do real projects call this API" | — |
| Sourcegraph | `https://sourcegraph.com/.api/search/stream?q=context:global+{q}+lang:go+count:20` (SSE, no key; also `type:repo`, `type:symbol`) | repoStars |
| GitLab | `https://gitlab.com/api/v4/projects?search={q}&order_by=star_count` (no key) | star_count, last_activity_at |
| Codeberg | `https://codeberg.org/explore/repos?q={q}&sort=moststars` (web; the API returns 429 to anonymous calls) | — |
| Debian Code Search | `https://codesearch.debian.net/search?q={q}&literal=1` (web) | — |
| Awesome lists | `https://awesome.ecosyste.ms/api/v1/lists?topic={t}`; `gh search repos "awesome {topic}" --sort stars`; raw README of `sindresorhus/awesome` | stars, last commit |

## 2. Package registries

All of these work without a key.

| Registry | Search | Signals |
|---|---|---|
| npm | `https://registry.npmjs.org/-/v1/search?text={q}&size=20` (`keywords:x`, `author:x` work) | weekly/monthly downloads, dependents (in the response) |
| PyPI | **No search API**, and the HTML search sits behind a bot challenge. Discover with GitHub (`language:python`) or a `site:pypi.org {q}` web search. Metadata: `https://pypi.org/pypi/{name}/json`. Downloads: `https://pypistats.org/api/packages/{name}/recent` | releases, downloads |
| crates.io | `https://crates.io/api/v1/crates?q={q}&per_page=20` (send a User-Agent); also `https://lib.rs/search?q={q}` | recent_downloads |
| Go | `https://pkg.go.dev/v1/search?q={q}` (official JSON API) | importedByCounts |
| Maven | `https://search.maven.org/solrsearch/select?q={q}&rows=20&wt=json` | versionCount |
| Packagist (PHP) | `https://packagist.org/search.json?q={q}` | downloads, favers |
| RubyGems | `https://rubygems.org/api/v1/search.json?query={q}` | downloads |
| NuGet | `https://azuresearch-usnc.nuget.org/query?q={q}&take=20` | totalDownloads, verified |
| pub.dev (Dart) | `https://pub.dev/api/search?q={q}`, then `/api/packages/{name}/score` | pub points, likes |
| Hex (Elixir) | `https://hex.pm/api/packages?search={q}&sort=recent_downloads` | downloads |
| JSR | `https://api.jsr.io/packages?query={q}` | score |
| Swift | `https://swiftpackageindex.com/search?query={q}` (web) | stars |
| Best of JS | `https://bestofjs-static-api-v2.vercel.app/projects.json` (about 2k JS projects with star trends; undocumented) | star trend |

## 3. Vetting a chosen package

| Tool | How to use it |
|---|---|
| deps.dev | `https://api.deps.dev/v3/systems/{npm\|pypi\|go\|maven\|cargo\|nuget}/packages/{name}`, then `/versions/{v}`: dependencies, advisories, OpenSSF Scorecard |
| ecosyste.ms | `https://packages.ecosyste.ms/api/v1/registries/{registry}/packages/{name}` (send a non-browser User-Agent) |
| npm downloads | `https://api.npmjs.org/downloads/point/last-week/{a},{b}` compares several packages; web view at `https://npm-compare.com/{a},{b}` |
| Snyk | `https://security.snyk.io/package/{npm\|pip\|golang}/{name}` |

## 4. Templates, starters, ready apps

| Source | How to search |
|---|---|
| Vercel Templates | `curl -H "Accept: text/markdown" "https://vercel.com/templates?search={q}"` returns a markdown list |
| GitHub template repos | `gh search repos "{q}" -- template:true stars:>200` |
| create-* CLIs | `npm create vite@latest`, `npx create-next-app`, `npm create astro`, `npx create-t3-app`. Find more with npm `keywords:starter keywords:{framework}`. Clone any repo as a template: `npx giget gh:{owner}/{repo}` |
| Railway | `https://railway.com/deploy?q={q}` (2000+ one-click templates) |
| Netlify, Render, Cloudflare | `https://www.netlify.com/templates/`, `https://render.com/templates`, the `cloudflare/templates` repo |
| Boilerplate directories | boilerplatelist.com, boilerplatehunt.com |
| Self-hosted apps | `https://awesome-selfhosted.net/tags/{tag}.html`; per-app YAML in `awesome-selfhosted/awesome-selfhosted-data`; `https://selfh.st/apps`; one-click installs: Coolify services, CapRover one-click-apps, DigitalOcean Marketplace |
| Open-source alternatives to a SaaS | `https://openalternative.co/alternatives/{product}`, `https://opensourcealternative.to/alternativesto/{product}`, `https://alternativeto.net/software/{product}/?license=opensource` (WebFetch works, curl gets 403) |
| Product Hunt | `https://www.producthunt.com/search?q={q}` (WebFetch only) |
| Show HN (launches of tools and products, most link to a repo) | `https://hn.algolia.com/api/v1/search?tags=show_hn&query={q}&hitsPerPage=20` (no key); drop `tags=show_hn` to find discussions and comparisons |
| Habr (Russian-language write-ups that usually link the repo) | `https://habr.com/ru/search/?q={q}&target_type=posts` (web) |
| Paid scripts with source (CodeCanyon / Envato) | Blocked to bots: use a web search `site:codecanyon.net {q}`. Worth a pass for table-stakes modules (booking, CRM, LMS, admin panels, SaaS starters); check license, last update and support before recommending |

## 5. Infrastructure and editor extensions

| Source | Search (no key) | Signals |
|---|---|---|
| Docker Hub | `https://hub.docker.com/v2/search/repositories/?query={q}&page_size=20` | is_official, pull_count |
| Artifact Hub (Helm, operators) | `https://artifacthub.io/api/v1/packages/search?ts_query_web={q}&kind=0` | verified, official, security report |
| Terraform | `https://registry.terraform.io/v1/modules/search?q={q}`, `/v1/providers?q={q}` | downloads, verified |
| OpenTofu | `https://api.opentofu.org/registry/docs/search?q={q}` | — |
| Ansible Galaxy | `https://galaxy.ansible.com/api/v3/plugin/ansible/search/collection-versions/?keywords={q}` | downloads |
| Open VSX | `https://open-vsx.org/api/-/search?query={q}&size=20` | downloadCount, rating |
| VS Code Marketplace | POST `https://marketplace.visualstudio.com/_apis/public/gallery/extensionquery` with `{"filters":[{"criteria":[{"filterType":10,"value":"{q}"},{"filterType":8,"value":"Microsoft.VisualStudio.Code"}],"pageSize":20,"sortBy":4}],"flags":914}` (undocumented) | installs, rating |
| GitHub Actions | `https://github.com/marketplace?type=actions&query={q}` (web). Gauge real usage with `gh search code "uses: {owner}/{action}"` | verified creator |

## 6. Automation workflows

| Source | How to use it |
|---|---|
| n8n | `https://api.n8n.io/api/templates/search?search={q}&rows=20` (about 14k workflows, no key). Importable JSON: `https://api.n8n.io/api/templates/workflows/{id}`. Signals: totalViews, price (0 = free), verified creator |
| Zapier | `https://zapier.com/templates`, browse only (`?q=` does not filter) |
| Make | Cloudflare-blocked |

## 7. Q&A and snippets

| Source | How to search |
|---|---|
| Stack Overflow | `https://api.stackexchange.com/2.3/search/advanced?q={q}&site=stackoverflow&sort=votes&order=desc` (about 300 calls a day without a key). Check the answer date: old answers go stale |
| Rosetta Code | `https://rosettacode.org/w/api.php?action=query&list=search&srsearch={q}&format=json`: the same algorithm in many languages |

## 8. Dead or moved (don't recommend)

| Source | Status |
|---|---|
| Openbase | gone |
| Snyk Advisor | moved to `security.snyk.io/package/...` |
| npms.io | still answers, but its data is frozen |
| libraries.io | needs a login and a key |
| searchcode.com | now per-repo analysis only |
| grep.app web | blocked; use its MCP server |
| pkg.go.dev `/v1beta` | redirects to `/v1` |
| Best of JS v1 API | frozen since 2024 |
| LibHunt, npmtrends, Socket, Make | bot-walled |
