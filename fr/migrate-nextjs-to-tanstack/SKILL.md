---
name: migrate-nextjs-to-tanstack
description: "Migration autonome one-shot Next.js App Router -> TanStack Start. Audit + scaffolding + migration par familles + cleanup + validation finale (tsc + vite build + smoke SSR). Applique TanStack Intent (createServerFn, types inferes, no use server/use client). Compatible /goal execution unattended. Ne pas utiliser pour : React Router seul, Pages Router pre-13, nouveau projet from scratch."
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

# Migration Next.js App Router -> TanStack Start (MODE AUTONOME)

Migre un projet Next.js de bout en bout vers TanStack Start **sans intervention humaine**. Conçu pour des applis de test ou des POC ou une migration unattended est acceptable.

## Mode operatoire

**AUTONOME ONE-SHOT.** Aucune pause de validation, aucune question intermediaire. Tu enchaines les phases dans l'ordre, en commitant a chaque palier. Les checkpoints sont **mecaniques** (tsc, vite build, grep) et leur sortie apparait dans le transcript pour qu'un evaluateur `/goal` puisse prouver la completion.

**Cible.** `PROJ` = chemin absolu de `$ARGUMENTS` s'il est non vide, sinon le cwd courant. Verifier que `"$PROJ/package.json"` contient `"next"` en deps — si non, abort avec un message clair.

**Jamais de `cd`** (ni seul, ni dans une commande composee) : le cwd ne persiste pas entre deux appels Bash et un `cd` compose declenche un prompt d'approbation non contournable. Toutes les commandes de cette skill sont ecrites pour `PROJ` = cwd ; si `PROJ` differe, les adapter avec des chemins absolus :
- git : `git -C "$PROJ" ...`
- package manager : `bun --cwd "$PROJ"`, `pnpm -C "$PROJ"`, `yarn --cwd "$PROJ"`, `npm --prefix "$PROJ"`
- `npx tsc --noEmit -p "$PROJ/tsconfig.json"`, `npx vite build "$PROJ"`, `npx vite dev "$PROJ"`
- grep/find/rm : chemins `"$PROJ/src/..."` entre guillemets doubles

Si tu rencontres un cas non couvert (voir "Zones grises") :
1. **NE PAS demander a l'utilisateur.**
2. Appliquer la **fallback strategy** documentee.
3. Ajouter une note dans `MIGRATION_NOTES.md` a la racine pour audit posterieur.
4. Continuer.

## Economie de tokens (regles non negociables)

Sur un gros projet (contenu genere, milliers de composants), le cout vient de la boucle "lire un fichier -> l'editer" et des sorties de commandes, pas de la skill elle-meme.

1. **Codemod d'abord.** Toute transformation mecanique (directive `"use client"`, imports `next/image` / `next/link` / `server-only`, `NEXT_PUBLIC_`) se fait en UNE commande `perl -pi` sur tout le depot (Phase 1b). **Jamais** de Read + Edit fichier par fichier pour ces cas.
2. **Read/Edit reserves aux fichiers "a jugement"** : routes, layouts, API, `proxy.ts`/`middleware.ts`, fichiers qui importent `next/navigation`, `next/server`, `next/headers`, `next/cache`, `next/og`, `next/dynamic`, `next/font`, `"use server"`, ou des `<Link href={\`...\`}>`.
3. **Sorties bornees.** Toute commande qui liste des fichiers : compter d'abord (`| wc -l`), puis afficher au plus 30 lignes (`| head -30`). Jamais de liste brute de centaines de chemins dans le transcript.
4. **`tsc` filtre et incremental** : `npx tsc --noEmit --incremental --tsBuildInfoFile .tanstack/tsc.tsbuildinfo 2>&1 | grep "error TS" | tee /tmp/tsc.log | head -15 ; wc -l < /tmp/tsc.log`. Une fois par famille, pas par route.
5. **`CONVERSION_TABLE.md` par section** : `grep -n "^## " CONVERSION_TABLE.md` puis lire uniquement la section utile (offset/limit).
6. **Suivi persistant** : `MIGRATION_PROGRESS.md` a la racine liste les fichiers a jugement (cases a cocher) et les familles faites. Le mettre a jour a chaque commit ; apres une compaction ou une reprise, le relire AVANT toute autre action.
7. **Mode sous-agents** si, en Phase 0, fichiers a jugement > 80 OU routes > 40 : un sous-agent (outil `Agent`, Sonnet suffit pour les familles 1-4) par famille ou par dossier, chacun avec la liste exacte de ses fichiers, les sections utiles de `CONVERSION_TABLE.md` et ces regles (pas de `cd`, pas de commit, pas de `tsc` global). Les sous-agents d'une meme vague ne touchent jamais les memes fichiers. L'orchestrateur lance `tsc`, commite et met a jour `MIGRATION_PROGRESS.md` entre deux vagues.

## Goal & success criteria (verifiable depuis le transcript)

**Succes prouvable par ces commandes (a executer en fin de migration) :**
- [ ] `grep -r "from ['\"]next/" src/ ; grep -r "from 'next'" src/` ressort **vide**
- [ ] `grep -rE "['\"]use (server|client)['\"]" src/` ressort **vide**
- [ ] `npx tsc --noEmit` ressort **exit 0**
- [ ] `npx vite build` ressort **exit 0**
- [ ] `vite dev` repond `HTTP 2xx` ou `3xx` sur `/` (smoke test SSR runtime ; un 307 vers `/login` ou `/fr` est legitime)
- [ ] `grep -r "NEXT_PUBLIC_" src/` ressort **vide** (env vars client renommees `VITE_PUBLIC_*`)
- [ ] `package.json` ne contient plus `"next"` ni `"@next/*"` dans dependencies
- [ ] Aucun fichier `next.config.*`, `middleware.ts` (Next), `next-env.d.ts` ne subsiste

Toutes ces commandes DOIVENT etre executees en fin de run et leur sortie visible dans le transcript.

## Workflow autonome (enchainement strict)

### Phase 0 - Audit silencieux

```bash
# Verifier branche & working tree
git rev-parse --abbrev-ref HEAD
git status --short

# Si working tree sale -> creer une branche dediee et tout commiter avant
# Si on est sur main/master -> creer refactor/tanstack-migration
```

Si la branche actuelle est `main`/`master` OU si le working tree est sale :
```bash
git checkout -b refactor/tanstack-migration
git add -A && git commit -m "chore: snapshot before TanStack migration" || true
```

Cartographier toutes les routes Next.js (Phase 0 = avant le `git mv`, donc on lit encore `src/app`) :
```bash
find src/app -type f \( -name "page.tsx" -o -name "layout.tsx" -o -name "route.ts" -o -name "route.tsx" -o -name "loading.tsx" -o -name "error.tsx" -o -name "not-found.tsx" -o -name "sitemap.ts" -o -name "robots.ts" -o -name "manifest.ts" -o -name "opengraph-image.*" -o -name "icon.*" \) | sort | head -80
ls middleware.ts proxy.ts src/middleware.ts src/proxy.ts instrumentation*.ts src/instrumentation*.ts 2>/dev/null   # proxy.ts = middleware depuis Next 16
grep -rhoE "NEXT_PUBLIC_[A-Z0-9_]+" src/ .env* 2>/dev/null | sort -u | head -40
ls next.config.* 2>/dev/null && grep -nE "headers|redirects|rewrites|images|output|experimental" next.config.*
ls vercel.json Dockerfile docker-compose.yml deploy/ 2>/dev/null   # crons Vercel a reprendre, deploiement VPS deja en place ?
grep -E '"dev"' package.json   # port dev fixe (--port / -p) a conserver
```

**Dimensionnement** (comptes uniquement, pas de listes) :
```bash
echo "fichiers ts/tsx : $(find src -name '*.ts*' | wc -l)"
echo "use client      : $(grep -rlE "^['\"]use client" src/ | wc -l)"
echo "use server      : $(grep -rlE "['\"]use server['\"]" src/ | wc -l)"
echo "imports next    : $(grep -rlE "from ['\"]next" src/ | wc -l)"
grep -rhoE "from ['\"]next[^'\"]*['\"]" src/ | sort | uniq -c | sort -rn          # repartition par module
grep -rlE "^['\"]use client|from ['\"]next" src/ | awk -F/ '{print $2"/"$3}' | sort | uniq -c | sort -rn | head -15   # ou est le volume
echo "fichiers a jugement : $(grep -rlE "from ['\"]next/(navigation|server|headers|cache|og|dynamic|font)|['\"]use server|href=\{\`" src/ | sort -u | wc -l) (+ tout src/app)"
```
Typiquement, des milliers de fichiers de contenu ne demandent que des codemods (Phase 1b), et seuls quelques dizaines de fichiers demandent du jugement. Choisir le mode (mono-contexte ou sous-agents, voir "Economie de tokens") et creer `MIGRATION_PROGRESS.md` avec la liste des fichiers a jugement.

Enregistrer dans le contexte : routes, mode choisi, env vars `NEXT_PUBLIC_*`, headers/redirects/rewrites de `next.config`, `proxy.ts`/`middleware.ts`, port dev, deploiement existant. Pas de demande utilisateur.

### Phase 1 - Scaffolding TanStack

1. Installer les deps (detecter le package manager via `lockfile`) :
   - Si `bun.lockb` : `bun add @tanstack/react-router @tanstack/react-start nitro vite @vitejs/plugin-react @tailwindcss/vite @unpic/react`
   - Si `pnpm-lock.yaml` : `pnpm add ...`
   - Si `yarn.lock` : `yarn add ...`
   - Sinon : `npm install ...`

2. Desinstaller : `next`, `@next/*`, `eslint-config-next` (a faire seulement en Phase 4).

3. Creer `vite.config.ts` avec **ordre critique** :
   ```ts
   import { defineConfig } from 'vite'
   import { tanstackStart } from '@tanstack/react-start/plugin/vite'
   import react from '@vitejs/plugin-react'
   import tailwindcss from '@tailwindcss/vite'
   import { nitro } from 'nitro/vite'

   export default defineConfig({
     server: {
       port: 3000,          // reprendre le port dev Next.js releve en Phase 0
       allowedHosts: [],    // ajouter le domaine de dev si le projet passe par un reverse proxy local
     },
     resolve: { tsconfigPaths: true },  // alias @/* heritage de Next.js (natif Vite 8)
     plugins: [
       tanstackStart({ srcDirectory: 'src' }),  // routesDirectory: 'src/routes' par defaut
       react(),       // OBLIGATOIRE: APRES tanstackStart()
       tailwindcss(),
       nitro(),       // OBLIGATOIRE pour produire .output/server/index.mjs (sinon build -> dist/)
     ],
   })
   ```
   Les headers/redirects/rewrites de `next.config` se reportent dans `nitro({ routeRules: {...} })` (voir `CONVERSION_TABLE.md` §20).

   Ajouter `.output/`, `dist/`, `.tanstack/` et `src/routeTree.gen.ts` au `.gitignore` AVANT le premier build (sinon `git add -A` commite les artefacts).

   Verifier que `tailwindcss` (peer) est bien installe en plus de `@tailwindcss/vite` :
   ```bash
   <pm> add -D tailwindcss @tailwindcss/vite
   ```

4. Creer `src/router.tsx` qui **exporte `getRouter()`** (nom impose par TanStack Start, voir `CONVERSION_TABLE.md` §17). Tout autre nom (`createAppRouter`, `createRouter`...) casse le runtime.

5. **Renommer le dossier des routes vers la convention TanStack** :
   ```bash
   git mv src/app src/routes
   ```
   Tout le reste de la migration travaille desormais sur `src/routes/`. Le `routeTree.gen.ts` sera genere automatiquement au premier `vite dev` / `vite build` a partir de ce dossier (defaut TanStack Start).

6. Renommer `src/routes/layout.tsx` -> `src/routes/__root.tsx` (avec `createRootRoute`, `<Outlet />`, `<HeadContent />`, `<Scripts />`, `head()` method pour les metadata). Le `head()` root doit declarer `charSet` + `viewport` (Next les injectait tout seul) et charger le CSS global via `import appCss from '@/globals.css?url'` + `links: [{ rel: 'stylesheet', href: appCss }]`.

7. Mettre a jour `package.json` scripts : `dev` -> `vite dev`, `build` -> `vite build`, `start` -> `node .output/server/index.mjs`.

```bash
git add -A
git commit -m "chore(tanstack): scaffold TanStack Start setup"
```

### Phase 1b - Codemods mecaniques (une commande chacun, zero Read/Edit)

Executer sur tout `src/` (exclure `src/routeTree.gen.ts`). Apres chaque codemod : `git diff --stat | tail -1`, puis commit.

```bash
# 1. Directive "use client" (5 premieres lignes seulement) + la ligne vide qui la suit
grep -rlE "^['\"]use client['\"]" src/ | xargs -r perl -ni -e 'if ($. <= 5 && /^\s*["\x27]use client["\x27];?\s*$/) { $s = 1; next } if ($s && /^\s*$/) { $s = 0; next } $s = 0; print }continue{ close ARGV if eof'

# 2. next/image -> @unpic/react (garde un eventuel alias local)
grep -rl "from ['\"]next/image['\"]" src/ | xargs -r perl -pi -e 's/import\s+(\w+)\s+from\s+["\x27]next\/image["\x27]/"import { Image" . ($1 eq "Image" ? "" : " as $1") . " } from \"\@unpic\/react\""/e'

# 3. next/link -> TanStack Link + href statiques (sur une ligne) -> to
grep -rl "from ['\"]next/link['\"]" src/ | xargs -r perl -pi -e 's/import\s+(\w+)\s+from\s+["\x27]next\/link["\x27]/"import { Link" . ($1 eq "Link" ? "" : " as $1") . " } from \"\@tanstack\/react-router\""/e; s/(<Link\b[^>]*?)\bhref="/$1to="/g'

# 4. server-only -> marqueur TanStack (protection d'import)
grep -rlE "^import ['\"]server-only['\"]" src/ | xargs -r perl -pi -e 's/^import\s+["\x27]server-only["\x27]/import "\@tanstack\/react-start\/server-only"/'

# 5. Env vars client
grep -rl "NEXT_PUBLIC_" src/ .env* 2>/dev/null | xargs -r perl -pi -e 's/process\.env\.NEXT_PUBLIC_/import.meta.env.VITE_PUBLIC_/g; s/\bNEXT_PUBLIC_/VITE_PUBLIC_/g'

git add -A && git commit -m "refactor(tanstack): mechanical codemods (directives, image, link, env)"
```

Restes a traiter a la main (compter, puis ajouter a `MIGRATION_PROGRESS.md`) :
```bash
grep -rlE "href=\{" src/ | xargs -r grep -l "<Link" | wc -l              # Link dynamiques -> to + params
grep -rnE "<\w*Image\b[^>]*\bfill\b" src/ | wc -l                          # fill -> layout="fullWidth"
grep -rlE "import \w+ from ['\"][^'\"]+\.(png|jpe?g|webp|avif|gif)['\"]" src/ | wc -l   # imports statiques d'images (StaticImageData)
```
Le `tsc` de fin de famille signalera aussi tout `href` restant sur un `Link` TanStack.

### Phase 2 - Migration par familles (en cascade automatique)

Ordre d'attaque (du plus simple au plus complexe), boucle automatique :

1. **Routes statiques** (`page.tsx` sans dynamic params, sans server action)
2. **Routes dynamiques simples** (`[slug]/page.tsx`)
3. **Routes catch-all** (`[...slug]/page.tsx`)
4. **API routes** (`route.ts`)
5. **Routes avec server actions** (`"use server"`)
6. **Groupes / layouts** (`(marketing)`, `(auth)`) -> `_marketing.tsx` + dossier `_marketing/` si le groupe Next avait un `layout.tsx`, sinon garder `(marketing)/` comme simple dossier d'organisation
7. **Conventions speciales** (`loading.tsx`, `error.tsx`, `not-found.tsx`)
8. **Fichiers de metadata** (`sitemap.ts`, `robots.ts`, `manifest.ts`, `opengraph-image.tsx`, `icon.tsx`) et `proxy.ts`/`middleware.ts`

Pour chaque famille :
1. Lister les routes membres (depuis `MIGRATION_PROGRESS.md`).
2. Appliquer le tableau de conversion (lire seulement la section utile de `CONVERSION_TABLE.md`).
3. Apres la famille entiere (PAS apres chaque route : sur un gros projet un `tsc` complet prend des dizaines de secondes) :
   ```bash
   npx tsc --noEmit --incremental --tsBuildInfoFile .tanstack/tsc.tsbuildinfo 2>&1 | grep "error TS" > /tmp/tsc.log ; wc -l < /tmp/tsc.log ; grep -F "src/routes/<famille>" /tmp/tsc.log | head -15
   grep -rl "from ['\"]next/" src/routes/<famille>/ | head -10 || echo "OK: no next/ imports"
   ```
   Erreurs dans la famille : les fixer. Erreurs ailleurs : noter et continuer (resolues en Phase 3).
4. Cocher la famille dans `MIGRATION_PROGRESS.md`, puis commit atomique :
   ```bash
   git add -A
   git commit -m "refactor(routing): migrate <famille> to TanStack Start"
   ```

**Ne pas attendre de validation entre familles.** Enchainer.

### Phase 3 - Composants partages

Les imports et directives simples ont deja ete traites par les codemods (Phase 1b). Ici on ne traite que les restes a jugement, listes dans `MIGRATION_PROGRESS.md`.

1. `Link` dynamiques : `<Link href={...}>` -> `<Link to="..." params={...}>`. Attention aux template literals (`/posts/${id}` -> `to="/posts/$postId" params={{ postId: id }}`). Les reperer via `tsc` ou `grep -rlE "href=\{" src/ | xargs -r grep -l "<Link" | head -30`.

2. Remplacer `next/navigation` (`useRouter`, `usePathname`, `useSearchParams`, `notFound`, `redirect`) par les equivalents TanStack (`CONVERSION_TABLE.md` §10).

3. Images restantes : `fill` -> `layout="fullWidth"`, imports statiques d'images (`StaticImageData`) -> `src={img}` fonctionne avec Vite (l'import renvoie l'URL) mais `width`/`height` doivent etre explicites.

4. Remplacer `next/font` par Fontsource (ajouter import dans `globals.css`), `next/dynamic` par `React.lazy` / `<ClientOnly>` (§22).

5. Convertir les fichiers `"use server"` en `createServerFn` (un export = une server fn). Verifier qu'il ne reste aucune directive.

6. **Env vars** (voir `CONVERSION_TABLE.md` §19) :
   - Client : deja renommees par le codemod ; verifier les cles dans `.env*`.
   - Serveur : `process.env.X` reste valable, mais uniquement dans un `createServerFn` / handler serveur (code isomorphe sinon).
   - Logger dans `MIGRATION_NOTES.md` la liste des variables a renommer dans le `.env` du serveur VPS (et dans les secrets GitHub si un workflow les utilise) : sans ca la prod casse au deploiement. Les `VITE_*` sont figees AU BUILD : elles doivent etre presentes dans l'environnement du `docker build`, pas seulement au runtime.

7. **Loaders dependant des search params** : declarer `loaderDeps: ({ search }) => ({ ... })` et lire `deps` dans le loader. Lire `location.search` directement = le loader ne se relance pas quand seul le query string change.

8. Checkpoint :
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

### Phase 4 - Cleanup final

1. Desinstaller Next.js :
   ```bash
   <package-manager> remove next @next/* eslint-config-next 2>/dev/null || true
   ```

2. Supprimer les fichiers residuels :
   ```bash
   rm -f next.config.js next.config.ts next.config.mjs next-env.d.ts
   rm -f middleware.ts src/middleware.ts proxy.ts src/proxy.ts   # seulement APRES avoir porte leur logique (Phase 2, famille 8)
   ```

3. Mettre a jour `tsconfig.json` : retirer le plugin `next`, ajuster `jsx`/`moduleResolution` si necessaire.

4. **Validation finale (CRITIQUE - sortie dans le transcript pour /goal) :**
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

   Le smoke test final lance `vite dev` en arriere-plan, attend 8s, fait un GET sur `/` pour prouver que SSR repond (2xx, ou 3xx si `/` redirige vers login/locale), puis tue le port. Sans ca, `vite build` peut passer mais l'app crash au runtime (route tree mal genere, `getRouter` absent, env vars manquantes, erreur d'hydratation).

5. **Cible de deploiement : VPS (plus Vercel)**. Le deploiement se fait par push GitHub puis `deploy/deployer.sh` lance SUR le VPS (pull + build Docker + remplacement du conteneur, reverse proxy devant). Voir `CONVERSION_TABLE.md` §21. Les conventions de `LOCAL.md` (reseau, chemins, projet modele) priment.
   - Si absents, creer `Dockerfile` (multi-stage, `NODE_ENV=production` AU BUILD) et `docker-compose.yml` (reseau externe du reverse proxy, aucun port publie, `env_file: .env`, healthcheck sur une route publique) d'apres le modele §21.
   - **S'ils existent deja (projet Next deja deploye sur le VPS) : les ADAPTER, ne pas les ecraser.** Remplacer `next build` / sortie `.next/standalone` / `server.js` par `vite build` / `.output` / `node .output/server/index.mjs`, garder reseaux, volumes, healthcheck, labels et `deploy/` existants. Lister les lignes changees dans `MIGRATION_NOTES.md`.
   - Creer `deploy/deployer.sh` (pull + `docker compose up -d --build` + attente du healthcheck) et, si le reverse proxy est Traefik, `deploy/traefik-<projet>.yml` (router `Host(...)`, middlewares headers).
   - Supprimer `vercel.json` et `.vercel/`. Ses `crons` (routes `/api/cron/*`) n'ont plus de declencheur : les recreer en cron sur le VPS (`curl` sur la route avec un secret) ou les migrer en script. Logger chaque cron.
   - NE PAS toucher au serveur (pas de SSH, pas de deploiement) : lister dans `MIGRATION_NOTES.md` les actions serveur restantes (cloner le depot, creer `.env` chmod 600, fusionner le fragment Traefik, DNS, premier `./deploy/deployer.sh`).
   - Checkpoint : `docker build -t <projet>-migration-check .` si Docker est disponible (sinon logger "docker build non verifie").

6. Commit final :
   ```bash
   git add -A
   git commit -m "chore(tanstack): complete Next.js to TanStack Start migration"
   ```

7. **Restituer le rapport final** a l'utilisateur :
   - Branche : `refactor/tanstack-migration`
   - N commits crees
   - Resultat des checkpoints
   - Fichiers ajoutes a `MIGRATION_NOTES.md` (si zones grises rencontrees)
   - Actions restantes cote VPS (env vars, Traefik, crons, premier deploiement)

## Regles non negociables (TanStack Intent)

### Modele d'execution
- TanStack Start est **isomorphique par defaut** : tout code tourne client ET serveur sauf si wrappe dans `createServerFn`. C'est l'**INVERSE** de Next.js Server Components.
- **Supprimer** toutes les directives `"use server"` et `"use client"`.
- Tout code serveur (DB, secrets, fs, env vars privees, API keys) DOIT etre dans `createServerFn(...).handler(...)`.

### Types
- Types **entierement inferes** par TanStack Router. **Jamais** caster, **jamais** annoter une valeur inferee (params, search, loader data, context).
- Pas de `any`, pas d'assertions de type pour patcher des erreurs TS post-scaffolding.

### Vite config
- `tanstackStart()` AVANT `react()` dans `vite.config.ts`. Erreur silencieuse sinon.

## Zones grises - Fallback strategies (NE PAS demander a l'utilisateur)

Pour chaque cas, appliquer le fallback ET logger dans `MIGRATION_NOTES.md`.

| Cas Next.js | Fallback strategy |
|---|---|
| Server Components avec streaming | Migrer en composant standard + `Route.loader` avec `Suspense` cote client. Logger : "streaming downgrade" |
| `after()` de `next/server` | Remplacer par `setTimeout(() => fn(), 0)` dans server fn (best-effort). Logger : "after() approximated" |
| Route groups `(marketing)` avec `layout.tsx` | En TanStack, `(groupe)/` est un simple dossier d'organisation SANS layout. Renommer en `_marketing/` + creer `_marketing.tsx` (`createFileRoute('/_marketing')` avec `<Outlet />`, `beforeLoad` pour les guards). Sans `layout.tsx` : garder `(marketing)/` tel quel. Logger : "group -> pathless layout _<nom>" |
| `next.config` headers / redirects / rewrites | `nitro({ routeRules: { '/**': { headers }, '/old/**': { redirect: { to: '/new/**', status: 308 } } } })`. Logger : "next.config -> nitro routeRules" |
| Env vars `NEXT_PUBLIC_*` | Renommer en `VITE_PUBLIC_*` + `import.meta.env`. Logger la liste a renommer chez l'hebergeur. |
| Integrations `@sentry/nextjs`, `next-intl`... | Passer a la variante React/Vite du SDK si elle existe (`@sentry/tanstackstart-react`, Paraglide pour l'i18n), sinon retirer + shim minimal. Logger : "<lib> remplacee/retiree" |
| `@vercel/analytics`, `@vercel/speed-insights`, `@vercel/og`, `@vercel/blob`... | Services Vercel-only, inutiles sur le VPS : retirer (analytics -> PostHog/Umami si deja en place). Logger chaque retrait. |
| `proxy.ts` (Next 16, ex-`middleware.ts`) | Meme strategie que `middleware.ts` : redirects/guards -> `beforeLoad` (root ou layout `_xxx`), headers -> `routeRules`, logique par requete -> request middleware global `createMiddleware()` enregistre dans `src/start.ts`. Attention aux `fetch` vers soi-meme (ex. relire `sitemap.xml`) : les remplacer par un appel direct a la fonction. Logger. |
| `instrumentation-client.ts` | Code a executer cote client au demarrage : l'importer pour effet de bord dans un `useEffect` du root (ou une entree client `src/client.tsx`). Logger. |
| `instrumentation.ts` (`register()`) | Initialisation serveur : l'appeler depuis un module importe par le serveur (ex. `src/server.ts` ou un request middleware). Logger. |
| `next/og` (`ImageResponse`) | `satori` + `@resvg/resvg-js` (meme moteur) dans un `server.handlers.GET`. Logger. |
| `next/dynamic` | `React.lazy` + `<Suspense>` ; `ssr: false` -> `<ClientOnly>` de `@tanstack/react-router`. |
| `generateStaticParams` | Inutile en SSR : supprimer. Si le SSG etait voulu : `tanstackStart({ prerender: { enabled: true } })`. Logger. |
| `generateMetadata` | `head: ({ loaderData }) => ({ meta: [...] })` (§13). |
| `sitemap.ts`, `robots.ts`, `manifest.ts` | Routes serveur `sitemap[.]xml.ts`, `robots[.]txt.ts`, `manifest[.]webmanifest.ts` avec `server.handlers.GET` renvoyant le bon `Content-Type`. |
| `opengraph-image.tsx`, `icon.tsx` | Fichiers statiques dans `public/` si l'image est fixe, sinon route `server.handlers` + `satori`. Ajouter les `<meta property="og:image">` dans `head()`. |
| `vercel.json` (crons, headers, redirects) | Crons -> cron VPS ; headers/redirects -> `nitro({ routeRules })` ou middleware Traefik. Logger. |
| `not-found.tsx` | Utiliser `notFoundComponent` dans `createRootRoute`. Logger : "not-found via root config" |
| `error.tsx` | Utiliser `errorComponent` dans la route. Logger : "error boundary via route config" |
| `loading.tsx` | Utiliser `pendingComponent` dans la route. Logger : "loading via pendingComponent" |
| `middleware.ts` Next | Migrer la logique dans un `createServerFn` middleware OU dans les loaders. Si redirect/rewrite : utiliser `beforeLoad` dans `__root` ou route. Logger : "middleware migrated to <strategy>" |
| ISR / `revalidate` / `unstable_cache` | Pas d'equivalent direct. Implementer cache via `Route.staleTime` + `Route.gcTime`. Logger : "ISR approximated via staleTime" |
| Parallel routes (`@modal`) | Convertir en route simple + state global. Logger : "parallel route flattened" |
| Intercepting routes (`(.)photo/[id]`) | Convertir en route simple. Logger : "intercepting route flattened" |

## Tableau de conversion (succinct - voir CONVERSION_TABLE.md pour les details)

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
| `useRouter().back()` | `useRouter().history.back()` (+ `useCanGoBack()`) — PAS `navigate({ to: '..' })` qui remonte au parent |
| `useRouter().refresh()` | `useRouter().invalidate()` |
| `useParams()` | `Route.useParams()` |
| `useSearchParams()` | `Route.useSearch()` (+ `validateSearch`, et `loaderDeps` si le loader en depend) |
| `process.env.NEXT_PUBLIC_X` | `import.meta.env.VITE_PUBLIC_X` |
| `src/app/(groupe)/layout.tsx` | `src/routes/_groupe.tsx` + `src/routes/_groupe/` |
| Server Component fetch | `Route.loader` + `Route.useLoaderData()` |
| Server Action (`"use server"`) | `createServerFn({ method: 'POST' }).handler(...)` |
| `next/image` | `@unpic/react` |
| `next/font` | Fontsource via Tailwind |
| `export const metadata` | `head()` method retournant `{ meta, links }` |

## Gotchas

1. **Ordre Vite plugins** : `tanstackStart()` AVANT `react()`. Test : si HMR ne marche pas ou si les routes ne sont pas detectees, c'est ca.

2. **Chemins avec `(parentheses)`** : toujours quoter en bash. Ex: `git diff "src/routes/(web).tsx"`. Sinon le shell interprete les parentheses et lance une erreur.

3. **`routesDirectory`** : on migre `src/app` -> `src/routes` (defaut TanStack Start) via `git mv` en Phase 1. Pas besoin d'override dans `vite.config.ts`. L'historique git suit le `mv`.

4. **`next/image` -> `@unpic/react`** : quasi drop-in. Verifier les props `fill`, `sizes`, `priority`.

5. **`next/font`** : remplacer `Inter({ subsets: ['latin'] })` par `@fontsource/inter` importe dans `globals.css`.

6. **Metadata** : `export const metadata = { title: ... }` devient :
   ```ts
   export const Route = createFileRoute(...)({
     head: () => ({ meta: [{ title: '...' }] }),
     component: ...
   })
   ```

7. **Server Components passifs** (sans fetch ni acces serveur) : migrer en composant standard. Ne PAS wrapper systematiquement en `createServerFn`.

8. **API routes** : `src/app/api/foo/route.ts` -> `src/routes/api/foo.ts` avec `createFileRoute('/api/foo')({ server: { handlers: { GET, POST } } })`. Pas de fichier `route.ts` dans TanStack ; l'import vient de `@tanstack/react-router` (pas `@tanstack/react-start/server`).

9. **`tsc --noEmit` peut planter pendant la migration** : c'est attendu jusqu'a la fin de Phase 3. Ne pas paniquer, ne pas patcher avec des `any`. La validation finale est en Phase 4.

10. **`getRouter`** : `src/router.tsx` doit exporter `getRouter()`. C'est le point d'entree que TanStack Start cherche ; un autre nom compile mais plante au runtime.

11. **Nitro** : sans `nitro()` dans `vite.config.ts`, le build sort dans `dist/` et `node .output/server/index.mjs` echoue. Deps qui utilisent `__dirname` en ESM (ex. `yahoo-finance2`) : `nitro({ traceDeps: ['<pkg>*'] })` pour les laisser dans `node_modules`.

12. **`loaderDeps`** : un loader qui lit un search param sans le declarer dans `loaderDeps` ne se relance pas quand seul le query string change (l'URL bouge, les donnees restent).

13. **Server functions** : la methode de validation s'appelle `.validator()` (verifie en `@tanstack/react-start` 1.169). Middleware pour server fn : `createMiddleware({ type: 'function' })` ; sans `type`, c'est un middleware de requete.

14. **`NODE_ENV=production` au build Docker** : sans lui, Vite produit le runtime JSX de developpement et chaque page SSR repond 500 en prod. A poser AVANT `RUN <pm> run build`.

15. **Redirections en `/`** : apps avec guard d'auth ou i18n prefixee -> `/` repond 307. C'est normal ; le smoke test accepte 3xx.

16. **Gros projets de contenu** : quand des milliers de fichiers ne portent que `"use client"` ou un import `next/image`, ne jamais les ouvrir. Codemod Phase 1b, puis verification par comptage. Ouvrir 1 000 fichiers un par un coute des millions de tokens et declenche plusieurs compactions (perte de fil garantie).

17. **`server-only`** : le paquet `server-only` de Next ne fonctionne pas sous Vite SSR (pas de condition `react-server`). Le remplacer par `import '@tanstack/react-start/server-only'` (codemod Phase 1b), qui fait echouer le build si le module est importe cote client.

## Files

- `CONVERSION_TABLE.md` - tableau exhaustif Next.js -> TanStack Start (a charger pour les details d'API)

## References externes

- Guide officiel : https://tanstack.com/start/latest/docs/framework/react/migrate-from-next-js
- TanStack Intent : https://tanstack.com/intent/registry/@tanstack__react-start
- CLI scaffolding : https://github.com/sidiDev/next-to-tanstack
- Case study Inngest : https://www.inngest.com/blog/migrating-off-nextjs-tanstack-start
- Doc `/goal` : https://code.claude.com/docs/en/goal

## Conventions locales (`LOCAL.md`)

Si un fichier `LOCAL.md` existe dans le dossier de la skill, le lire en Phase 0. Il est ignore par git (non publie) et contient les conventions propres a l'utilisateur : projets deja migres a prendre pour modele, domaines de dev, reseau du reverse proxy, chemins serveur. Ses valeurs remplacent les placeholders de cette skill.

Derniere mise a jour : 2026-11-26 (TanStack Start 1.169, Vite 8.4, Nitro 3 RC).
