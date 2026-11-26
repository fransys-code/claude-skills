---
name: migrate-nextjs-to-tanstack
description: "Autonomous one-shot migration Next.js App Router -> TanStack Start. Audit + scaffolding + family-by-family migration + cleanup + final validation (tsc + vite build + SSR smoke test). Applies TanStack Intent (createServerFn, inferred types, no use server/use client). Compatible with /goal unattended execution. Do not use for: React Router alone, pre-13 Pages Router, new project from scratch."
user-invocable: true
disable-model-invocation: true
argument-hint: "[project-path]"
allowed-tools:
  - Bash(git *)
  - Bash(bun *)
  - Bash(pnpm *)
  - Bash(yarn *)
  - Bash(npm *)
  - Bash(npx *)
  - Bash(find *)
  - Bash(grep *)
  - Bash(rm *)
  - Bash(curl *)
  - Bash(docker *)
  - Bash(cp *)
  - Bash(mkdir *)
  - Bash(perl *)
  - Bash(xargs *)
  - Bash(wc *)
  - Agent
  - Bash(fuser *)
  - Bash(sleep *)
  - Bash(echo *)
  - Bash(test *)
  - Bash(ls *)
  - Read
  - Edit
  - Write
  - Grep
  - Glob
---

# Next.js App Router -> TanStack Start Migration (AUTONOMOUS MODE)

Migrate a Next.js project end-to-end to TanStack Start **without human intervention**. Designed for test apps, POCs, or any migration where unattended execution is acceptable.

## Operating mode

**AUTONOMOUS ONE-SHOT.** No validation pauses, no intermediate questions. You chain phases in order, committing at each milestone. Checkpoints are **mechanical** (tsc, vite build, grep) and their output appears in the transcript so a `/goal` evaluator can prove completion.

**Target.** `PROJ` = absolute path of `$ARGUMENTS` if non-empty, otherwise the current cwd. Verify that `"$PROJ/package.json"` contains `"next"` in deps — if not, abort with a clear message.

**Never `cd`** (neither alone nor in a compound command): the cwd does not persist between two Bash calls and a compound `cd` triggers a non-bypassable approval prompt. All commands in this skill are written for `PROJ` = cwd; if `PROJ` differs, adapt them with absolute paths:
- git: `git -C "$PROJ" ...`
- package manager: `bun --cwd "$PROJ"`, `pnpm -C "$PROJ"`, `yarn --cwd "$PROJ"`, `npm --prefix "$PROJ"`
- `npx tsc --noEmit -p "$PROJ/tsconfig.json"`, `npx vite build "$PROJ"`, `npx vite dev "$PROJ"`
- grep/find/rm: `"$PROJ/src/..."` paths in double quotes

If you encounter a case not covered (see "Grey areas"):
1. **DO NOT ask the user.**
2. Apply the documented **fallback strategy**.
3. Add a note in `MIGRATION_NOTES.md` at the root for later audit.
4. Continue.

## Token economy (non-negotiable rules)

On a large project (generated content, thousands of components), the cost comes from the "read a file -> edit it" loop and from command outputs, not from the skill itself.

1. **Codemod first.** Any mechanical transformation (`"use client"` directive, `next/image` / `next/link` / `server-only` imports, `NEXT_PUBLIC_`) is done in ONE `perl -pi` command over the whole repo (Phase 1b). **Never** Read + Edit file by file for these cases.
2. **Read/Edit reserved for "judgment" files**: routes, layouts, API, `proxy.ts`/`middleware.ts`, files that import `next/navigation`, `next/server`, `next/headers`, `next/cache`, `next/og`, `next/dynamic`, `next/font`, `"use server"`, or `<Link href={\`...\`}>`.
3. **Bounded outputs.** Any command that lists files: count first (`| wc -l`), then display at most 30 lines (`| head -30`). Never a raw list of hundreds of paths in the transcript.
4. **Filtered, incremental `tsc`**: `npx tsc --noEmit --incremental --tsBuildInfoFile .tanstack/tsc.tsbuildinfo 2>&1 | grep "error TS" | tee /tmp/tsc.log | head -15 ; wc -l < /tmp/tsc.log`. Once per family, not per route.
5. **`CONVERSION_TABLE.md` by section**: `grep -n "^## " CONVERSION_TABLE.md` then read only the relevant section (offset/limit).
6. **Persistent tracking**: `MIGRATION_PROGRESS.md` at the root lists the judgment files (checkboxes) and the completed families. Update it at every commit; after a compaction or a resume, re-read it BEFORE any other action.
7. **Sub-agent mode** if, in Phase 0, judgment files > 80 OR routes > 40: one sub-agent (`Agent` tool, Sonnet is enough for families 1-4) per family or per folder, each with the exact list of its files, the relevant sections of `CONVERSION_TABLE.md` and these rules (no `cd`, no commit, no global `tsc`). Sub-agents of the same wave never touch the same files. The orchestrator runs `tsc`, commits and updates `MIGRATION_PROGRESS.md` between two waves.

## Goal & success criteria## Goal & success criteria (verifiable from transcript)

**Success provable by these commands (to run at end of migration):**
- [ ] `grep -r "from ['\"]next/" src/ ; grep -r "from 'next'" src/` returns **empty**
- [ ] `grep -rE "['\"]use (server|client)['\"]" src/` returns **empty**
- [ ] `npx tsc --noEmit` returns **exit 0**
- [ ] `npx vite build` returns **exit 0**
- [ ] `vite dev` responds `HTTP 2xx` or `3xx` on `/` (SSR runtime smoke test; a 307 to `/login` or `/fr` is legitimate)
- [ ] `grep -r "NEXT_PUBLIC_" src/` returns **empty** (client env vars renamed `VITE_PUBLIC_*`)
- [ ] `package.json` no longer contains `"next"` or `"@next/*"` in dependencies
- [ ] No `next.config.*`, `middleware.ts` (Next), `next-env.d.ts` files remain

All these commands MUST be executed at the end of the run with their output visible in the transcript.

## Autonomous workflow (strict sequence)

### Phase 0 - Silent audit

```bash
# Check branch & working tree
git rev-parse --abbrev-ref HEAD
git status --short

# If working tree is dirty -> create a dedicated branch and commit everything before
# If on main/master -> create refactor/tanstack-migration
```

If the current branch is `main`/`master` OR if the working tree is dirty:
```bash
git checkout -b refactor/tanstack-migration
git add -A && git commit -m "chore: snapshot before TanStack migration" || true
```

Map all Next.js routes (Phase 0 = before the `git mv`, so we still read `src/app`):
```bash
find src/app -type f \( -name "page.tsx" -o -name "layout.tsx" -o -name "route.ts" -o -name "route.tsx" -o -name "loading.tsx" -o -name "error.tsx" -o -name "not-found.tsx" -o -name "sitemap.ts" -o -name "robots.ts" -o -name "manifest.ts" -o -name "opengraph-image.*" -o -name "icon.*" \) | sort | head -80
ls middleware.ts proxy.ts src/middleware.ts src/proxy.ts instrumentation*.ts src/instrumentation*.ts 2>/dev/null   # proxy.ts = middleware since Next 16
grep -rhoE "NEXT_PUBLIC_[A-Z0-9_]+" src/ .env* 2>/dev/null | sort -u | head -40
ls next.config.* 2>/dev/null && grep -nE "headers|redirects|rewrites|images|output|experimental" next.config.*
ls vercel.json Dockerfile docker-compose.yml deploy/ 2>/dev/null   # Vercel crons to carry over, VPS deployment already in place?
grep -E '"dev"' package.json   # fixed dev port (--port / -p) to keep
```

**Sizing** (counts only, no lists):
```bash
echo "fichiers ts/tsx : $(find src -name '*.ts*' | wc -l)"
echo "use client      : $(grep -rlE "^['\"]use client" src/ | wc -l)"
echo "use server      : $(grep -rlE "['\"]use server['\"]" src/ | wc -l)"
echo "imports next    : $(grep -rlE "from ['\"]next" src/ | wc -l)"
grep -rhoE "from ['\"]next[^'\"]*['\"]" src/ | sort | uniq -c | sort -rn          # breakdown by module
grep -rlE "^['\"]use client|from ['\"]next" src/ | awk -F/ '{print $2"/"$3}' | sort | uniq -c | sort -rn | head -15   # where the volume is
echo "fichiers a jugement : $(grep -rlE "from ['\"]next/(navigation|server|headers|cache|og|dynamic|font)|['\"]use server|href=\{\`" src/ | sort -u | wc -l) (+ tout src/app)"
```
Typically, thousands of content files only need codemods (Phase 1b), and only a few dozen files need judgment. Choose the mode (single-context or sub-agents, see "Token economy") and create `MIGRATION_PROGRESS.md` with the list of judgment files.

Record in context: routes, chosen mode, `NEXT_PUBLIC_*` env vars, `next.config` headers/redirects/rewrites, `proxy.ts`/`middleware.ts`, dev port, existing deployment. No user prompt.

### Phase 1 - TanStack scaffolding

1. Install deps (detect package manager via `lockfile`):
   - If `bun.lockb`: `bun add @tanstack/react-router @tanstack/react-start nitro vite @vitejs/plugin-react @tailwindcss/vite @unpic/react`
   - If `pnpm-lock.yaml`: `pnpm add ...`
   - If `yarn.lock`: `yarn add ...`
   - Otherwise: `npm install ...`

2. Uninstall: `next`, `@next/*`, `eslint-config-next` (only in Phase 4).

3. Create `vite.config.ts` with **critical plugin order**:
   ```ts
   import { defineConfig } from 'vite'
   import { tanstackStart } from '@tanstack/react-start/plugin/vite'
   import react from '@vitejs/plugin-react'
   import tailwindcss from '@tailwindcss/vite'
   import { nitro } from 'nitro/vite'

   export default defineConfig({
     server: {
       port: 3000,          // reuse the Next.js dev port noted in Phase 0
       allowedHosts: [],    // add the dev domain if the project goes through a local reverse proxy
     },
     resolve: { tsconfigPaths: true },  // @/* alias inherited from Next.js (native in Vite 8)
     plugins: [
       tanstackStart({ srcDirectory: 'src' }),  // routesDirectory: 'src/routes' by default
       react(),       // MANDATORY: AFTER tanstackStart()
       tailwindcss(),
       nitro(),       // MANDATORY to produce .output/server/index.mjs (otherwise build -> dist/)
     ],
   })
   ```
   `next.config` headers/redirects/rewrites are carried over into `nitro({ routeRules: {...} })` (see `CONVERSION_TABLE.md` §20).

   Add `.output/`, `dist/`, `.tanstack/` and `src/routeTree.gen.ts` to `.gitignore` BEFORE the first build (otherwise `git add -A` commits the artifacts).

   Ensure `tailwindcss` (peer) is installed in addition to `@tailwindcss/vite`:
   ```bash
   <pm> add -D tailwindcss @tailwindcss/vite
   ```

4. Create `src/router.tsx` that **exports `getRouter()`** (name required by TanStack Start, see `CONVERSION_TABLE.md` §17). Any other name (`createAppRouter`, `createRouter`...) breaks the runtime.

5. **Rename the routes folder to the TanStack convention**:
   ```bash
   git mv src/app src/routes
   ```
   The rest of the migration now works on `src/routes/`. The `routeTree.gen.ts` will be auto-generated on the first `vite dev` / `vite build` from this folder (TanStack Start default).

6. Rename `src/routes/layout.tsx` -> `src/routes/__root.tsx` (with `createRootRoute`, `<Outlet />`, `<HeadContent />`, `<Scripts />`, `head()` method for metadata). The root `head()` must declare `charSet` + `viewport` (Next injected them automatically) and load the global CSS via `import appCss from '@/globals.css?url'` + `links: [{ rel: 'stylesheet', href: appCss }]`.

7. Update `package.json` scripts: `dev` -> `vite dev`, `build` -> `vite build`, `start` -> `node .output/server/index.mjs`.

```bash
git add -A
git commit -m "chore(tanstack): scaffold TanStack Start setup"
```

### Phase 1b - Mechanical codemods (one command each, zero Read/Edit)

Run over all of `src/` (exclude `src/routeTree.gen.ts`). After each codemod: `git diff --stat | tail -1`, then commit.

```bash
# 1. "use client" directive (first 5 lines only) + the blank line that follows it
grep -rlE "^['\"]use client['\"]" src/ | xargs -r perl -ni -e 'if ($. <= 5 && /^\s*["\x27]use client["\x27];?\s*$/) { $s = 1; next } if ($s && /^\s*$/) { $s = 0; next } $s = 0; print }continue{ close ARGV if eof'

# 2. next/image -> @unpic/react (keeps a possible local alias)
grep -rl "from ['\"]next/image['\"]" src/ | xargs -r perl -pi -e 's/import\s+(\w+)\s+from\s+["\x27]next\/image["\x27]/"import { Image" . ($1 eq "Image" ? "" : " as $1") . " } from \"\@unpic\/react\""/e'

# 3. next/link -> TanStack Link + static hrefs (single line) -> to
grep -rl "from ['\"]next/link['\"]" src/ | xargs -r perl -pi -e 's/import\s+(\w+)\s+from\s+["\x27]next\/link["\x27]/"import { Link" . ($1 eq "Link" ? "" : " as $1") . " } from \"\@tanstack\/react-router\""/e; s/(<Link\b[^>]*?)\bhref="/$1to="/g'

# 4. server-only -> TanStack marker (import guard)
grep -rlE "^import ['\"]server-only['\"]" src/ | xargs -r perl -pi -e 's/^import\s+["\x27]server-only["\x27]/import "\@tanstack\/react-start\/server-only"/'

# 5. Client env vars
grep -rl "NEXT_PUBLIC_" src/ .env* 2>/dev/null | xargs -r perl -pi -e 's/process\.env\.NEXT_PUBLIC_/import.meta.env.VITE_PUBLIC_/g; s/\bNEXT_PUBLIC_/VITE_PUBLIC_/g'

git add -A && git commit -m "refactor(tanstack): mechanical codemods (directives, image, link, env)"
```

Leftovers to handle by hand (count, then add to `MIGRATION_PROGRESS.md`):
```bash
grep -rlE "href=\{" src/ | xargs -r grep -l "<Link" | wc -l              # dynamic Links -> to + params
grep -rnE "<\w*Image\b[^>]*\bfill\b" src/ | wc -l                          # fill -> layout="fullWidth"
grep -rlE "import \w+ from ['\"][^'\"]+\.(png|jpe?g|webp|avif|gif)['\"]" src/ | wc -l   # static image imports (StaticImageData)
```
The end-of-family `tsc` will also flag any remaining `href` on a TanStack `Link`.

### Phase 2 - ### Phase 2 - Family-by-family migration (automatic cascade)

Attack order (simplest to most complex), automatic loop:

1. **Static routes** (`page.tsx` without dynamic params, without server action)
2. **Simple dynamic routes** (`[slug]/page.tsx`)
3. **Catch-all routes** (`[...slug]/page.tsx`)
4. **API routes** (`route.ts`)
5. **Routes with server actions** (`"use server"`)
6. **Groups / layouts** (`(marketing)`, `(auth)`) -> `_marketing.tsx` + `_marketing/` folder if the Next group had a `layout.tsx`, otherwise keep `(marketing)/` as a plain organization folder
7. **Special conventions** (`loading.tsx`, `error.tsx`, `not-found.tsx`)
8. **Metadata files** (`sitemap.ts`, `robots.ts`, `manifest.ts`, `opengraph-image.tsx`, `icon.tsx`) and `proxy.ts`/`middleware.ts`

For each family:
1. List the member routes (from `MIGRATION_PROGRESS.md`).
2. Apply the conversion table (read only the relevant section of `CONVERSION_TABLE.md`).
3. After the whole family (NOT after each route: on a large project a full `tsc` takes tens of seconds):
   ```bash
   npx tsc --noEmit --incremental --tsBuildInfoFile .tanstack/tsc.tsbuildinfo 2>&1 | grep "error TS" > /tmp/tsc.log ; wc -l < /tmp/tsc.log ; grep -F "src/routes/<famille>" /tmp/tsc.log | head -15
   grep -rl "from ['\"]next/" src/routes/<famille>/ | head -10 || echo "OK: no next/ imports"
   ```
   Errors in the family: fix them. Errors elsewhere: note and continue (resolved in Phase 3).
4. Tick the family in `MIGRATION_PROGRESS.md`, then atomic commit:
   ```bash
   git add -A
   git commit -m "refactor(routing): migrate <famille> to TanStack Start"
   ```

**Do not wait for validation between families.** Chain them.

### Phase 3 - Shared components

Simple imports and directives were already handled by the codemods (Phase 1b). Here we only handle the judgment leftovers, listed in `MIGRATION_PROGRESS.md`.

1. Dynamic `Link`s: `<Link href={...}>` -> `<Link to="..." params={...}>`. Watch for template literals (`/posts/${id}` -> `to="/posts/$postId" params={{ postId: id }}`). Spot them via `tsc` or `grep -rlE "href=\{" src/ | xargs -r grep -l "<Link" | head -30`.

2. Replace `next/navigation` (`useRouter`, `usePathname`, `useSearchParams`, `notFound`, `redirect`) with the TanStack equivalents (`CONVERSION_TABLE.md` §10).

3. Remaining images: `fill` -> `layout="fullWidth"`; static image imports (`StaticImageData`) -> `src={img}` works with Vite (the import returns the URL) but `width`/`height` must be explicit.

4. Replace `next/font` with Fontsource (add import in `globals.css`), `next/dynamic` with `React.lazy` / `<ClientOnly>` (§22).

5. Convert `"use server"` files to `createServerFn` (one export = one server fn). Check that no directive remains.

6. **Env vars** (see `CONVERSION_TABLE.md` §19):
   - Client: already renamed by the codemod; check the keys in `.env*`.
   - Server: `process.env.X` remains valid, but only inside a `createServerFn` / server handler (isomorphic code otherwise).
   - Log in `MIGRATION_NOTES.md` the list of variables to rename in the VPS server's `.env` (and in the GitHub secrets if a workflow uses them): without this, prod breaks at deployment. `VITE_*` variables are frozen AT BUILD: they must be present in the `docker build` environment, not only at runtime.

7. **Loaders depending on search params**: declare `loaderDeps: ({ search }) => ({ ... })` and read `deps` in the loader. Reading `location.search` directly = the loader does not re-run when only the query string changes.

8. Checkpoint:
   ```bash
   echo "directives : $(grep -rlE "^['\"]use (server|client)['\"]" src/ | wc -l)"
   echo "imports next : $(grep -rlE "from ['\"]next(/|['\"])" src/ | wc -l)"
   echo "NEXT_PUBLIC : $(grep -rl "NEXT_PUBLIC_" src/ | wc -l)"
   grep -rlE "^['\"]use (server|client)['\"]|from ['\"]next(/|['\"])|NEXT_PUBLIC_" src/ | head -20
   ```

```bash
git add -A
git commit -m "refactor(deps): replace Next.js primitives with TanStack/Unpic/Fontsource"
```

### Phase 4 - Final cleanup

1. Uninstall Next.js:
   ```bash
   <package-manager> remove next @next/* eslint-config-next 2>/dev/null || true
   ```

2. Remove residual files:
   ```bash
   rm -f next.config.js next.config.ts next.config.mjs next-env.d.ts
   rm -f middleware.ts src/middleware.ts proxy.ts src/proxy.ts   # only AFTER porting their logic (Phase 2, family 8)
   ```

3. Update `tsconfig.json`: remove the `next` plugin, adjust `jsx`/`moduleResolution` if necessary.

4. **Final validation (CRITICAL - output in transcript for /goal):**
   ```bash
   echo "=== CHECKPOINT: next/ imports ===" && (grep -rlE "from ['\"]next(/|['\"])" src/ | head -20 | grep . && echo "FAIL") || echo "PASS: no next/ imports"
   echo "=== CHECKPOINT: use server/client ===" && (grep -rlE "^['\"]use (server|client)['\"]" src/ | head -20 | grep . && echo "FAIL") || echo "PASS: no directives"
   echo "=== CHECKPOINT: NEXT_PUBLIC ===" && (grep -rl "NEXT_PUBLIC_" src/ | head -20 | grep . && echo "FAIL") || echo "PASS: no NEXT_PUBLIC_"
   echo "=== CHECKPOINT: package.json ===" && (grep -E '"next"|"@next/' package.json && echo "FAIL" || echo "PASS: no next in package.json")
   echo "=== CHECKPOINT: tsc ===" && npx tsc --noEmit 2>&1 | grep "error TS" > /tmp/tsc.log ; N=$(wc -l < /tmp/tsc.log) ; head -30 /tmp/tsc.log ; [ "$N" -eq 0 ] && echo "PASS: tsc clean" || echo "FAIL: $N tsc errors"
   echo "=== CHECKPOINT: build ===" && npx vite build > /tmp/vite-build.log 2>&1 && test -f .output/server/index.mjs && echo "PASS: vite build + nitro output" || (tail -40 /tmp/vite-build.log ; echo "FAIL: build (ou nitro() absent de vite.config)")
   echo "=== CHECKPOINT: artefacts non suivis ===" && (git ls-files .output dist | head -1 | grep -q . && echo "FAIL: .output/dist commites" || echo "PASS")
   PORT=3000  # remplacer par le server.port de vite.config.ts
   echo "=== CHECKPOINT: smoke test SSR ===" && \
     (npx vite dev --port $PORT >/tmp/tanstack-dev.log 2>&1 &) && \
     sleep 8 && \
     CODE=$(curl -sS -o /dev/null -w "%{http_code}" http://localhost:$PORT/) && \
     echo "HTTP $CODE" && [ "$CODE" -ge 200 ] && [ "$CODE" -lt 400 ] && \
     echo "PASS: dev server responds" || echo "FAIL: dev server check (see /tmp/tanstack-dev.log)"
   fuser -k $PORT/tcp 2>/dev/null || true
   ```

   The final smoke test launches `vite dev` in the background, waits 8s, GETs `/` to prove SSR responds (2xx, or 3xx if `/` redirects to login/locale), then kills the port. Without it, `vite build` can pass but the app may crash at runtime (broken route tree, missing `getRouter`, missing env vars, hydration errors).

5. **Deployment target: VPS (no longer Vercel)**. Deployment is done by GitHub push then `deploy/deployer.sh` run ON the VPS (pull + Docker build + container replacement, reverse proxy in front). See `CONVERSION_TABLE.md` §21. The conventions in `LOCAL.md` (network, paths, model project) take precedence.
   - If missing, create `Dockerfile` (multi-stage, `NODE_ENV=production` AT BUILD) and `docker-compose.yml` (external reverse proxy network, no published port, `env_file: .env`, healthcheck on a public route) based on the §21 model.
   - **If they already exist (Next project already deployed on the VPS): ADAPT them, do not overwrite.** Replace `next build` / `.next/standalone` output / `server.js` with `vite build` / `.output` / `node .output/server/index.mjs`, keep existing networks, volumes, healthcheck, labels and `deploy/`. List the changed lines in `MIGRATION_NOTES.md`.
   - Create `deploy/deployer.sh` (pull + `docker compose up -d --build` + wait for the healthcheck) and, if the reverse proxy is Traefik, `deploy/traefik-<project>.yml` (`Host(...)` router, headers middlewares).
   - Delete `vercel.json` and `.vercel/`. Its `crons` (`/api/cron/*` routes) no longer have a trigger: recreate them as a cron on the VPS (`curl` on the route with a secret) or migrate them to a script. Log each cron.
   - DO NOT touch the server (no SSH, no deployment): list in `MIGRATION_NOTES.md` the remaining server actions (clone the repo, create `.env` chmod 600, merge the Traefik fragment, DNS, first `./deploy/deployer.sh`).
   - Checkpoint: `docker build -t <project>-migration-check .` if Docker is available (otherwise log "docker build not verified").

6. Final commit:
   ```bash
   git add -A
   git commit -m "chore(tanstack): complete Next.js to TanStack Start migration"
   ```

7. **Report back** to the user:
   - Branch: `refactor/tanstack-migration`
   - N commits created
   - Result of the checkpoints
   - Files added to `MIGRATION_NOTES.md` (if grey areas encountered)
   - Remaining VPS-side actions (env vars, Traefik, crons, first deployment)

## Non-negotiable rules (TanStack Intent)

### Execution model
- TanStack Start is **isomorphic by default**: all code runs client AND server unless wrapped in `createServerFn`. This is the **OPPOSITE** of Next.js Server Components.
- **Remove** all `"use server"` and `"use client"` directives.
- Any server code (DB, secrets, fs, private env vars, API keys) MUST be inside `createServerFn(...).handler(...)`.

### Types
- Types are **fully inferred** by TanStack Router. **Never** cast, **never** annotate an inferred value (params, search, loader data, context).
- No `any`, no type assertions to patch TS errors post-scaffolding.

### Vite config
- `tanstackStart()` BEFORE `react()` in `vite.config.ts`. Silent failure otherwise.

## Grey areas - Fallback strategies (DO NOT ask the user)

For each case, apply the fallback AND log in `MIGRATION_NOTES.md`.

| Next.js case | Fallback strategy |
|---|---|
| Server Components with streaming | Migrate as standard component + `Route.loader` with client-side `Suspense`. Log: "streaming downgrade" |
| `after()` from `next/server` | Replace with `setTimeout(() => fn(), 0)` in server fn (best-effort). Log: "after() approximated" |
| Route groups `(marketing)` with `layout.tsx` | In TanStack, `(group)/` is a plain organization folder WITHOUT a layout. Rename to `_marketing/` + create `_marketing.tsx` (`createFileRoute('/_marketing')` with `<Outlet />`, `beforeLoad` for guards). Without `layout.tsx`: keep `(marketing)/` as is. Log: "group -> pathless layout _<name>" |
| `next.config` headers / redirects / rewrites | `nitro({ routeRules: { '/**': { headers }, '/old/**': { redirect: { to: '/new/**', status: 308 } } } })`. Log: "next.config -> nitro routeRules" |
| `NEXT_PUBLIC_*` env vars | Rename to `VITE_PUBLIC_*` + `import.meta.env`. Log the list to rename at the host. |
| `@sentry/nextjs`, `next-intl` integrations... | Switch to the SDK's React/Vite variant if it exists (`@sentry/tanstackstart-react`, Paraglide for i18n), otherwise remove + minimal shim. Log: "<lib> replaced/removed" |
| `@vercel/analytics`, `@vercel/speed-insights`, `@vercel/og`, `@vercel/blob`... | Vercel-only services, useless on the VPS: remove (analytics -> PostHog/Umami if already in place). Log each removal. |
| `proxy.ts` (Next 16, ex-`middleware.ts`) | Same strategy as `middleware.ts`: redirects/guards -> `beforeLoad` (root or `_xxx` layout), headers -> `routeRules`, per-request logic -> global request middleware `createMiddleware()` registered in `src/start.ts`. Beware of `fetch` calls to itself (e.g. re-reading `sitemap.xml`): replace them with a direct function call. Log. |
| `instrumentation-client.ts` | Code to run client-side at startup: import it for side effects in a root `useEffect` (or a client entry `src/client.tsx`). Log. |
| `instrumentation.ts` (`register()`) | Server initialization: call it from a module imported by the server (e.g. `src/server.ts` or a request middleware). Log. |
| `next/og` (`ImageResponse`) | `satori` + `@resvg/resvg-js` (same engine) in a `server.handlers.GET`. Log. |
| `next/dynamic` | `React.lazy` + `<Suspense>`; `ssr: false` -> `<ClientOnly>` from `@tanstack/react-router`. |
| `generateStaticParams` | Useless with SSR: remove. If SSG was intended: `tanstackStart({ prerender: { enabled: true } })`. Log. |
| `generateMetadata` | `head: ({ loaderData }) => ({ meta: [...] })` (§13). |
| `sitemap.ts`, `robots.ts`, `manifest.ts` | Server routes `sitemap[.]xml.ts`, `robots[.]txt.ts`, `manifest[.]webmanifest.ts` with `server.handlers.GET` returning the right `Content-Type`. |
| `opengraph-image.tsx`, `icon.tsx` | Static files in `public/` if the image is fixed, otherwise a `server.handlers` route + `satori`. Add the `<meta property="og:image">` tags in `head()`. |
| `vercel.json` (crons, headers, redirects) | Crons -> VPS cron; headers/redirects -> `nitro({ routeRules })` or Traefik middleware. Log. |
| `not-found.tsx` | Use `notFoundComponent` in `createRootRoute`. Log: "not-found via root config" |
| `error.tsx` | Use `errorComponent` in the route. Log: "error boundary via route config" |
| `loading.tsx` | Use `pendingComponent` in the route. Log: "loading via pendingComponent" |
| `middleware.ts` Next | Migrate logic to a `createServerFn` middleware OR to loaders. For redirect/rewrite: use `beforeLoad` in `__root` or route. Log: "middleware migrated to <strategy>" |
| ISR / `revalidate` / `unstable_cache` | No direct equivalent. Implement cache via `Route.staleTime` + `Route.gcTime`. Log: "ISR approximated via staleTime" |
| Parallel routes (`@modal`) | Convert to plain route + global state. Log: "parallel route flattened" |
| Intercepting routes (`(.)photo/[id]`) | Convert to plain route. Log: "intercepting route flattened" |

## Conversion table (concise - see CONVERSION_TABLE.md for details)

| Next.js | TanStack Start |
|---|---|
| `src/app/layout.tsx` | `src/routes/__root.tsx` |
| `src/app/page.tsx` | `src/routes/index.tsx` |
| `src/app/posts/page.tsx` | `src/routes/posts.tsx` |
| `src/app/posts/[slug]/page.tsx` | `src/routes/posts/$slug.tsx` |
| `src/app/posts/[...slug]/page.tsx` | `src/routes/posts/$.tsx` |
| `src/app/api/foo/route.ts` | `src/routes/api/foo.ts` |
| `next/link` `<Link href="/posts/${id}">` | `<Link to="/posts/$postId" params={{ postId: id }}>` |
| `useRouter().push(...)` | `useNavigate()({ to: ... })` |
| `useRouter().back()` | `useRouter().history.back()` (+ `useCanGoBack()`) — NOT `navigate({ to: '..' })` which goes up to the parent |
| `useRouter().refresh()` | `useRouter().invalidate()` |
| `useParams()` | `Route.useParams()` |
| `useSearchParams()` | `Route.useSearch()` (+ `validateSearch`, and `loaderDeps` if the loader depends on it) |
| `process.env.NEXT_PUBLIC_X` | `import.meta.env.VITE_PUBLIC_X` |
| `src/app/(group)/layout.tsx` | `src/routes/_group.tsx` + `src/routes/_group/` |
| Server Component fetch | `Route.loader` + `Route.useLoaderData()` |
| Server Action (`"use server"`) | `createServerFn({ method: 'POST' }).handler(...)` |
| `next/image` | `@unpic/react` |
| `next/font` | Fontsource via Tailwind |
| `export const metadata` | `head()` method returning `{ meta, links }` |

## Gotchas

1. **Vite plugin order**: `tanstackStart()` BEFORE `react()`. Test: if HMR doesn't work or routes aren't detected, that's why.

2. **Paths with `(parentheses)`**: always quote them in bash. Ex: `git diff "src/routes/(web).tsx"`. Otherwise the shell interprets the parentheses and throws an error.

3. **`routesDirectory`**: we migrate `src/app` -> `src/routes` (TanStack Start default) via `git mv` in Phase 1. No need to override in `vite.config.ts`. Git history follows the `mv`.

4. **`next/image` -> `@unpic/react`**: near drop-in. Verify `fill`, `sizes`, `priority` props.

5. **`next/font`**: replace `Inter({ subsets: ['latin'] })` with `@fontsource/inter` imported in `globals.css`.

6. **Metadata**: `export const metadata = { title: ... }` becomes:
   ```ts
   export const Route = createFileRoute(...)({
     head: () => ({ meta: [{ title: '...' }] }),
     component: ...
   })
   ```

7. **Passive Server Components** (no fetch or server access): migrate to standard component. Do NOT systematically wrap in `createServerFn`.

8. **API routes**: `src/app/api/foo/route.ts` -> `src/routes/api/foo.ts` with `createFileRoute('/api/foo')({ server: { handlers: { GET, POST } } })`. No `route.ts` file in TanStack; the import comes from `@tanstack/react-router` (not `@tanstack/react-start/server`).

9. **`tsc --noEmit` may break during migration**: expected until end of Phase 3. Don't panic, don't patch with `any`. Final validation is in Phase 4.

10. **`getRouter`**: `src/router.tsx` must export `getRouter()`. It is the entry point TanStack Start looks for; any other name compiles but crashes at runtime.

11. **Nitro**: without `nitro()` in `vite.config.ts`, the build outputs to `dist/` and `node .output/server/index.mjs` fails. Deps using `__dirname` in ESM (e.g. `yahoo-finance2`): `nitro({ traceDeps: ['<pkg>*'] })` to leave them in `node_modules`.

12. **`loaderDeps`**: a loader that reads a search param without declaring it in `loaderDeps` does not re-run when only the query string changes (the URL moves, the data stays).

13. **Server functions**: the validation method is called `.validator()` (verified in `@tanstack/react-start` 1.169). Middleware for server fn: `createMiddleware({ type: 'function' })`; without `type`, it is a request middleware.

14. **`NODE_ENV=production` at Docker build**: without it, Vite produces the development JSX runtime and every SSR page responds 500 in prod. Set it BEFORE `RUN <pm> run build`.

15. **Redirects on `/`**: apps with an auth guard or prefixed i18n -> `/` responds 307. This is normal; the smoke test accepts 3xx.

16. **Large content projects**: when thousands of files only carry `"use client"` or a `next/image` import, never open them. Phase 1b codemod, then verification by counting. Opening 1,000 files one by one costs millions of tokens and triggers several compactions (losing the thread is guaranteed).

17. **`server-only`**: Next's `server-only` package does not work under Vite SSR (no `react-server` condition). Replace it with `import '@tanstack/react-start/server-only'` (Phase 1b codemod), which makes the build fail if the module is imported client-side.

## Files

- `CONVERSION_TABLE.md` - exhaustive Next.js -> TanStack Start table (load for API details)

## External references

- Official guide: https://tanstack.com/start/latest/docs/framework/react/migrate-from-next-js
- TanStack Intent: https://tanstack.com/intent/registry/@tanstack__react-start
- Scaffolding CLI: https://github.com/sidiDev/next-to-tanstack
- Inngest case study: https://www.inngest.com/blog/migrating-off-nextjs-tanstack-start
- `/goal` doc: https://code.claude.com/docs/en/goal

## Local conventions (`LOCAL.md`)

If a `LOCAL.md` file exists in the skill folder, read it in Phase 0. It is git-ignored (not published) and holds user-specific conventions: already-migrated projects to use as models, dev domains, reverse proxy network, server paths. Its values replace this skill's placeholders.

Last updated: 2026-11-26 (TanStack Start 1.169, Vite 8.4, Nitro 3 RC).
