# Repository Guidelines

"Biblioteka ABE": a read-only book catalog over the Wolne Lektury public API, built with Next.js 16 App Router, React 19, next-intl (Polish only) and SCSS. It is one of six sibling implementations (angular, astro, next-js, nuxt, react, vue). Read @context/map/repo-map.md before touching more than one layer; `context/foundation/` holds living docs once they exist.

## Hard Rules

- Every push to `main` is built and deployed to production by Vercel. There is no CI and there are no tests, so run the local gate below before pushing.
- List thumbnails: `simple_thumb` and `cover_thumb` from `/api/books/` return 404. Build list images from `cover` prefixed with `https://wolnelektury.pl/media/`, as @src/modules/product/infrastructure/adapters/ProductListAdapter.ts does.
- `ProductBox` renders as a Server Component on the home page (via `PopularProducts`, no `"use client"`) and as a Client Component on `/products`. Do not give it event handlers (`onError`, `onClick`) or hooks other than `useTranslations`; `next build` fails at prerender. Put interactivity in a separate `"use client"` component.
- Serialize `Product` instances with `JSON.parse(JSON.stringify(...))` before passing them to a `"use client"` page, as @src/app/products/page.tsx does.
- Keep @src/styles/_tokens.scss identical in all six `katalog-ksiazek-*` repos (angular's copy differs only in its header comment). Change tokens in all six or not at all. Use its variables instead of new hex colors.
- Keep `robots: "noindex, nofollow"` in @src/app/layout.tsx; indexing is disabled on purpose.
- Never write to `context/archive/`.

## Project Structure

- `src/app/`: routes only (`/`, `/products`, `/products/[id]`) plus `loading.tsx`/`not-found.tsx`. Pages call `productFacade` and pass data down. Paths live in @src/app/routes.ts.
- `src/modules/product/{domain,application,infrastructure,presentation}/`: the only real module. All HTTP goes through @src/modules/product/infrastructure/api-services/ProductApiService.ts; DTO to `Product` mapping goes in `infrastructure/adapters/`.
- `src/modules/shared/ui/`, `src/modules/banner/`: layout chrome and the home banner.
- UI strings go in @src/translations/pl.json and are read with `useTranslations`; do not hardcode Polish text in components.
- SCSS sits next to its component (`Component/Component.scss`, BEM classes); `_variables` and `_mixins` are auto-injected by @next.config.ts.

## Commands

Scripts are in @package.json. Local gate:

- `npm run lint`: ESLint 9 flat config (@eslint.config.mjs).
- `npx tsc --noEmit`: type-check (no script exists).
- `npm run build`: catches Server/Client Component errors that lint and tsc miss.

## Commits

One-line, lowercase, Conventional prefix (`feat:`, `fix:`, optional scope such as `feat(product):`), single author, no AI co-author trailer. @README.md mentions TanStack Query, but it was removed in commit 8f783b0; trust the code.
