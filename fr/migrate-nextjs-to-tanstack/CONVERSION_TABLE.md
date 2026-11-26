# Conversion Table : Next.js App Router -> TanStack Start

Reference exhaustive a charger pendant la migration. Tous les patterns sont issus de TanStack Intent (skill registry officiel) et du guide de migration TanStack Start.

**Convention de chemin** : la migration renomme `src/app/` -> `src/routes/` (defaut TanStack Start) via `git mv` en Phase 1. Tous les chemins cibles ci-dessous referent a `src/routes/`.

## 1. File structure

| Next.js | TanStack Start | Notes |
|---|---|---|
| `src/app/layout.tsx` | `src/routes/__root.tsx` | Root route, exporte `Route = createRootRoute(...)` |
| `src/app/page.tsx` | `src/routes/index.tsx` | Index route |
| `src/app/posts/page.tsx` | `src/routes/posts.tsx` | Route segment |
| `src/app/posts/[slug]/page.tsx` | `src/routes/posts/$slug.tsx` | Param dynamique |
| `src/app/posts/[...slug]/page.tsx` | `src/routes/posts/$.tsx` | Catch-all (splat) |
| `src/app/api/foo/route.ts` | `src/routes/api/foo.ts` | API route via `server.handlers` |
| `src/app/loading.tsx` | -> `pendingComponent` dans la route | Pas de convention de fichier |
| `src/app/error.tsx` | -> `errorComponent` dans la route | Pas de convention de fichier |
| `src/app/not-found.tsx` | -> `notFoundComponent` dans `__root` | Configuration root-level |
| `src/app/(marketing)/page.tsx` (sans `layout.tsx`) | `src/routes/(marketing)/index.tsx` | `(groupe)` = dossier d'organisation, aucun layout, n'apparait pas dans l'URL |
| `src/app/(marketing)/layout.tsx` | `src/routes/_marketing.tsx` + enfants dans `src/routes/_marketing/` | Pathless layout = prefixe `_`, rend `<Outlet />` |
| `middleware.ts` | Logique dans `beforeLoad` (layout `_authed`) ou `createMiddleware` | Cas par cas |
| `next.config` headers/redirects | `nitro({ routeRules })` dans `vite.config.ts` | Voir §20 |
| `public/robots.txt` dynamique (`app/robots.ts`) | `src/routes/robots[.]txt.ts` avec `server.handlers.GET` | `[.]` echappe le point dans le nom de route |

## 2. Root layout (__root.tsx)

### Next.js
```tsx
// src/app/layout.tsx
export const metadata = {
  title: 'My App',
  description: '...',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

### TanStack Start
```tsx
// src/routes/__root.tsx
import { createRootRoute, HeadContent, Outlet, Scripts } from '@tanstack/react-router'
import appCss from '@/globals.css?url'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: 'utf-8' },  // Next les injectait automatiquement : a declarer ici
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { title: 'My App' },
      { name: 'description', content: '...' },
    ],
    links: [
      { rel: 'stylesheet', href: appCss },  // CSS global (Tailwind) via ?url
      { rel: 'icon', href: '/favicon.ico' },
    ],
  }),
  component: RootComponent,
})

function RootComponent() {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  )
}
```

## 3. Page route (statique)

### Next.js
```tsx
// src/app/about/page.tsx
export default function About() {
  return <h1>About</h1>
}
```

### TanStack Start
```tsx
// src/routes/about.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/about')({
  component: About,
})

function About() {
  return <h1>About</h1>
}
```

## 4. Dynamic route avec loader

### Next.js
```tsx
// src/app/posts/[slug]/page.tsx
async function getPost(slug: string) {
  const res = await fetch(`https://api.example.com/posts/${slug}`)
  return res.json()
}

export default async function Post({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug)
  return <article>{post.title}</article>
}
```

### TanStack Start
```tsx
// src/routes/posts/$slug.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/posts/$slug')({
  loader: async ({ params }) => {
    const res = await fetch(`https://api.example.com/posts/${params.slug}`)
    return res.json()
  },
  component: Post,
})

function Post() {
  const post = Route.useLoaderData()
  return <article>{post.title}</article>
}
```

## 5. Catch-all (splat) route

### Next.js
```tsx
// src/app/docs/[...slug]/page.tsx
export default function Docs({ params }: { params: { slug: string[] } }) {
  return <div>{params.slug.join('/')}</div>
}
```

### TanStack Start
```tsx
// src/routes/docs/$.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/docs/$')({
  component: Docs,
})

function Docs() {
  const { _splat } = Route.useParams()
  return <div>{_splat}</div>
}
```

## 6. Search params

### Next.js
```tsx
'use client'
import { useSearchParams } from 'next/navigation'

export default function Search() {
  const params = useSearchParams()
  const q = params.get('q')
  return <div>Query: {q}</div>
}
```

### TanStack Start
```tsx
import { createFileRoute } from '@tanstack/react-router'
import { z } from 'zod'

export const Route = createFileRoute('/search')({
  validateSearch: z.object({ q: z.string().optional() }),
  component: Search,
})

function Search() {
  const { q } = Route.useSearch()
  return <div>Query: {q}</div>
}
```

### Loader dependant d'un search param : `loaderDeps` OBLIGATOIRE
```tsx
export const Route = createFileRoute('/search')({
  validateSearch: z.object({ q: z.string().optional() }),
  loaderDeps: ({ search }) => ({ q: search.q }),
  loader: ({ deps }) => searchPosts({ data: { q: deps.q } }),
  component: Search,
})
```
Sans `loaderDeps`, le loader n'est relance que si les params de chemin changent : changer seulement `?q=` met a jour l'URL mais pas les donnees.

## 7. Server Action -> Server Function

### Next.js
```tsx
// src/app/actions.ts
'use server'

export async function createPost(formData: FormData) {
  const title = formData.get('title')
  await db.post.create({ data: { title } })
}
```

### TanStack Start
```tsx
// src/lib/actions.ts  (en dehors de src/routes/ pour eviter d'etre traite comme route)
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'

export const createPost = createServerFn({ method: 'POST' })
  .validator(z.object({ title: z.string() }))
  .handler(async ({ data }) => {
    await db.post.create({ data: { title: data.title } })
  })

// Usage cote client : await createPost({ data: { title: 'Hello' } })
```

## 8. API Route

### Next.js
```ts
// src/app/api/posts/route.ts
export async function GET() {
  const posts = await db.post.findMany()
  return Response.json(posts)
}

export async function POST(req: Request) {
  const body = await req.json()
  const post = await db.post.create({ data: body })
  return Response.json(post)
}
```

### TanStack Start
```ts
// src/routes/api/posts.ts
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/api/posts')({
  server: {
    handlers: {
      GET: async () => {
        const posts = await db.post.findMany()
        return Response.json(posts)
      },
      POST: async ({ request }) => {
        const body = await request.json()
        const post = await db.post.create({ data: body })
        return Response.json(post)
      },
    },
  },
})
```

**Note** : import depuis `@tanstack/react-router` (pas `@tanstack/react-start/server`). Les server routes et UI routes partagent le meme `createFileRoute` ; la propriete `server.handlers` differencie une route API d'une route UI. Une route peut meme contenir les deux (`component` + `server.handlers`).

## 9. Links

### Next.js
```tsx
import Link from 'next/link'

<Link href={`/posts/${post.id}`}>Read</Link>
<Link href={`/search?q=${query}`}>Search</Link>
```

### TanStack Start
```tsx
import { Link } from '@tanstack/react-router'

<Link to="/posts/$postId" params={{ postId: post.id }}>Read</Link>
<Link to="/search" search={{ q: query }}>Search</Link>
```

**ATTENTION** : pas de template literal dans `to`. Toujours params/search separes.

## 10. Navigation programmatique

### Next.js
```tsx
'use client'
import { useRouter } from 'next/navigation'

const router = useRouter()
router.push(`/posts/${id}`)
router.replace('/login')
router.back()
```

### TanStack Start
```tsx
import { useNavigate, useRouter, useCanGoBack } from '@tanstack/react-router'

const navigate = useNavigate()
const router = useRouter()
const canGoBack = useCanGoBack()

navigate({ to: '/posts/$postId', params: { postId: id } })
navigate({ to: '/login', replace: true })
if (canGoBack) router.history.back()  // back (navigate({ to: '..' }) remonte au parent, ce n'est PAS un back)
router.invalidate()                   // equivalent de router.refresh()
```

## 11. Image

### Next.js
```tsx
import Image from 'next/image'

<Image src="/hero.jpg" alt="Hero" width={800} height={600} priority />
<Image src="/bg.jpg" alt="" fill />
```

### TanStack Start (via @unpic/react)
```tsx
import { Image } from '@unpic/react'

<Image src="/hero.jpg" alt="Hero" width={800} height={600} priority />
<Image src="/bg.jpg" alt="" layout="fullWidth" />
```

## 12. Font

### Next.js
```tsx
// src/app/layout.tsx
import { Inter } from 'next/font/google'

const inter = Inter({ subsets: ['latin'] })

export default function RootLayout({ children }) {
  return <body className={inter.className}>{children}</body>
}
```

### TanStack Start (via Fontsource)
```bash
bun add @fontsource/inter
```

```css
/* src/globals.css */
@import '@fontsource/inter/400.css';
@import '@fontsource/inter/700.css';

body {
  font-family: 'Inter', system-ui, sans-serif;
}
```

## 13. Metadata

### Next.js
```tsx
export const metadata = {
  title: 'Post Title',
  description: 'Post description',
  openGraph: { images: ['/og.png'] },
}
```

### TanStack Start
```tsx
export const Route = createFileRoute('/posts/$slug')({
  head: ({ loaderData }) => ({
    meta: [
      { title: loaderData.title },
      { name: 'description', content: loaderData.description },
      { property: 'og:image', content: '/og.png' },
    ],
  }),
  loader: ...,
  component: ...,
})
```

## 14. Middleware

### Next.js
```ts
// middleware.ts
export function middleware(req: NextRequest) {
  if (!req.cookies.get('session')) {
    return NextResponse.redirect(new URL('/login', req.url))
  }
}
```

### TanStack Start - Option A : beforeLoad sur un pathless layout (auth simple)
```tsx
// src/routes/_authed.tsx  -> les routes protegees vont dans src/routes/_authed/
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/_authed')({
  beforeLoad: async () => {
    const session = await getSession()  // createServerFn qui lit le cookie
    if (!session) {
      throw redirect({ to: '/login' })
    }
    return { session }  // disponible dans le context des routes enfants
  },
  component: () => <Outlet />,
})
```
**Attention** : un dossier `(authed)/` ne peut PAS porter de `beforeLoad` (route group = organisation seulement). Il faut le prefixe `_`.

### TanStack Start - Option B : Server fn middleware
```ts
import { createMiddleware, createServerFn } from '@tanstack/react-start'

// type: 'function' pour un middleware de server function (sans type -> middleware de requete)
const authMiddleware = createMiddleware({ type: 'function' }).server(async ({ next }) => {
  const session = await getSession()
  if (!session) throw new Error('Unauthorized')
  return next({ context: { session } })
})

export const protectedAction = createServerFn()
  .middleware([authMiddleware])
  .handler(...)
```

## 15. Loading / Error / NotFound

### Next.js
```
src/app/loading.tsx
src/app/error.tsx
src/app/not-found.tsx
```

### TanStack Start
```tsx
// Loading
export const Route = createFileRoute('/...')({
  pendingComponent: () => <Spinner />,
  ...
})

// Error
export const Route = createFileRoute('/...')({
  errorComponent: ({ error }) => <ErrorDisplay error={error} />,
  ...
})

// NotFound (dans __root.tsx)
export const Route = createRootRoute({
  notFoundComponent: () => <NotFound />,
  ...
})
```

## 16. Vite config (CRITIQUE)

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
import { nitro } from 'nitro/vite'

export default defineConfig({
  server: {
    port: 3000,  // preserver le port Next.js dev
    allowedHosts: ['<projet>.dev.example.com'],  // si expose via un reverse proxy local
  },
  resolve: {
    tsconfigPaths: true,  // necessaire pour les alias @/* heritage de Next.js (natif Vite 8)
  },
  plugins: [
    tanstackStart({ srcDirectory: 'src' }),  // routesDirectory: 'src/routes' par defaut
    react(),  // OBLIGATOIRE: APRES tanstackStart()
    tailwindcss(),
    nitro(),  // OBLIGATOIRE: genere .output/server/index.mjs (preset node-server par defaut)
  ],
})
```

**Notes** :
- La migration deplace `src/app` -> `src/routes` (defaut TanStack Start) via `git mv` en Phase 1, donc pas besoin d'override `routesDirectory`.
- Sans `nitro()`, `vite build` sort dans `dist/` et le script `start` echoue.
- Deps qui plantent une fois bundlees en ESM (`__dirname is not defined`) : `nitro({ traceDeps: ['<pkg>*'] })`.
- Deploiement VPS (cible par defaut) : preset `node-server` (defaut de Nitro, rien a configurer). Ne PAS mettre `preset: 'vercel'`. Voir §21.

## 17. router.tsx

```tsx
// src/router.tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

// Le nom `getRouter` est IMPOSE : c'est l'export que TanStack Start importe.
export function getRouter() {
  return createRouter({
    routeTree,
    defaultPreload: 'intent',
    defaultPreloadStaleTime: 0,
    scrollRestoration: true,
  })
}

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof getRouter>
  }
}
```

## 18. package.json scripts

### Next.js
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

### TanStack Start
```json
{
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "start": "node .output/server/index.mjs",
    "typecheck": "tsc --noEmit"
  }
}
```

`.gitignore` : ajouter `.output/`, `dist/`, `.tanstack/` (et retirer `.next/`). Ajouter aussi `src/routeTree.gen.ts` (regenere par `vite dev`/`vite build` ; sur un clone propre, lancer un build avant `tsc`).

## 19. Variables d'environnement

| Next.js | TanStack Start |
|---|---|
| `process.env.NEXT_PUBLIC_API_URL` (client) | `import.meta.env.VITE_PUBLIC_API_URL` |
| `NEXT_PUBLIC_API_URL=...` dans `.env*` | `VITE_PUBLIC_API_URL=...` |
| `process.env.DATABASE_URL` (Server Component) | `process.env.DATABASE_URL` dans un `createServerFn` / `server.handlers` uniquement |

- Vite n'expose au client que les variables prefixees `VITE_` : `VITE_PUBLIC_*` garde la lisibilite "public".
- Une variable serveur lue hors `createServerFn` est evaluee aussi cote client -> `undefined` + fuite potentielle si on la prefixe `VITE_`.
- **Renommer aussi dans le `.env` du VPS** avant le deploiement : la cause n°1 de prod cassee apres migration. Les `VITE_*` sont inlinees AU BUILD : elles doivent etre visibles pendant le `docker build` (`.env` copie dans le contexte, ou `ARG`), pas seulement via `env_file` au runtime.

## 20. next.config -> Nitro routeRules

### Next.js
```js
// next.config.js
module.exports = {
  async headers() {
    return [{ source: '/:path*', headers: [{ key: 'X-Frame-Options', value: 'DENY' }] }]
  },
  async redirects() {
    return [{ source: '/fr/:path*', destination: '/:path*', permanent: true }]
  },
}
```

### TanStack Start
```ts
// vite.config.ts
nitro({
  routeRules: {
    '/**': { headers: { 'X-Frame-Options': 'DENY' } },
    '/fr/**': { redirect: { to: '/**', status: 308 } },
  },
})
```
Les rewrites internes (`/a` servi par `/b`) n'ont pas d'equivalent direct : renommer la route ou faire un `server.handlers` qui delegue. Logger dans `MIGRATION_NOTES.md`.

## 21. Deploiement : Vercel -> VPS (Docker + Traefik)

Cible par defaut : push GitHub, puis `./deploy/deployer.sh` lance SUR le VPS (pull, build de l'image, remplacement du conteneur). Si `LOCAL.md` designe un projet modele, reprendre ses fichiers.

| Vercel | VPS |
|---|---|
| Build automatique au push | `deploy/deployer.sh` sur le serveur (pull + `docker compose up -d --build`) |
| Env vars du dashboard | `.env` a la racine du clone serveur (chmod 600, jamais commite) |
| `vercel.json` crons | cron du VPS (`curl` sur la route + secret) ou script dedie |
| `vercel.json` headers/redirects | `nitro({ routeRules })` ou middleware Traefik (`deploy/traefik-<projet>.yml`) |
| Domaine + TLS Vercel | Route du reverse proxy (Traefik, Caddy...) + certificat Let's Encrypt |
| `@vercel/analytics`, `@vercel/og`... | A retirer |

### Dockerfile
```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY --from=oven/bun:1.3.8-slim /usr/local/bin/bun /usr/local/bin/bun
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
# OBLIGATOIRE : sinon runtime JSX de dev -> toutes les pages SSR en 500
ENV NODE_ENV=production
RUN bun run build

FROM node:24-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production PORT=3000 TZ=UTC
COPY --from=build /app/.output ./.output
USER node
EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```

### docker-compose.yml
```yaml
name: <projet>

services:
  web:
    build: { context: ., dockerfile: Dockerfile }
    restart: unless-stopped
    env_file: .env
    environment: { NODE_ENV: production, PORT: 3000 }
    healthcheck:
      test: ['CMD-SHELL', "node -e \"fetch('http://localhost:3000/').then(r=>process.exit(r.status<500?0:1)).catch(()=>process.exit(1))\""]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s
    networks: [proxy]   # reseau externe du reverse proxy (+ reseau de la base si partagee)

networks:
  proxy:
    external: true   # cree par la pile du reverse proxy : ne jamais le creer ni le supprimer ici
```

Aucun port publie : le reverse proxy joint le conteneur par son nom sur le reseau `proxy` (adapter au nom reel, cf. `LOCAL.md`).

### A faire cote serveur (a lister dans MIGRATION_NOTES.md, la skill ne les execute pas)
1. Cloner le depot sur le VPS, creer `.env` (chmod 600) avec les variables renommees.
2. Declarer la route dans le reverse proxy (ex. fusionner `deploy/traefik-<projet>.yml` dans la config dynamique Traefik).
3. DNS du domaine vers le VPS.
4. Recreer les crons de l'ancien `vercel.json`.
5. Premier `./deploy/deployer.sh main`.

## 22. Next 15/16 : proxy.ts, instrumentation, next/dynamic, next/og, fichiers de metadata

### `proxy.ts` (Next 16) / `middleware.ts`
Depuis Next 16, `middleware.ts` s'appelle `proxy.ts` (meme role). Repartir sa logique :
- redirect / guard d'auth -> `beforeLoad` du root ou d'un layout `_xxx` (§14 option A) ;
- headers statiques -> `nitro({ routeRules })` (§20) ;
- logique par requete (logs, 404 custom, reecriture) -> request middleware global :
```ts
// src/start.ts  (fichier d'entree optionnel, detecte automatiquement)
import { createMiddleware, createStart } from '@tanstack/react-start'

const requestLogger = createMiddleware().server(async ({ request, next }) => {
  const res = await next()
  return res
})

export const startInstance = createStart(() => ({
  requestMiddleware: [requestLogger],
}))
```
**Piege** : un `proxy.ts` qui fait `fetch('http://127.0.0.1:PORT/sitemap.xml')` pour connaitre les routes valides -> appeler directement la fonction qui construit le sitemap (pas d'aller-retour HTTP vers soi-meme).

### `instrumentation-client.ts` / `instrumentation.ts`
| Next.js | TanStack Start |
|---|---|
| `instrumentation-client.ts` (execute au chargement client) | `import './instrumentation-client'` dans une entree client `src/client.tsx`, ou dans un `useEffect` du composant root |
| `instrumentation.ts` -> `register()` | appel depuis l'entree serveur `src/server.ts` ou un request middleware (`src/start.ts`) |

Les entrees `src/start.ts`, `src/client.tsx` et `src/server.ts` sont optionnelles : TanStack Start les detecte si elles existent.

### `next/dynamic`
```tsx
// Next.js
const Chart = dynamic(() => import('./chart'))
const Map = dynamic(() => import('./map'), { ssr: false })

// TanStack Start
import { lazy, Suspense } from 'react'
import { ClientOnly } from '@tanstack/react-router'
const Chart = lazy(() => import('./chart'))
const Map = lazy(() => import('./map'))

<Suspense fallback={null}><Chart /></Suspense>
<ClientOnly fallback={null}><Suspense fallback={null}><Map /></Suspense></ClientOnly>
```
`lazy` exige un export `default` : sinon `lazy(() => import('./x').then(m => ({ default: m.X })))`.

### `next/og` (`ImageResponse`)
`next/og` repose sur `satori` (JSX -> SVG) + `resvg` (SVG -> PNG). Equivalent :
```ts
// src/routes/og[.]png.tsx  (.tsx car JSX)
import { createFileRoute } from '@tanstack/react-router'
import satori from 'satori'
import { Resvg } from '@resvg/resvg-js'

export const Route = createFileRoute('/og.png')({
  server: {
    handlers: {
      GET: async () => {
        const svg = await satori(<div style={{ display: 'flex' }}>...</div>, { width: 1200, height: 630, fonts: [/* charger un .ttf */] })
        const png = new Resvg(svg).render().asPng()
        return new Response(png, { headers: { 'Content-Type': 'image/png' } })
      },
    },
  },
})
```
`satori` n'embarque aucune police : en fournir une explicitement. Si l'image est fixe, la generer une fois et la poser dans `public/`.

### Fichiers de metadata
| Next.js | TanStack Start |
|---|---|
| `app/sitemap.ts` | `src/routes/sitemap[.]xml.ts` -> `GET` renvoie le XML (`Content-Type: application/xml`) |
| `app/robots.ts` | `src/routes/robots[.]txt.ts` -> `text/plain` |
| `app/manifest.ts` | `src/routes/manifest[.]webmanifest.ts` -> `application/manifest+json` |
| `opengraph-image.tsx`, `icon.tsx` | statique dans `public/` ou route `satori` ; declarer dans `head()` |
| `generateStaticParams` | supprimer (SSR) ; SSG voulu -> `tanstackStart({ prerender: { enabled: true } })` |
| `generateMetadata` | `head: ({ loaderData }) => ({ meta: [...] })` |
| `import type { Metadata } from 'next'` | supprimer avec l'objet `metadata` (remplace par `head()`) |
