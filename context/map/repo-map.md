# Mapa repozytorium: katalog-ksiazek-next-js

Stan na 2026-12-16 (HEAD `c37b917`). Źródła: `git log --name-only` (25 commitów, 2026-01-04 – 2026-12-16), `git ls-files` (87 plików), ręczny grep importów.

## 1. TL;DR

- „Biblioteka ABE”: katalog książek tylko do odczytu, dane z API Wolnych Lektur (`https://wolnelektury.pl/api/books/`, `/api/books/<slug>/`). Źródło: `src/modules/product/infrastructure/api-services/ProductApiService.ts`.
- Stos: Next.js 16.1 App Router, React 19.2, next-intl (tylko `pl`), axios, SCSS. Źródło: `package.json`, `src/i18n.ts`.
- Jeden realny moduł domenowy (`product`) w warstwach domain / application / infrastructure / presentation; `app/` to cienkie trasy. Źródło: `git ls-files src`.
- Praca skupia się w `product/presentation` (76 dotknięć plików w historii, najwięcej ze wszystkich obszarów).
- Boli: mieszanie Server/Client Components (ten sam `ProductBox` w obu trybach), zależność od kształtu odpowiedzi API (miniatury 404), brak testów i CI przy auto-deployu z `main`.

```mermaid
flowchart TD
  APP["src/app (trasy, loading, not-found)"] --> PRES["product/presentation"]
  APP --> APPL["product/application (ProductFacade)"]
  PRES --> APPL
  PRES --> DOM["product/domain (Product, interfejsy)"]
  APPL --> INFRA["product/infrastructure (ApiService, adaptery)"]
  APPL --> DOM
  INFRA --> DOM
  INFRA --> WL[("API Wolne Lektury + XML licencji")]
  SHARED["shared/ui, banner"] -.->|"import @/app/routes"| APP
  PRES --> SHARED
```

## 2. Teren

| Obszar | Rola | Aktywność (dotknięcia plików, cała historia) |
|---|---|---|
| `src/modules/product/presentation/` | strony i komponenty UI, w tym klienckie filtry | 76 – rdzeń pracy |
| `src/modules/shared/ui/` | Header, Footer, Navigation, Breadcrumbs, Skeleton | 24 |
| `src/modules/product/infrastructure/` | HTTP (axios), adaptery DTO→`Product`, parsowanie licencji z XML | 14 |
| `src/modules/product/domain/` | `Product.ts`, interfejsy, `ProductFilterService` | 9 |
| `src/app/` | 3 trasy + loading/not-found/global-error, `routes.ts` | 46 łącznie |
| `src/styles/` | `_tokens.scss` (wspólny z siostrzanymi repo), mixiny, globalne | małe, ale szerokie zmiany (`968c199`) |
| `src/translations/pl.json` | wszystkie teksty UI | 5 |

- Moduły głębokie: `product/infrastructure` (API + XML licencji, Range `bytes=0-16383`) i `product/presentation/pages` (`ProductCardPage.tsx` 126 linii, `ProductListingPage.tsx` 105). Płytkie: `banner/` (1 komponent), `application/` (2 fasady przekazujące wywołania).
- Aktywność w czasie: start i migracja 2026-01-04 – 01-17 (18 z 25 commitów), 4 drobne poprawki w lutym 2026 (robots, licencja, banner), redesign „Siatka” i licencje 2026-10-24, poprawka miniatur 2026-12-16. Źródło: `git log --date=short`.
- Migracje dotykające wszystkiego (pomijane w analizie sprzężeń): `f162774` „nextjs project start” (74 pliki), `2b9718a` „react project migration” (port z wersji React), `007f519` „changed dir tree” (87 plików, przeniesienie z `ksiegarnia-online/` do korzenia).
- Martwe/usunięte ścieżki: `src/modules/product/hooks/` i `application/context/ProductContext.tsx` (usunięte w `a6457b1`), `src/app/providers.tsx` z TanStack Query (usunięte w `8f783b0`). `README.md` nadal wymienia TanStack Query, a `src/modules/README.md` opisuje nieistniejące liby `product-card`/`product-listing`, pliki `index.js` i `./product/README.md` – dokumentacja nieaktualna.
- Build output nie jest śledzony (`.next/`, `node_modules/` w `.gitignore`; `git ls-files` ich nie zawiera).

## 3. Realne powiązania

Sprzężenia z historii gita (commity po migracji, `git show --name-only`):

- `product/infrastructure` ↔ `product/domain`: razem w `206999a` (licencja), `1396c89` (filtry), `25ae8d6`. Zmiana kształtu danych z API przechodzi przez adapter i `Product.ts`.
- `product/infrastructure` → `product/presentation` (+ `pl.json`): `206999a`, `c37b917`. Nowe pole z API zwykle kończy się zmianą komponentu i tłumaczenia.
- `product/presentation` ↔ `src/app/*` ↔ `shared/ui`: `1d8ee32` (server components), `8cca3ca` (skeletony – każdy `loading.tsx` ma bliźniaczy `*Skeleton.tsx`), `c7f6710`, `968c199`.
- `src/styles/*` ↔ prawie wszystkie `*.scss`: `968c199` (30 plików). `_tokens.scss` jest celowo kopiowany między wszystkie 6 repo (w angular różni się tylko nagłówkiem) – sprzężenie przez ręczną synchronizację, nie przez import.

Graf importów (ręczny grep `^import` w `src/**/*.ts(x)`, przybliżony, bez dependency-cruiser; SCSS pominięty):

- Kierunek obserwowany: `app → presentation → application → infrastructure → domain`; `presentation → domain` bezpośrednio (interfejsy `IProduct` itd.). Cykli nie znaleziono.
- Naruszenia / odstępstwa:
  - `application/ProductFacade.ts` importuje konkretną klasę `infrastructure/api-services/ProductApiService` – brak portu w domenie, wbrew `src/modules/README.md` („Infrastructure implements domain interfaces”).
  - `shared/ui` (`Header`, `Navigation`, `Breadcrumbs`), `banner/MainBanner`, `ProductBox`, `ProductCardError` importują `@/app/routes` – moduły zależą od warstwy tras.
  - `product/presentation/pages/HomePage/HomePage.tsx` importuje `banner/presentation` względną ścieżką `../../../../banner/...` (zależność między modułami).
  - `ProductCardSkeleton.tsx:4` importuje nieużywany `router` z `next/dist/client/router` (wewnętrzny moduł Pages Routera).
  - Style importów mieszane: `@/…` i głębokie `../../../../`.
- Granica Server/Client (grep `"use client"`): klienckie są tylko `ProductListingPage`, `ProductCardPage`, `DownloadModal`, `FilterSelect`, `Navigation`, `Breadcrumbs`, `global-error`. `ProductBox` nie ma dyrektywy: na `/` renderuje się jako Server Component (`HomePage` → `PopularProducts`), na `/products` jako kliencki (import z `ProductListingPage`). Obiekty `Product` są serializowane `JSON.parse(JSON.stringify())` w `src/app/products/page.tsx` i `src/app/products/[id]/page.tsx` przed przekazaniem do klienta.

## 4. Strefy ryzyka

| Strefa | Dlaczego |
|---|---|
| `ProductBox` i inne komponenty bez `"use client"` | handler typu `onError` przechodzi `lint` i `tsc`, ale wywala prerender w `next build` (zweryfikowane 2026-12-16). |
| `infrastructure/adapters/ProductListAdapter.ts` | `simple_thumb`/`cover_thumb` z listy zwracają 404; obraz to `https://wolnelektury.pl/media/` + `cover` (`c37b917`). Kontrakt API nie jest otypowany ze źródła, tylko ręcznie w `IProductListDto`. |
| `ProductApiService.getLicenseData` + `utils/productAdapterUtils.ts` | parsowanie XML regexami z pierwszych 16 KB pliku; zmiana nagłówka XML po stronie WL po cichu zwraca `undefined`. |
| Deploy | Vercel buduje każdy push do `main`; brak testów, brak `.github/workflows`, brak `vercel.json`. Jedyna brama to lokalne `lint` / `tsc --noEmit` / `build`. |
| `src/styles/_tokens.scss` | edycja tylko tu rozjeżdża wygląd z pozostałymi 5 repo. |
| Błędy API | `getAll()` łapie wyjątek i zwraca `[]`, `getById()` zwraca `null` → pusta lista / 404 zamiast błędu; awaria API jest niewidoczna. |

## 5. Kogo zapytać (źródła prawdy)

Jeden autor całej historii: Adam Beksa (`git log --format=%an`, commit `a24a524` jako „Adam”).

- Zachowanie API, pola, okładki, licencje: dokumentacja i odpowiedzi API Wolnych Lektur (`https://wolnelektury.pl/api/`) – sprawdź `curl`em, zanim zaufasz DTO.
- Wygląd i tokeny: `_tokens.scss` oraz pozostałe 5 repo `katalog-ksiazek-*` jako implementacje referencyjne wyglądu, logiki filtrów i adapterów.
- Decyzje produktowe (noindex, zakres, produkcja `katalog-ksiazek-next-js.vercel.app` i `biblioteka-next.adambeksa.pl` (zweryfikowane 2026-12-16: pole homepage repo na GitHubie i linki na adambeksa.pl)): autor. W repo nie ma PRD – `unknown`.

## 6. Pierwszy dzień

1. `package.json`, `next.config.ts` – stos i automatyczne wstrzykiwanie `_variables`/`_mixins` do SCSS.
2. `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/products/page.tsx` – jak trasy pobierają dane i co trafia do klienta.
3. `src/modules/product/application/ProductFacade.ts` → `infrastructure/api-services/ProductApiService.ts` – cała komunikacja z API.
4. `infrastructure/adapters/ProductListAdapter.ts` i `ProductDetailAdapter.ts` – mapowanie DTO → `Product`, pułapka miniatur.
5. `src/modules/product/domain/Product.ts` i `domain/services/ProductFilterService.ts` – model i filtry.
6. `presentation/pages/ProductListingPage/ProductListingPage.tsx` + `components/ProductBox/ProductBox.tsx` – granica Server/Client.
7. `src/styles/_tokens.scss` i `src/translations/pl.json` – wspólny wygląd i teksty.

## 7. Ograniczenia

- Okno: cała historia (25 commitów, ~11 miesięcy), jeden autor – liczby dotknięć mówią o kolejności prac, nie o „gorących punktach” zespołu.
- Sprzężenia z gita policzone ręcznie na poziomie katalogów; 3 commity migracyjne wyłączone, bo dotykają wszystkiego.
- Graf importów z grepa, nie z narzędzia: nie widzi importów dynamicznych (`src/i18n.ts` ładuje `pl.json` dynamicznie) ani importów SCSS (`@use`/prepend z `next.config.ts`).
- Mapa nie mówi nic o wydajności, zachowaniu w produkcji ani konfiguracji Vercela (projekt Vercela poza repo – `unknown`).
- Gałąź `origin/redesign/siatka` nie była analizowana osobno (jej HEAD `206999a` jest już w `main`).
