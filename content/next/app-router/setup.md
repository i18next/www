---
description: "Set up next-i18next in an App Router app: the language in the address, and translations in Server and Client Components."
---

# App Router setup

## 1. Install

```bash
npm install next-i18next i18next react-i18next
```

### Next.js before 16.3

`getT()` reads the language from Next.js's root params (`next/root-params`), which Next.js has out of the box since 16.3. With an older version:

| Next.js | What it needs |
|---|---|
| 15.5 to 16.2 | Set `experimental: { rootParams: true }` in your Next.js config, or the build stops with "'next/root-params' can only be imported when `experimental.rootParams` is enabled". With `cacheComponents: true`, 16.0 to 16.2 have it on already |
| 15.0 to 15.4 | Nothing: the language comes from the header the proxy sets. webpack warns that it can't resolve `next/root-params`. Pages are only prerendered if you pass the language: `getT('home', { lng })`, as in a [static export](static-export.md) |
| 14 | An alias, or the build stops with "Can't resolve 'next/root-params'". Then the same as for 15.0 to 15.4 |

```js
// next.config.mjs, for Next.js 14 only
export default {
  webpack: (config) => {
    config.resolve.alias = { 'next/root-params': false, ...config.resolve.alias }
    return config
  },
}
```

## 2. Translation files

Put the JSON files in `app/i18n/locales/` and load them with a `resourceLoader` (next step). The bundler then includes them, so this works on every host, serverless platforms included:

```
app/i18n/locales/en/common.json
app/i18n/locales/en/home.json
app/i18n/locales/en/footer.json
app/i18n/locales/de/common.json
app/i18n/locales/de/home.json
app/i18n/locales/de/footer.json
```

Files in `public/locales/` work without a `resourceLoader`, but only with local or traditional hosting: on serverless platforms (Vercel, AWS Lambda) the files in `public/` are served from a CDN and are not on the file system at run time.

## 3. Configuration

Create a config file (e.g., `i18n.config.ts`):

```ts
import type { I18nConfig } from 'next-i18next/proxy'

const i18nConfig: I18nConfig = {
  supportedLngs: ['en', 'de'],
  fallbackLng: 'en',
  defaultNS: 'common',
  ns: ['common', 'home', 'footer'],
  // bundled with the app, so it works on every host
  resourceLoader: (language, namespace) =>
    import(`./app/i18n/locales/${language}/${namespace}.json`),
}

export default i18nConfig
```

The `resourceLoader` uses a dynamic `import()`, which the bundler can trace, so the files end up in the serverless function bundle. Without a `resourceLoader`, next-i18next reads `public/locales/` from the file system at run time.

Import `I18nConfig` from `next-i18next/proxy` (not from `next-i18next`) to keep the config file Edge-safe.

## 4. Proxy

Create `proxy.ts` at your project root (Next.js 16+ replaces `middleware.ts` with `proxy.ts`):

```ts
import { createProxy } from 'next-i18next/proxy'
import i18nConfig from './i18n.config'

export const proxy = createProxy(i18nConfig)

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|assets|favicon.ico|sw.js|site.webmanifest|manifest.webmanifest|robots.txt|sitemap.xml).*)'],
}
```

The matcher leaves out the root metadata files (`app/robots.ts`, `app/sitemap.ts`, `app/manifest.ts`). If your sitemap is a localized route instead (`app/[lng]/sitemap.ts`), take `sitemap.xml` out of the matcher, so the proxy still sends `/sitemap.xml` to a language.

> **Note**: `createMiddleware` from `next-i18next/middleware` is still available for projects on Next.js < 16.

The proxy:
- Detects language from cookie > Accept-Language header > fallback
- Redirects bare URLs to locale-prefixed paths (e.g., `/about` -> `/en/about`): for addresses typed by hand and links from outside your app; your own links carry the language (see [Links](#10-links-locale-in-path))
- Sets a custom header (`x-i18next-current-language`) for Server Components
- Persists the language in a cookie, but only when it changed: a cookie written by the proxy counts as a modified cookie for Next, and a modified cookie makes every Server Action revalidate and refetch the page. Set `persistCookie: false` if another system owns that cookie, and `cookieOptions` to scope it (e.g. `{ domain: '.example.com', secure: true }`)

## 5. Server module

Set the config of your app once, in a module of its own, and import `getT` from it everywhere on the server:

```ts
// i18n.server.ts
import { initServerI18next } from 'next-i18next/server'
import i18nConfig from './i18n.config'

export const { getT, getResources, generateI18nStaticParams } =
  initServerI18next(i18nConfig)
```

Layouts, pages, `generateMetadata` and Route Handlers import from this module, so the config is always set before the first `getT()`. Next.js's own [internationalization guide](https://nextjs.org/docs/app/guides/internationalization) works the same way: pages import their translations from one module. The examples import it as `@/i18n.server`, with the `@/` alias that create-next-app sets up.

Before next-i18next 16.6.0, use `createServerI18next` here (16.3 and later). It returns the same functions, bound to the config you pass, and is still there for apps with several configs, [one per tenant](../guides/multi-tenant.md) or per root layout: `initServerI18next` sets one for the whole process. It does not set the config of the app, which `I18nProvider` without props and `useT` in Server Components need (steps 6 and 7).

## 6. Root layout

Move the layout and the pages of your app into `app/[lng]/`. There must be no `app/layout.tsx` above it: `app/[lng]/layout.tsx` is the root layout.

```tsx
// app/[lng]/layout.tsx
import { I18nProvider } from 'next-i18next/client'
import { getT, generateI18nStaticParams } from '@/i18n.server'

export async function generateStaticParams() {
  return generateI18nStaticParams()
}

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const { lng } = await getT()

  return (
    <html lang={lng}>
      <body>
        <I18nProvider>{children}</I18nProvider>
      </body>
    </html>
  )
}
```

`I18nProvider` hands the translations to the Client Components. Without a `language` (next-i18next 16.6.0 and later) it takes everything from the server config:
- the language of the request
- the translations of the namespaces in `ns`, in that language and its fallbacks; the other languages are not sent
- `supportedLngs`, `defaultNS`, `fallbackLng` and the locale paths

A namespace that a Client Component uses has to be in `ns`: the browser gets only these and shows the keys of others. Props you pass win. To send fewer namespaces, choose them:

```tsx
const { i18n, lng } = await getT()
// the current language and the fallback language
const resources = getResources(i18n, ['common'], [lng, 'en'])

<I18nProvider resources={resources}>{children}</I18nProvider>
```

`I18nProvider` never takes over `i18nextOptions` and `use`: a function cannot be passed to a Client Component, and backend options may hold an API key that must not reach the browser. Pass the options the browser needs as `i18nextOptions`, and options that are functions from a [Client Component of your own](#passing-language-and-translations-yourself).

### Passing language and translations yourself

Before 16.6.0, and when a Client Component of yours renders `I18nProvider`, compute the language and the translations in the layout and pass them:

```tsx
const { i18n, lng } = await getT()
const resources = getResources(i18n, undefined, [lng, 'en'])

<I18nProvider language={lng} resources={resources} fallbackLng="en">
  {children}
</I18nProvider>
```

Pass `defaultNS` and `supportedLngs` as well if your config sets them.

### Without a server module <a id="with-initserveri18next-instead"></a>

You can also call `initServerI18next(i18nConfig)` at module scope in the root layout and import `getT` from `next-i18next/server`. It then has to run in the process before the first `getT()`. Next loads the root layout before anything below it, but a Route Handler is bundled in its own layer and may call `getT()` first. The server module has no such order.

## 7. Server Components

```tsx
// app/[lng]/page.tsx
import { getT } from '@/i18n.server'

export default async function Home() {
  const { t } = await getT('home')
  return <h1>{t('title')}</h1>
}

export async function generateMetadata() {
  const { t } = await getT('home')
  return { title: t('meta_title') }
}
```

`getT()` resolves the language from the `[lng]` root param (via `next/root-params`) before falling back to the proxy header and cookie. Reading a root param does not opt the route out of static prerendering, so `getT()` is safe in prerendered routes (including with `cacheComponents: true`). Route Handlers and Server Actions have no root params: pass `{ lng }` explicitly there.

With `cacheComponents: true`, `next dev` reports "uncached data" at a `getT()` call when that render reads translations from disk with `fs`, once per language: with an `fs`-based `resourceLoader` (like the one in [In development](#in-development)), or without a `resourceLoader`, where locale files are read from `public/locales`. An `import()`-based `resourceLoader` does not trigger it. Either way it is file I/O in the dev render, not a dynamic route: `next build` is the check to trust, and it prerenders every locale.

For texts with markup, import `Trans` from `next-i18next/client`:

```tsx
import { Trans } from 'next-i18next/client'
import { getT } from '@/i18n.server'

export default async function Page() {
  const { t } = await getT()
  return (
    <Trans t={t} i18nKey="welcome">
      Welcome to <strong>next-i18next</strong>
    </Trans>
  )
}
```

Before 16.6.0, import it from `react-i18next/TransWithoutContext` in Server Components and pass `i18n` from `getT()` as well.

### Components for both sides

`useT` and `Trans` from `next-i18next/client` also work in Server Components that are not `async` (16.6.0 and later). A component without `'use client'` can then be imported by Server and Client Components alike, and needs one version only:

```tsx
// components/Footer.tsx
import Link from 'next/link'
import { useT, Trans } from 'next-i18next/client'

export function Footer() {
  const { t, i18n } = useT('footer')
  return (
    <footer>
      <p>{t('description')}</p>
      <Trans t={t} i18nKey="madeBy">
        Made by <Link href={`/${i18n.resolvedLanguage}/about`}>us</Link>
      </Trans>
    </footer>
  )
}
```

In a Server Component, `useT` uses the config set with `initServerI18next()`. The root layout above imports the server module, so it is set on every page.

React has no hooks in `async` components: use `await getT()` there.

## 8. Client Components

```tsx
'use client'
import { useT } from 'next-i18next/client'

export default function Counter() {
  const { t } = useT('home')
  return <button>{t('click_me')}</button>
}
```

`useT` works in both locale-in-path (`/en/about`) and no-locale-path modes. `I18nProvider` follows the `[lng]` or `[locale]` route param when there is one; `useT` itself does not subscribe to the URL, so rewriting it (`history.replaceState`, `?page=`) does not re-render its callers.

For the `Trans` component in Client Components:

```tsx
'use client'
import { Trans, useT } from 'next-i18next/client'

export default function Greeting() {
  const { t } = useT()
  return <Trans t={t} i18nKey="greeting">Hello <strong>world</strong></Trans>
}
```

## 9. Language switching (locale-in-path)

When the locale is part of the URL path (e.g., `/en/about` → `/de/about`), switch languages by navigating to the new locale prefix:

```tsx
'use client'
import { usePathname, useRouter } from 'next/navigation'

export function LanguageSwitcher({ supportedLngs }: { supportedLngs: string[] }) {
  const pathname = usePathname()
  const router = useRouter()

  const switchLocale = (locale: string) => {
    const segments = pathname.split('/')
    segments[1] = locale
    router.push(segments.join('/'))
  }

  return (
    <div>
      {supportedLngs.map((lng) => (
        <button key={lng} onClick={() => switchLocale(lng)}>{lng}</button>
      ))}
    </div>
  )
}
```

With [translated paths](translated-paths.md), use `getInternalPath` and `getLocalizedPath` instead of replacing the first segment. For the no-locale-path mode (cookie-based), see `useChangeLanguage` in [No-locale-path mode](no-locale-path.md).

## 10. Links (locale-in-path)

Put the language in every link of your app. In a Server Component, take it from `params`:

```tsx
import Link from 'next/link'

export default async function Nav({ params }: { params: Promise<{ lng: string }> }) {
  const { lng } = await params
  return (
    <nav>
      <Link href={`/${lng}`}>Home</Link>
      <Link href={`/${lng}/about`}>About</Link>
    </nav>
  )
}
```

In a Client Component, or a [component for both sides](#components-for-both-sides), take it from `useT().i18n.resolvedLanguage`. With [hideDefaultLocale](hide-default-locale.md) or [translated paths](translated-paths.md), `getLocalizedPath('/about', lng, i18nConfig)` from `next-i18next` builds the address.

A link without the language (`<Link href="/about">`) goes through the proxy's redirect, which takes the language from the cookie. The proxy writes the cookie from the page a request comes from, so that prefetching a link in another language cannot change it; right after a switch it still holds the previous language. Next.js also keeps where a prefetched link redirected to for a few minutes. So bare links can switch the language back and forth while you navigate. For addresses without a language, use [`localeInPath: 'internal'`](internal-locale-mode.md) instead.

## In development

Set `reloadOnPrerender: process.env.NODE_ENV === 'development'` to see edits to the translation files without restarting `next dev` (it has no effect in production; leave it off with `cacheComponents: true`, where re-reading the files is uncached I/O), and, because the bundler caches JSON loaded with `import()`, read the files with `fs` in development:

```ts
const resourceLoader: I18nConfig['resourceLoader'] =
  process.env.NODE_ENV === 'development'
    ? async (lng, ns) => {
        const fs = await import('fs/promises')
        const path = await import('path')
        const content = await fs.readFile(
          path.resolve(process.cwd(), `app/i18n/locales/${lng}/${ns}.json`),
          'utf-8'
        )
        return JSON.parse(content)
      }
    : (lng, ns) => import(`./app/i18n/locales/${lng}/${ns}.json`)
```
