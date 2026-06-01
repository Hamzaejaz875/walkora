# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start development server (Turbopack enabled)
npm run build     # Production build
npm run start     # Start production server
npm run lint      # Run ESLint
npm run seed      # Seed the MongoDB database (drops and re-creates users + products)
```

There is no test suite configured in this project.

## Environment Variables

Required in `.env.local`:
- `MONGODB_URI` — MongoDB Atlas connection string
- `NEXTAUTH_SECRET` — Secret for NextAuth.js JWT signing
- `NEXTAUTH_URL` — Full URL of the deployment (e.g. `http://localhost:3000`)

Cloudinary (needed for admin image uploads):
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`

## Architecture Overview

This is a **full-stack Next.js 16 App Router** e-commerce shoe store ("Walkora"). The stack is: Next.js + Mongoose (MongoDB) + NextAuth.js (credentials) + Tailwind CSS v4.

### Route Group Layout

All routes live under `src/app/` and are organized by route groups:

| Group | Path | Purpose |
|---|---|---|
| `(shop)` | `/`, `/products/*`, `/collections/*`, `/cart`, `/checkout`, etc. | Customer-facing storefront |
| `(accounts)` | `/account`, `/orders`, `/account-*` | Logged-in user pages |
| `(auth)` | `/login`, `/signup`, `/forgot-password` | Auth pages |
| `(admin)` | `/admin/*` | Admin dashboard |

The `(shop)` group uses `application-layout.tsx` as a shared wrapper, which renders `Header`, `Footer`, and three global aside drawers (cart, navigation, product quick-view).

### Global Providers (src/app/layout.tsx)

The root layout wraps everything in:
1. `AuthProvider` (NextAuth session)
2. `CartProvider` (client-side cart, persisted to `localStorage` under `ciseco_cart`)
3. `Aside.Provider` (controls which slide-in drawer is open)

### Aside / Drawer System

`src/components/aside/aside.tsx` exports a single `AsideContext` that tracks one active drawer at a time. The drawer types are: `search`, `cart`, `sidebar-navigation`, `category-filters`, `product-quick-view`. Components call `useAside()` to open/close drawers. The product quick-view also stores a `productQuickViewHandle` in the context.

### Data Layer

**MongoDB connection**: `src/lib/mongoose.ts` — singleton connection cached on the Node.js global object (standard Next.js pattern).

**Mongoose models** (`src/models/`):
- `Product` — core model. Products must have at least one **variant** (color + images array + sizes with per-size stock). The storefront automatically hides products where all variant sizes have `stock === 0`.
- `Order` — has `status` enum: `pending | processing | shipped | delivered | cancelled`. Can be guest (email only) or linked to a `User`.
- `User` — `role: 'admin' | 'user'`, password hashed with bcrypt.
- `Review` — linked to a Product.
- `SiteSettings` — singleton document; read via `src/lib/site-settings.ts`. Controls store name, logo, shipping/tax estimates, legal copy, social links, and WhatsApp custom-order number.

**Product flags** controlling homepage display: `isHeroFeatured`, `isNewArrival`, `isOnSale` / `salePercent`.

**Product listing** (`src/lib/products-query.ts`): `listProducts()` is the single source of truth for all storefront filtering (gender, category/collection handle, price range, colors, sizes, full-text search, sort). `getProductFacets()` (`src/lib/product-facets.ts`) returns available colors/sizes for the filter sidebar.

### API Routes (src/app/api/)

| Route | Notes |
|---|---|
| `auth/[...nextauth]` | NextAuth handler; credentials-only, JWT session, role forwarded in token |
| `products/` | GET supports `?admin=1` flag (bypasses stock filter, requires admin session) |
| `products/[id]/reviews/` | Product reviews |
| `orders/` | Create order (POST) and list (GET, admin only) |
| `users/` | Admin-only user management |
| `settings/` | Read/write SiteSettings singleton |
| `upload/` | Cloudinary image upload for admin product forms |

Admin API routes call `requireAdminResponse()` from `src/lib/require-admin.ts` which reads the NextAuth session and returns a 401 if the user is not an admin.

### Authentication & Authorization

- **NextAuth v4**, credentials provider, JWT strategy.
- Middleware (`src/middleware.ts`) protects `/admin/*` — redirects non-admins to `/`.
- The `role` field on the JWT/session is the source of truth (`admin` vs `user`).
- Seed credentials: `admin@example.com` / `123456` (run `npm run seed` to create).

### Styling

- **Tailwind CSS v4** via PostCSS (`postcss.config.mjs`). Entry point: `src/styles/tailwind.css`.
- Dark mode is supported throughout (`dark:` classes). The `SwitchDarkMode` component in `src/shared/SwitchDarkMode/` handles toggling.
- Font: Poppins (Google Fonts, loaded in root layout).
- UI primitives in `src/shared/` (Button, Input, Avatar, Nav, NcImage, etc.).
- Feature components in `src/components/`; admin-specific ones in `src/components/admin/`.

### Component Conventions

- **`*Client.tsx`** suffix — client components that wrap a server page to handle interactivity (e.g. `ProductDetailClient.tsx`, `CartClient.tsx`).
- **`*Server.tsx`** suffix — server components for the same UI area (e.g. `HeaderFilterSectionServer.tsx`).
- **`Section*.tsx`** — reusable homepage/marketing section components.
- **`Aside*`** files at the root of `src/components/` are the three global slide-in drawers registered in `application-layout.tsx`.

### Navigation

Navigation items are defined in `src/data/navigation.ts` (`getNavigation()`). Update this file to change the top nav links and mega-menu structure.

### Database Seeding

`scripts/seed.ts` drops all Users and Products, creates an admin user, and inserts a small set of mock products. Run with `npm run seed`. Products seeded by the script use old flat-image fields (not variants) — they are for quick bootstrapping only and the admin UI should be used to create real products with variants.
