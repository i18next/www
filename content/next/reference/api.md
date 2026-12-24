---
description: "Every export of next-i18next, by entry point, so you know what to import where."
---

# API reference

## `next-i18next` (root export)

| Export | Description |
|---|---|
| `defineConfig(config)` | Type-safe config helper (identity function) |
| `getLocalizedPath(path, lng, config)` | Public path of an internal route in a language, with locale prefix and [translated paths](../app-router/translated-paths.md): `'/contact'` -> `'/de/kontakt'` |
| `getInternalPath(pathname, config)` | Language and internal route of a public path: `'/de/kontakt'` -> `{ lng: 'de', path: '/contact' }` |
| `normalizeConfig(config)` | Fill in defaults and validate config |
| `I18nConfig` | Config type |

## `next-i18next/proxy` (also available as `next-i18next/middleware`)

| Export | Description |
|---|---|
| `createProxy(config)` | Returns a Next.js proxy function (for `proxy.ts`) |
| `createMiddleware(config)` | Alias for `createProxy` (for `middleware.ts` on Next.js < 16) |
| `defineConfig`, `normalizeConfig`, `I18nConfig` | Re-exported for Edge-safe config usage |

## `next-i18next/server`

| Export | Description |
|---|---|
| `initServerI18next(config)` | Sets the config of the app: for `getT` from `next-i18next/server`, and in Server Components for `useT` and `I18nProvider` from `next-i18next/client`. Call it once, at module scope of your [server module](../app-router/setup.md#5-server-module): an app has one such config. Since 16.6.0 it returns `{ getT, getResources, generateI18nStaticParams }` |
| `createServerI18next(config)` | Returns `{ getT, getResources, generateI18nStaticParams }` bound to `config`, with an i18next instance of its own and without setting the config of the app: for several configs in one app, [one per tenant](../guides/multi-tenant.md) or per root layout, and for the server module before 16.6.0 |
| `getT(ns?, options?)` | Get `{ t, i18n, lng }` for Server Components. Options: `{ lng?, keyPrefix? }`. Since 16.5.3 `lng` and the language header are matched against `supportedLngs`: an unsupported `lng` gives `fallbackLng` |
| `getResources(i18n, namespaces?, languages?)` | Extract loaded resources for client hydration. The shared instance preloads every supported language by default, so pass `languages` (e.g. `[lng, fallbackLng]`) to keep the serialized payload small. Include the fallback language, or keys missing from the current one have nothing to fall back to on the client |
| `generateI18nStaticParams()` | Returns `[{ lng: 'en' }, { lng: 'de' }, ...]` for `generateStaticParams`, keyed by `localeParamName` (`generateI18nStaticParams<'locale'>()` narrows the type) |

## `next-i18next/client`

| Export | Description |
|---|---|
| `I18nProvider` | Hands language and translations to the Client Components. In a Server Component every prop is optional since 16.6.0: without `language` it takes the language, the translations, `supportedLngs`, `defaultNS`, `fallbackLng` and the locale paths from the server config, never `i18nextOptions` or `use`. See [Root layout](../app-router/setup.md#6-root-layout) |
| `useT(ns?, options?)` | Translation hook for Client Components (works in all modes) and, since 16.6.0, for Server Components that are not `async`. See [Components for both sides](../app-router/setup.md#components-for-both-sides) |
| `useChangeLanguage(cookieName?, cookieOptions?)` | Language switcher hook for no-locale-path and internal mode; `cookieOptions` takes the same attributes as the config option |
| `Trans` | `Trans` from `react-i18next`. In a Server Component, pass it the `t` from `getT()` or `useT()` and it renders on the server (since 16.6.0, without an `i18n` prop). Without `t` it is a Client Component there as well |

## `next-i18next/icu` and `next-i18next/mf2`

| Export | Description |
|---|---|
| `I18nProvider` | `I18nProvider` from `next-i18next/client` with i18next-icu (`/icu`) or i18next-mf2 (`/mf2`) registered on the client instance. Works the same. See [ICU and MF2 with the App Router](../app-router/icu-and-mf2.md) |

## `next-i18next/pages`

| Export | Description |
|---|---|
| `appWithTranslation` | HOC for `_app` |
| `useTranslation` | Translation hook (re-exported from react-i18next) |
| `Trans`, `I18nContext`, `withTranslation` | Re-exported from react-i18next |

## `next-i18next/pages/serverSideTranslations`

| Export | Description |
|---|---|
| `serverSideTranslations(locale, ns?, config?, extraLocales?)` | Load translations for `getStaticProps` / `getServerSideProps` |
