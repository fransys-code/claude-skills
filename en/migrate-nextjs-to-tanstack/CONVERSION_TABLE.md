# Conversion Table: Next.js App Router -> TanStack Start

Exhaustive reference to load during migration. All patterns come from TanStack Intent (official skill registry) and the TanStack Start migration guide.

**Path convention**: the migration renames `src/app/` -> `src/routes/` (TanStack Start default) via `git mv` in Phase 1. All target paths below refer to `src/routes/`.

## 1. File structure

| Next.js | TanStack Start | Notes |
|---|---|---|
| `src/app/layout.tsx` | `src/routes/__root.tsx` | Root route, exports `Route = createRootRoute(...)` |
| `src/app/page.tsx` | `src/routes/index.tsx` | Index route |
| `src/app/posts/page.tsx` | `src/routes/posts.tsx` | Route segment |
| `src/app/posts/[slug]/page.tsx` | `src/routes/posts/$slug.tsx` | Dynamic param |
| `src/app/posts/[...slug]/page.tsx` | `src/routes/posts/$.tsx` | Catch-all (splat) |
| `src/app/api/foo/route.ts` | `src/routes/api/foo.ts` | API route via `server.handlers` |
| `src/app/loading.tsx` | -> `pendingComponent` in the route | No file convention |
| `src/app/error.tsx` | -> `errorComponent` in the route | No file convention |
| `src/app/not-found.tsx` | -> `notFoundComponent` in `__root` | Root-level configuration |
| `src/app/(marketing)/page.tsx` (without `layout.tsx`) | `src/routes/(marketing)/index.tsx` | `(group)` = organization folder, no layout, does not appear in the URL |
| `src/app/(marketing)/layout.tsx` | `src/routes/_marketing.tsx` + children in `src/routes/_marketing/` | Pathless layout = `_` prefix, renders `<Outlet />` |
| `middleware.ts` | Logic in `beforeLoad` (`_authed` layout) or `createMiddleware` | Case by case |
| `next.config` headers/redirects | `nitro({ routeRules })` in `vite.config.ts` | See §20 |
| Dynamic `public/robots.txt` (`app/robots.ts`) | `src/routes/robots[.]txt.ts` with `server.handlers.GET` | `[.]` escapes the dot in the route name |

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
      { charSet: 'utf-8' },  // Next injected these automatically: declare here
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { title: 'My App' },
      { name: 'description', content: '...' },
    ],
    links: [
      { rel: 'stylesheet', href: appCss },  // global CSS (Tailwind) via ?url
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

## 3. Page route (static)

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

## 4. Dynamic route with loader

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

### Loader depending on a search param: `loaderDeps` MANDATORY
```tsx
export const Route = createFileRoute('/search')({
  validateSearch: z.object({ q: z.string().optional() }),
  loaderDeps: ({ search }) => ({ q: search.q }),
  loader: ({ deps }) => searchPosts({ data: { q: deps.q } }),
  component: Search,
})
```
Without `loaderDeps`, the loader only re-runs when path params change: changing only `?q=` updates the URL but not the data.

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
// src/lib/actions.ts  (outside src/routes/ to avoid being treated as a route)
import { createServerFn } from '@tanstack/react-start'
import { z } from 'zod'

export const createPost = createServerFn({ method: 'POST' })
  .validator(z.object({ title: z.string() }))
  .handler(async ({ data }) => {
    await db.post.create({ data: { title: data.title } })
  })

// Client-side usage: await createPost({ data: { title: 'Hello' } })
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

**Note**: import from `@tanstack/react-router` (not `@tanstack/react-start/server`). Server routes and UI routes share the same `createFileRoute`; the `server.handlers` property distinguishes an API route from a UI route. A route can even contain both (`component` + `server.handlers`).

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

**WARNING**: no template literal in `to`. Always separate params/search.

## 10. Programmatic navigation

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
if (canGoBack) router.history.back()  // back (navigate({ to: '..' }) goes up to the parent, it is NOT a back)
router.invalidate()                   // equivalent of router.refresh()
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

### TanStack Start - Option A: beforeLoad on a pathless layout (simple auth)
```tsx
// src/routes/_authed.tsx  -> protected routes go in src/routes/_authed/
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/_authed')({
  beforeLoad: async () => {
    const session = await getSession()  // createServerFn that reads the cookie
    if (!session) {
      throw redirect({ to: '/login' })
    }
    return { session }  // available in the context of child routes
  },
  component: () => <Outlet />,
})
```
**Warning**: an `(authed)/` folder can NOT carry a `beforeLoad` (route group = organization only). The `_` prefix is required.

### TanStack Start - Option B: Server fn middleware
```ts
import { createMiddleware, createServerFn } from '@tanstack/react-start'

// type: 'function' for a server function middleware (without type -> request middleware)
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

// NotFound (in __root.tsx)
export const Route = createRootRoute({
  notFoundComponent: () => <NotFound />,
  ...
})
```

## 16. Vite config (CRITICAL)

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
import { nitro } from 'nitro/vite'

export default defineConfig({
  server: {
    port: 3000,  // preserve Next.js dev port
    allowedHosts: ['<project>.dev.example.com'],  // if exposed via a local reverse proxy
  },
  resolve: {
    tsconfigPaths: true,  // required for @/* alias inherited from Next.js (native in Vite 8)
  },
  plugins: [
    tanstackStart({ srcDirectory: 'src' }),  // routesDirectory: 'src/routes' by default
    react(),  // MANDATORY: AFTER tanstackStart()
    tailwindcss(),
    nitro(),  // MANDATORY: generates .output/server/index.mjs (node-server preset by default)
  ],
})
```

**Notes**:
- The migration moves `src/app` -> `src/routes` (TanStack Start default) via `git mv` in Phase 1, so no need to override `routesDirectory`.
- Without `nitro()`, `vite build` outputs to `dist/` and the `start` script fails.
- Deps that crash once bundled as ESM (`__dirname is not defined`): `nitro({ traceDeps: ['<pkg>*'] })`.
- VPS deployment (default target): `node-server` preset (Nitro default, nothing to configure). Do NOT set `preset: 'vercel'`. See §21.

## 17. router.tsx

```tsx
// src/router.tsx
import { createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

// The name `getRouter` is REQUIRED: it is the export TanStack Start imports.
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

`.gitignore`: add `.output/`, `dist/`, `.tanstack/` (and remove `.next/`). Also add `src/routeTree.gen.ts` (regenerated by `vite dev`/`vite build`; on a clean clone, run a build before `tsc`).

## 19. Environment variables

| Next.js | TanStack Start |
|---|---|
| `process.env.NEXT_PUBLIC_API_URL` (client) | `import.meta.env.VITE_PUBLIC_API_URL` |
| `NEXT_PUBLIC_API_URL=...` in `.env*` | `VITE_PUBLIC_API_URL=...` |
| `process.env.DATABASE_URL` (Server Component) | `process.env.DATABASE_URL` inside a `createServerFn` / `server.handlers` only |

- Vite only exposes `VITE_`-prefixed variables to the client: `VITE_PUBLIC_*` keeps the "public" readability.
- A server variable read outside `createServerFn` is also evaluated client-side -> `undefined` + potential leak if you prefix it `VITE_`.
- **Also rename in the VPS `.env`** before deployment: the number 1 cause of broken prod after migration. `VITE_*` variables are inlined AT BUILD: they must be visible during `docker build` (`.env` copied into the context, or `ARG`), not only via `env_file` at runtime.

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
Internal rewrites (`/a` served by `/b`) have no direct equivalent: rename the route or use a `server.handlers` that delegates. Log in `MIGRATION_NOTES.md`.

## 21. Deployment: Vercel -> VPS (Docker + Traefik)

Default target: GitHub push, then `./deploy/deployer.sh` run ON the VPS (pull, image build, container replacement). If `LOCAL.md` names a model project, reuse its files.

| Vercel | VPS |
|---|---|
| Automatic build on push | `deploy/deployer.sh` on the server (pull + `docker compose up -d --build`) |
| Dashboard env vars | `.env` at the root of the server clone (chmod 600, never committed) |
| `vercel.json` crons | VPS cron (`curl` on the route + secret) or dedicated script |
| `vercel.json` headers/redirects | `nitro({ routeRules })` or Traefik middleware (`deploy/traefik-<project>.yml`) |
| Vercel domain + TLS | Reverse proxy route (Traefik, Caddy...) + Let's Encrypt certificate |
| `@vercel/analytics`, `@vercel/og`... | To be removed |

### Dockerfile
```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY --from=oven/bun:1.3.8-slim /usr/local/bin/bun /usr/local/bin/bun
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
# MANDATORY: otherwise dev JSX runtime -> all SSR pages return 500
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
    networks: [proxy]   # reverse proxy external network (+ database network if shared)

networks:
  proxy:
    external: true   # created by the reverse proxy stack: never create or delete it here
```

No published port: the reverse proxy reaches the container by its name on the `proxy` network (adapt to the real name, see `LOCAL.md`).

### Server-side to-do (list in MIGRATION_NOTES.md, the skill does not run them)
1. Clone the repo on the VPS, create `.env` (chmod 600) with the renamed variables.
2. Declare the route in the reverse proxy (e.g. merge `deploy/traefik-<project>.yml` into the Traefik dynamic config).
3. Point the domain DNS to the VPS.
4. Recreate the crons from the old `vercel.json`.
5. First `./deploy/deployer.sh main`.

## 22. Next 15/16: proxy.ts, instrumentation, next/dynamic, next/og, metadata files

### `proxy.ts` (Next 16) / `middleware.ts`
Since Next 16, `middleware.ts` is called `proxy.ts` (same role). Split its logic:
- redirect / auth guard -> `beforeLoad` of the root or of an `_xxx` layout (§14 option A);
- static headers -> `nitro({ routeRules })` (§20);
- per-request logic (logs, custom 404, rewriting) -> global request middleware:
```ts
// src/start.ts  (optional entry file, auto-detected)
import { createMiddleware, createStart } from '@tanstack/react-start'

const requestLogger = createMiddleware().server(async ({ request, next }) => {
  const res = await next()
  return res
})

export const startInstance = createStart(() => ({
  requestMiddleware: [requestLogger],
}))
```
**Pitfall**: a `proxy.ts` that does `fetch('http://127.0.0.1:PORT/sitemap.xml')` to know the valid routes -> directly call the function that builds the sitemap (no HTTP round trip to itself).

### `instrumentation-client.ts` / `instrumentation.ts`
| Next.js | TanStack Start |
|---|---|
| `instrumentation-client.ts` (runs on client load) | `import './instrumentation-client'` in a client entry `src/client.tsx`, or in a `useEffect` of the root component |
| `instrumentation.ts` -> `register()` | call from the server entry `src/server.ts` or a request middleware (`src/start.ts`) |

The `src/start.ts`, `src/client.tsx` and `src/server.ts` entries are optional: TanStack Start detects them if they exist.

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
`lazy` requires a `default` export: otherwise `lazy(() => import('./x').then(m => ({ default: m.X })))`.

### `next/og` (`ImageResponse`)
`next/og` relies on `satori` (JSX -> SVG) + `resvg` (SVG -> PNG). Equivalent:
```ts
// src/routes/og[.]png.tsx  (.tsx because JSX)
import { createFileRoute } from '@tanstack/react-router'
import satori from 'satori'
import { Resvg } from '@resvg/resvg-js'

export const Route = createFileRoute('/og.png')({
  server: {
    handlers: {
      GET: async () => {
        const svg = await satori(<div style={{ display: 'flex' }}>...</div>, { width: 1200, height: 630, fonts: [/* load a .ttf */] })
        const png = new Resvg(svg).render().asPng()
        return new Response(png, { headers: { 'Content-Type': 'image/png' } })
      },
    },
  },
})
```
`satori` bundles no font: provide one explicitly. If the image is fixed, generate it once and put it in `public/`.

### Metadata files
| Next.js | TanStack Start |
|---|---|
| `app/sitemap.ts` | `src/routes/sitemap[.]xml.ts` -> `GET` returns the XML (`Content-Type: application/xml`) |
| `app/robots.ts` | `src/routes/robots[.]txt.ts` -> `text/plain` |
| `app/manifest.ts` | `src/routes/manifest[.]webmanifest.ts` -> `application/manifest+json` |
| `opengraph-image.tsx`, `icon.tsx` | static in `public/` or `satori` route; declare in `head()` |
| `generateStaticParams` | remove (SSR); SSG wanted -> `tanstackStart({ prerender: { enabled: true } })` |
| `generateMetadata` | `head: ({ loaderData }) => ({ meta: [...] })` |
| `import type { Metadata } from 'next'` | remove along with the `metadata` object (replaced by `head()`) |
