# AGENTS.md

Website on Cloudflare Workers with static assets: Svelte 5 frontend +
optional thin co-located API (server routes → the same Worker). This is the
template for every site, dashboard, and site-attached backend.

## Architecture rules

- **Backend logic that exists to serve this site lives HERE** as SvelteKit
  server routes (`+page.server.ts`, `src/routes/api/*/+server.ts`) — it all
  compiles into the one Worker. Do not create a separate backend for form
  handling, D1 reads, or thin API glue.
- **Secrets are read via `requireSecret()` in `src/lib/server/env.ts`**
  (`$env/dynamic/private`), never `platform.env`. `platform.env` in dev only
  sees `.dev.vars` and wrangler `vars` - not the process env - so code that
  reads secrets off it gets `undefined` under `just dev`'s `op run`. The
  `$env/dynamic/private` seam is what makes one code path work for both
  `op run` locally and the Worker's secret bindings in production. Bindings
  (D1, R2, KV) stay on `platform.env`.
- **Calling another of the account's workers.dev Workers** (a scoped
  service API such as Life Data) over `fetch()` fails with Cloudflare error
  1042 unless `wrangler.jsonc` sets
  `"compatibility_flags": ["global_fetch_strictly_public"]`.
- Heavier Python work (AI pipelines, scraping, long jobs) does NOT belong
  here — that's Modal or the mac mini (see the `infra` skill).
- Bindings (D1, R2, KV, cron triggers) are declared in `wrangler.jsonc` —
  that file IS the IaC. Access them via `platform.env` (typed in
  `worker-configuration.d.ts`; regenerate with `bun run gen`).
  - Resources wrangler references but doesn't create are provisioned by
    idempotent ensure-scripts that read the declaration straight from
    `wrangler.jsonc`: **`scripts/cf-r2.py`** creates any missing bucket named
    in `r2_buckets`, **`scripts/cf-d1.py`** any missing database in
    `d1_databases` (then tells you the `database_id` to paste; schema lives
    in `migrations/*.sql`, applied by CI with
    `wrangler d1 migrations apply <name> --remote` before the deploy step),
    **`scripts/cf-queues.py`** any missing queue named under
    `queues.producers` / `queues.consumers` / their `dead_letter_queue`s
    (`wrangler deploy` does not create queues - it fails on a missing one),
    **`scripts/cf-kv.py`** any missing KV namespace in `kv_namespaces`
    (title `<worker name>-<binding lowercased>`; paste the id it reports).
    All four take `--dry-run` / `--parse-only` and never delete. Delete the
    script for a resource kind the site doesn't use. Local dev needs no
    provisioning — miniflare fakes bindings in `.wrangler/state/`.
- **Zone/edge config that wrangler DOESN'T manage — HSTS, WAF/rate-limit
  rules, DNS records, Access policies — is declarative-via-SCRIPTS, never
  Terraform.** When a site needs one, add an idempotent `scripts/cf-*.py`
  (reads the CF API token + zone id from 1Password, PUT/PATCHes the setting)
  plus a `just cf-*` recipe. The script IS the declarative source of truth —
  the intended settings read straight off it. Terraform is overkill for
  Cloudflare and drags back state files. Don't scaffold this until a site
  actually needs it. (See the `infra` skill.)
- Scheduled work attached to this site → [`triggers.crons`](https://developers.cloudflare.com/workers/configuration/cron-triggers/)
  in wrangler.jsonc (free) — though Modal cron is the house default for
  standalone jobs.
- **Who is this site for? That picks the auth, and it is not a close call:**
  - **Just Alex, or a handful of named people** (internal dashboards, admin
    panels, personal tools) → **Cloudflare Access**. It runs at the edge
    BEFORE the Worker, so unauthorized requests never execute or bill, and
    the app itself stays auth-free - no login UI, no session table, no user
    model. Free ≤50 users.
  - **Real end users signing themselves up** → **Better Auth** in the Worker
    (D1 as the auth DB). Only when accounts are a product feature.
  - Never roll custom auth, and never reach for Better Auth to gate a
    personal-only app - a user table for an audience of one is the
    definition of overkill.
  - **Tailnet-only access is not achievable at Cloudflare** - tailnet IPs
    never reach CF's edge and cellular is CGNAT, so there is nothing to
    allowlist. Don't try. Access with a 1-month session is the closest thing
    to "just let me in": you log in once, then it's invisible for a month.
    (A dashboard that genuinely only ever needs to be reachable from the
    tailnet doesn't belong on CF at all - that's `tailscale serve` on the
    mac mini.)
- Provision Access with **`scripts/cf-access.py`** (idempotent, same
  declarative-via-script rule as above - never the dashboard):

  ```bash
  scripts/cf-access.py --name <site> --domain <site>.example.com --email you@example.com
  ```

  Repeat `--email` per person, `--domain` per hostname (add
  `'*-<site>.<subdomain>.workers.dev'` to cover Workers preview URLs too).
  `--dry-run` prints the plan without touching anything. Re-running
  converges - it is the source of truth for who can reach the site.
  - Human browser sign-in defaults to a Cloudflare account or email one-time
    PIN, with a one-month application session. Enable both methods to let
    the same browser reuse an eligible organization sign-in across apps.
  - Machine callers (CI smoke tests, cron pokes) use Access **Service
    Tokens** (`CF-Access-Client-Id`/`CF-Access-Client-Secret` headers), not
    a human policy.
  - **Every private site is also a homescreen app** (the template ships the
    manifest, icons, and iOS metas - see Site basics), and its manifest and
    apple-touch-icon are fetched WITHOUT cookies, so Access blocks them and
    the iOS icon degrades to a letter monogram. Always pass **`--pwa`** for a
    private site - it adds a second Bypass app covering exactly those asset
    paths (non-sensitive; everything else stays protected). `app.html`
    already carries `crossorigin="use-credentials"` on the manifest `<link>`;
    after a change, delete + re-add the homescreen app (iOS snapshots the
    icon at add-time). `--public-path /api/foo` (repeatable) adds more
    cookie-less paths to that bypass app - a machine-polled status flag, a
    webhook.
  - A machine caller that needs THROUGH Access (a job pushing data, a poller
    that must read protected routes) gets an Access **service token**, not
    an app-level secret: `--service-token "<site> - <caller>"` creates it
    once (client id + secret printed ONCE - store them in the caller's own
    1Password vault, e.g. the machine vault) and attaches it as a
    `non_identity` policy. The caller sends `CF-Access-Client-Id` /
    `CF-Access-Client-Secret` headers; the app still has zero auth code.

## Credentials and resource ownership

- Each project owns its Worker, storage resources, project vault and CI
  credential. Record owned resources and approved service APIs here during
  setup. Access another app's data through its scoped service API, not that
  app's backing database or bucket credentials.
- Set `NAME` to the project slug. Create the empty Worker first using
  operator access. `scripts/provision.py` resolves its stable tag and mints
  an account API token named `<slug>-deploy` with Individual Workers Editor
  on that Worker alone. Missing Workers fail closed. Select the account with
  `CLOUDFLARE_ACCOUNT_ID` when the operator sees multiple accounts.
- `CF_PROVISION_TOKEN` optionally supplies the operator's minting credential;
  otherwise the provisioner reads the operator's configured 1Password item.
  The operator credential stays outside the project's CI/runtime secrets.
- Existing D1/R2 bindings do not inherently need direct storage permissions
  on the deployment token. Add permissions only for operations the project
  actually performs, such as D1 migrations. Restrict any necessary zone
  permissions to the project's zone; Wrangler may need Workers Routes Read
  to inspect routes during a Custom Domain deployment. Occasional DNS,
  Access, storage creation and zone administration use separate operator
  credentials kept outside the vault read by CI.
- Provisioning always mints a distinct token and leaves existing tokens
  active. Store the replacement, deploy with it, verify the required
  operation and a harmless denied operation, then retire the predecessor
  by provider ID. Never delete a working token to reuse its display name.
- Credential checks use fake HTTP only:
  `uv run --with httpx python scripts/test_provision.py`.

## Stack

Bun (never npm) · SvelteKit + Svelte 5 runes · Tailwind v4 ·
shadcn-svelte (+ bits-ui) · vitest · prettier. Config note: there is no `svelte.config.js` — adapter and compiler
options live in `vite.config.ts` inside the `sveltekit()` plugin.

## UI conventions

- **Components: shadcn-svelte** (styled copy-paste over the Bits UI headless
  layer). The core set lives in `src/lib/components/ui/` — that code is OURS:
  edit it freely, restyle it, never treat it as a vendored dependency. Add
  more with `bunx shadcn-svelte@latest add <component>` (config in
  `components.json`; zinc base, `nova` style). Behavior/a11y fixes arrive via
  `bun update bits-ui` — the styling layer never auto-updates.
- ALL design tokens (colors, fonts, spacing, radii) go in the `@theme` block
  in `src/routes/layout.css`. Components consume tokens, never raw values.
  shadcn-svelte's semantic tokens (`--primary`, `--radius`, …) are defined in
  the `:root`/`.dark` blocks there — retheme a project by editing those, not
  the component files.
- Icons: Tabler ONLY, via `@tabler/icons-svelte` (already a dependency; browse
  at tabler.io/icons or icones.js.org) — never emojis or generic unicode.
  Import as components: `import { IconChevronRight } from '@tabler/icons-svelte'`.
  shadcn-svelte components render Lucide internally (`@lucide/svelte` stays a
  dependency for that) — same 24px/2px visual language, so the UI still reads
  as one icon set. Full standard in the global `icons` skill.

## Site basics (SEO, titles, favicon, https)

- **Every route renders `<Seo title description [image]>`**
  (`src/lib/components/seo.svelte`) - it emits the title, meta description,
  Open Graph, and twitter-card tags in one place. Head basics live on pages,
  not the layout - a layout title duplicates when a page adds its own. Give
  `image` a 1200x630 banner path once the site has one (link unfurls in
  iMessage/Slack/Discord depend on it).
- **Favicon: required, designed per the `icons` skill** ("A project's own
  icon": subject + function, composed from the sets, never stock). Replace
  `src/lib/assets/favicon.svg` as the source artwork. The homepage
  advertises the generated 192×192 `/icon-192.png` for tabs and Google
  Search. Keep its URL stable and publicly crawlable on public sites.
  Preview a circular crop at 16-32 px on light and dark backgrounds. Use
  a full-bleed background in the brand palette so the crop has no white
  padding or halo. The template placeholder must be replaced before launch.
  [Google Search favicon guidance](https://developers.google.com/search/docs/appearance/favicon-in-search)
- **`static/robots.txt`** ships allow-all; **`static/llms.txt`** describes
  the site for LLM crawlers - fill its CHANGEMEs alongside the titles.
- **Homescreen install is baked in**: `static/manifest.webmanifest`
  (fill name/short_name, colors match the background tokens),
  `static/icon-192.png` + `icon-512.png` + `apple-touch-icon.png` (180), and
  the iOS metas in `app.html` (`apple-mobile-web-app-title` CHANGEME). After
  the source artwork is final, `scripts/generate-icons.sh [bg] [glyph-scale]` renders all three
  PNGs from it (macOS sips, zero deps) - give the favicon's strokes/
  fills explicit attributes, a rasterizer ignores its `<style>` rules.
  Shipping the placeholders to prod is a bug, same as the favicon. Private
  site → `cf-access.py --pwa` so iOS can fetch the icon (above).
- **Mobile is a first-class viewport**: every page must work at 390px wide -
  no horizontal scroll, tap targets ≥ 40px, `flex-wrap` control rows, tables
  and wide content scroll inside their own container. Check with a
  390-wide screenshot before calling a page done (dashboards: the
  `dashboards` skill's mobile rules).
- **theme-color** metas in `src/app.html` (light + dark) - match them to the
  site's background tokens in `layout.css`. Use one unconditional favicon
  palette that reads on both backgrounds.
- **Error page**: `src/routes/+error.svelte` renders 404/500 with the site's
  theme tokens - restyle it with the site, don't delete it.
- **Version label**: `+layout.svelte` shows `v<version>` in small muted text
  in the bottom-right corner, read from package.json via `src/lib/version.ts`
  (the single version source, `semver` skill) - public version only, no build
  hashes or environment details. Keep it when restyling; move it into a
  settings page or footer if the site grows one.
- **http → https** is a 301 in `src/hooks.server.ts` (skipped in dev) - works
  on any domain with zero zone config. The same hook sets baseline security
  headers (nosniff, Referrer-Policy, Permissions-Policy); CSP stays
  per-site. Zone-level HSTS, if a site wants it, follows the
  `scripts/cf-*.py` convention above.
- **www → apex** is NOT in the hook: it is a Cloudflare Single Redirect
  installed by `scripts/cf-redirect.py --zone <apex>` (runs before the
  Worker, so www never reaches app code). Run it whenever a site attaches a
  `www` hostname. One public origin is load-bearing: anything built from
  the request origin - an OAuth `redirect_uri`, the canonical tag, the
  analytics cookie - forks silently when www is served as a second site,
  and OAuth providers refuse the unregistered callback outright.
- **Sitemap**: content sites fill the routes list in
  `src/routes/sitemap.xml/+server.ts` and uncomment the Sitemap line in
  robots.txt; dashboards/personal tools delete that route dir instead.
- **AutoSEO is optional for public sites that publish articles.** When the
  project opts in, ask the agent to use `$seo-connect` from this checkout.
  Start with a private fixture preview. Keep the existing sitemap routes
  and derive article entries from published content. Follow the skill for
  pairing and verification. A scaffold does not provision or connect AutoSEO.
- **Analytics: PostHog, OPT-IN per project** (house standard when wanted -
  every adopting app gets its OWN PostHog Cloud project). The wiring ships
  in `src/lib/analytics.ts` + `+layout.svelte`; at scaffold time ASK Alex
  whether this site gets analytics (same ritual as Turnstile):
  - **Internal/personal sites (anything behind CF Access) default to NO** -
    an audience of one produces no data worth reading. Declined → delete
    `src/lib/analytics.ts`, its import + `onMount` in `+layout.svelte`, the
    `PUBLIC_POSTHOG_KEY` var in `wrangler.jsonc`, and
    `bun remove posthog-js`.
  - Adopted → the agent CREATES a PostHog project for this app and fills
    its publishable `phc_` token into `PUBLIC_POSTHOG_KEY` in
    `wrangler.jsonc` `vars` (committed config, not the tpl - it is not a
    secret). Management key = "AI Agent PostHog Personal API Key"
    (`op://4eeyrkqibibn7k4j6rz2fbzvxm/mmwl3dsd7kbsfc62osuj43ovvm/credential`),
    org `01a06053-2eab-0000-6350-0004810c636e`, US Cloud:
    ```bash
    KEY=$(op read "op://4eeyrkqibibn7k4j6rz2fbzvxm/mmwl3dsd7kbsfc62osuj43ovvm/credential")
    curl -s -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
      -d '{"name":"<project-slug>"}' \
      "https://us.posthog.com/api/organizations/01a06053-2eab-0000-6350-0004810c636e/projects/" \
      | jq -r .api_token   # → PUBLIC_POSTHOG_KEY
    ```
    Free tier allows ONE project (the org's existing project - rename and
    reuse it for the first adopter instead of creating); more projects need
    Alex to add a card first - ask him, and remind him to SET BILLING
    LIMITS then (they default OFF once a card exists). Autocapture is OFF
    deliberately - capture explicit named events via
    `import { posthog } from '$lib/analytics'`; don't re-enable it.
    Pageviews (incl. SPA navs) are tracked automatically. Session replay,
    dead-click capture and pageview capture are pinned explicitly in
    `analytics.ts` because the `defaults` preset gets them wrong (replay on,
    pageviews missing) - keep those three lines when bumping the preset. Dev
    runs are keyless by design - don't wire the key into `.env.tpl`.

## Form abuse ladder

Public forms get defenses in this order, stopping at the first level that
holds (pattern proven on WTW - its historical bot spam died at level 3):

1. **Honeypot field** - off-screen input; bots fill it, handler fakes success.
2. **Per-IP rate limit** - Workers rate-limiting binding in `wrangler.jsonc`;
   caps email-relay/D1 abuse. Free, no zone config.
3. **Semantic validation** - server-side checks only a human passes (known
   event names, ASCII folding, field plausibility).
4. **Cloudflare Turnstile (managed mode)** - the canonical implementation
   SHIPS in this template; never hand-roll a variant. The pieces:
   `src/lib/components/turnstile.svelte` (widget, dummy always-pass sitekey
   by default so dev/test needs no registration),
   `src/lib/server/turnstile.ts` (+ spec) for the form-action verify, and
   `scripts/cf-turnstile.py` (idempotent widget provisioner; secret →
   `TURNSTILE_SECRET_KEY` in the project's 1P ENV item, sitekey →
   `PUBLIC_TURNSTILE_SITE_KEY`).
   When scaffolding a site with a public form, OFFER Turnstile to Alex with
   the tradeoffs for THIS site: what the form triggers (email relay, D1
   writes, paid APIs, reputational spam) versus its costs - a per-hostname
   widget registration, a secret per site, a third-party script, and a
   nonzero real-human block rate. Lean toward levels 1-3 alone for
   low-stakes forms; toward Turnstile when side effects are expensive or
   abuse is expected. **Declined or no public form → delete the three
   turnstile files (+ spec)**; adopted → wire the shipped pieces, never new
   ones.

## Commands

Standard verb set (see global AGENTS.md) — the justfile is the interface,
not a script catalog; one-offs go in `scripts/` and run directly.

| Command                   | Purpose                                                        |
| ------------------------- | -------------------------------------------------------------- |
| `just dev`                | Dev server (secrets injected via op)                           |
| `just test`               | vitest                                                         |
| `just check` / `just fmt` | wrangler types + svelte-check + prettier / auto-fix            |
| `just build`              | Production build                                               |
| `just logs`               | `wrangler tail` on the deployed Worker                         |
| `just sync-secrets`       | Push `.env.tpl` → Worker secrets                               |
| `just deploy`             | test + build + `wrangler deploy` — CI's job, not yours (below) |

**Deploying = commit + push to `main`.** The GHA deploy workflow runs tests,
syncs secrets, and deploys — never run `just deploy` locally unless there's a
legitimate stated reason (e.g. CI itself is broken): local deploys ship code
that isn't in git, and the next push silently reverts it. After pushing,
verify the run with the gh CLI (`gh run watch <id> --exit-status`; on failure
`gh run view <id> --log-failed`) — never assume the deploy succeeded.

## TDD

Write the test first (`*.spec.ts` next to the code, or `src/**/*.svelte.spec.ts`
for components), then the code. Delete `src/lib/vitest-examples/` once real
tests exist.

## New-project checklist (delete this section after setup)

1. Rename `name` in `wrangler.jsonc` and `package.json`.
2. Fill `@theme` tokens in `src/routes/layout.css`; adjust the shadcn-svelte
   `:root`/`.dark` variables there if the project needs its own palette.
3. Site basics: `<Seo>` title/description CHANGEMEs, `static/llms.txt`,
   theme-color metas + `apple-mobile-web-app-title` in `app.html`,
   `manifest.webmanifest` names/colors, and a purpose-driven favicon.svg
   (compose for this site; never ship the template default) then
   `scripts/generate-icons.sh` for the PNG set. Restyle `+error.svelte`
   with the theme.
4. Forms: run the abuse ladder; offer Turnstile with this site's tradeoffs -
   keep + wire the shipped turnstile files if adopted, delete them if not.
5. Sitemap: content site → fill routes + uncomment robots.txt line;
   dashboard → delete `src/routes/sitemap.xml/`.
6. Fill `.env.tpl` if the site needs secrets; `just sync-secrets`. A site with
   no runtime secrets keeps the tpl empty - CI deploy creds live only in
   `deploy.yml`.
   Analytics: ASK Alex whether this site gets analytics (internal/CF-Access
   sites default no → delete the wiring per the Analytics bullet above).
   Adopted → create this app's own PostHog project and fill
   `PUBLIC_POSTHOG_KEY` in `wrangler.jsonc` (API call in the Analytics
   bullet above).
7. `scripts/provision.py`: set `NAME` to the project slug and select the
   deployment account with `CLOUDFLARE_ACCOUNT_ID` when it is ambiguous.
   Keep the individual Worker grant; add only permissions proven
   necessary for this project's deployment steps, per the ownership rules
   above. Record its resources and service dependencies in this file.
   Machine-mintable secrets never prompt - `op-project-bootstrap` calls it
   for the CI Cloudflare Token item (api-token + account-id); add minters for any other
   API-creatable credential (Resend, Turnstile, random tokens - shapes in
   acl-price-watch).
8. Custom domain / D1 / R2 / Queues: add to `wrangler.jsonc`, then
   `bun run gen`; R2 buckets: `scripts/cf-r2.py` creates the declared ones,
   queues: `scripts/cf-queues.py`, KV: `scripts/cf-kv.py`. No R2 / no queues /
   no KV → delete that script.
   If `www` is attached too: `scripts/cf-redirect.py --zone <apex>` so it
   301s to the apex (see the www → apex bullet). No `www` → delete that
   script.
9. Vault + CI: Alex runs `op-project-bootstrap .env.tpl --repo <owner/name>` — creates the project vault, the `<Project> ENV` item, the read-only CI SA, and sets the repo's `OP_SERVICE_ACCOUNT_TOKEN`.
10. If private: `scripts/cf-access.py --name <site> --domain <host> --email <you> --pwa`
    (always `--pwa` - every site ships as a homescreen app). Public site →
    delete `scripts/cf-access.py`.

## Hardcoded owner assumptions

The code is generic, but the workflow is wired to Alex's setup for
convenience: secrets flow through his 1Password (`.env.tpl` with `op://`
references; `op-project-bootstrap` is his private bootstrap script) and
deploys target his Cloudflare account.
