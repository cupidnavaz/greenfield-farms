# Greenfield Farms

Greenfield Farms is a React and Supabase application for operating a farm storefront and back-office administration system. The public site is intended to cover farm services, products, gallery content, contact information, checkout, payment, and delivery tracking. The protected admin area provides management tools for inventory, orders, payments, invoices, sales, staff, content, services, contests, social posts, and messages.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite 5 |
| Routing | React Router 7 |
| Styling | Tailwind CSS 3, PostCSS, custom CSS |
| Backend | Supabase Auth, Postgres, Row Level Security, Edge Functions |
| Icons | Lucide React |

## Product areas

### Public storefront

- Dynamic site branding, navigation, contact details, social links, colors, fonts, and hero content
- Services and product browsing
- Persistent shopping cart stored in `localStorage`
- Checkout and order creation
- Payment instructions for bank, PayPal, card, and cryptocurrency options
- Invoice and delivery tracking by invoice or tracking number
- Public gallery, about, and contact pages

### Admin console

- Email/password authentication with protected routes
- Dashboard and configurable site settings
- Payment settings
- Product and category management
- Inventory and stock management
- Order approval and payment review
- Invoice creation, editing, and invoice preparation
- Sales reporting
- Staff and task management
- Posts, announcements, gallery, services, pages, contests, and social content
- Contact message review

## Application routes

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | Public | Home page |
| `/services` | Public | Services |
| `/products` | Public | Product catalog |
| `/gallery` | Public | Gallery |
| `/about` | Public | About the farm |
| `/contact` | Public | Contact form |
| `/checkout` | Public | Checkout |
| `/payment/:orderId` | Public | Order payment |
| `/track` | Public | Delivery tracking lookup |
| `/track/:trackingNumber` | Public | Tracking detail |
| `/admin/login` | Public | Admin login |
| `/admin` | Authenticated | Admin dashboard |
| `/admin/settings` | Authenticated | General site settings |
| `/admin/payment-settings` | Authenticated | Payment configuration |
| `/admin/products` | Authenticated | Products |
| `/admin/categories` | Authenticated | Categories |
| `/admin/inventory` | Authenticated | Inventory |
| `/admin/orders` | Authenticated | Orders |
| `/admin/payments` | Authenticated | Payment review |
| `/admin/invoices` | Authenticated | Invoices |
| `/admin/sales` | Authenticated | Sales |
| `/admin/staff` | Authenticated | Staff |
| `/admin/tasks` | Authenticated | Staff tasks |
| `/admin/posts` | Authenticated | Blog posts |
| `/admin/announcements` | Authenticated | Announcements |
| `/admin/gallery` | Authenticated | Gallery |
| `/admin/services` | Authenticated | Services |
| `/admin/pages` | Authenticated | Dynamic pages |
| `/admin/contests` | Authenticated | Contests |
| `/admin/social` | Authenticated | Social posts |
| `/admin/messages` | Authenticated | Contact messages |

All unknown routes redirect to `/`.

## Prerequisites

- Node.js 18 or newer
- npm
- A Supabase project
- Optional: Supabase CLI for migrations and Edge Function deployment

## Local setup

1. Clone the repository and enter the project directory:

```bash
git clone https://github.com/cupidnavaz/greenfield-farms.git
cd greenfield-farms
```

2. Install dependencies:

```bash
npm install
```

3. Create `.env.local` in the project root:

```dotenv
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the Supabase project's public project URL and anon/publishable key. Do not place a service-role key in a Vite environment file or any browser-side code.

4. Start the development server:

```bash
npm run dev
```

Vite prints the local URL, usually `http://localhost:5173`.

## Supabase setup

The frontend creates a browser Supabase client in `src/lib/supabase.ts`. Authentication uses a persistent Supabase session under the `farm-admin-auth` storage key.

The repository contains additive SQL migrations in `supabase/migrations/`. These migrations extend tables and policies used by the application, but they assume the base Supabase schema already exists. Before applying migrations to a new project, ensure that the referenced base tables exist, including at least:

- `site_settings`
- `categories`
- `products`
- `inventory`
- `orders`
- `order_items`
- `invoices`
- `sales`
- `staff`
- `staff_tasks`
- `posts`
- `announcements`
- `gallery_images`
- `services`
- `pages`
- `contests`
- `social_posts`
- `contact_messages`
- `about_content`
- `payment_settings`

Apply migrations with the Supabase CLI:

```bash
supabase login
supabase link --project-ref <your-project-ref>
supabase db push
```

Review the SQL and existing Row Level Security policies before production use. The migrations include public read access and a number of anonymous insert/update policies for storefront and payment workflows.

## Edge Functions

`supabase/functions/send-invoice/index.ts` provides a `send-invoice` function that:

1. Loads an order and its items using the Supabase service role.
2. Reads site settings and the configured currency.
3. Generates an HTML invoice.
4. Marks the order as invoice-sent.
5. Returns the prepared invoice HTML to the caller.

It generates invoice markup but does not itself send email or integrate with an email provider.

Deploy it with:

```bash
supabase functions deploy send-invoice --project-ref <your-project-ref>
```

The function requires Supabase-provided `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` environment variables. JWT verification is disabled in `supabase/config.toml`; if this function is exposed publicly, add an authorization check or enable JWT verification before production use.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript checks |

Recommended pre-commit checks:

```bash
npm run typecheck
npm run lint
npm run build
```

## Project structure

```text
src/
  App.tsx                 Application routes and provider composition
  components/
    public/               Public layout, navigation, footer
    ui/                   Shared UI primitives
  context/
    AuthContext.tsx       Supabase authentication state
    CartContext.tsx       Cart state and localStorage persistence
    SettingsContext.tsx   Dynamic site settings and theme variables
  hooks/
    useCrud.ts            Generic Supabase CRUD hook
    useCurrency.ts        Currency formatting helper
  lib/
    supabase.ts           Supabase browser client
  types/
    index.ts              Shared domain types
supabase/
  functions/
    send-invoice/         Invoice preparation Edge Function
  migrations/             Additive database migrations
```

## Configuration

### Dynamic site settings

`SettingsContext` loads the first row from `site_settings`. It applies the stored primary, secondary, and accent colors as CSS variables and updates the browser title. If no settings row exists, the application falls back to built-in defaults.

Supported values include the site name, tagline, logo, colors, fonts, navigation links, contact details, social links, hero content, and currency.

### Shopping cart

Cart items are persisted under the `farm_cart` browser local-storage key. The cart stores product ID, name, unit price, unit, image, and quantity.

### Currency

The hook in `src/hooks/useCurrency.ts` supports dynamic formatting and `SiteSettings.currency` is stored and used when generating invoices. The send-invoice function explicitly handles USD, EUR, NGN, JPY, CNY, and BRL, with USD as the fallback.

## Deployment

Build the frontend:

```bash
npm run build
```

Deploy the generated `dist/` directory to any static host that supports a single-page application fallback. Configure the host to rewrite unknown paths to `index.html` so that browser navigation to `/products`, `/track/:trackingNumber`, and `/admin/*` works.

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the hosting provider's build environment. The Supabase project must allow the deployed hostname in its authentication redirect configuration.

## Current repository status

The repository currently defines a complete route map and shared infrastructure, but several imported page and cart modules are not present in the checked-in `src/` tree. At the time of this README update, `npm run build` fails because imports such as `src/components/public/CartDrawer` and modules under `src/pages/` cannot be resolved. Add those missing modules or remove stale imports before the application can be built successfully.
