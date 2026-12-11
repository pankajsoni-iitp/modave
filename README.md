[README.md](https://github.com/user-attachments/files/36238882/README.md)
# MODAVÉ

> A modern fashion e-commerce storefront built with React, Vite, TypeScript, Tailwind CSS and Supabase.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase&logoColor=white)
![Node](https://img.shields.io/badge/node-%E2%89%A520.19%20%7C%20%E2%89%A522.12-339933?logo=node.js&logoColor=white)

<!-- Add a screenshot or GIF once the UI is running:
![MODAVÉ screenshot](docs/screenshot.png)
-->

---

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Supabase Setup](#supabase-setup)
- [Deployment](#deployment)
- [Code Quality](#code-quality)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## About

**MODAVÉ** is a fashion e-commerce web application. The frontend is a single-page app powered by [Vite](https://vite.dev), [React](https://react.dev) and TypeScript, styled with Tailwind CSS (via PostCSS), and backed by [Supabase](https://supabase.com) for the database, authentication and storage.

> **Project status:** the build tooling and configuration are in place, but the application source (`src/`) has not been committed yet. The repository will not build or run until `src/` is added. See [Project Structure](#project-structure).

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI framework | React |
| Build tool / dev server | Vite |
| Language | TypeScript |
| Styling | Tailwind CSS + PostCSS |
| Backend as a service | Supabase (Postgres, Auth, Storage) |
| Linting | ESLint (flat config) |

## Features

> Replace or trim this list to match what is actually implemented. The items below are typical of a fashion storefront and are listed as **planned** targets, not shipped functionality.

- [ ] Product catalogue with categories, sizes and colours
- [ ] Product detail pages with image galleries
- [ ] Search, filtering and sorting
- [ ] Shopping cart and wishlist
- [ ] User sign-up, login and profile (Supabase Auth)
- [ ] Checkout and order history
- [ ] Responsive, mobile-first layout
- [ ] Admin tooling for managing products and orders

## Prerequisites

- **Node.js** 20.19+ or 22.12+ (required by current Vite versions)
- **npm** (bundled with Node.js)
- A free **Supabase** project: <https://supabase.com/dashboard>

Check your versions:

```bash
node -v
npm -v
```

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/pankajsoni-iitp/modave.git
cd modave

# 2. Install dependencies
npm install

# 3. Create your local environment file
cp .env.example .env        # Windows (cmd): copy .env.example .env

# 4. Fill in your Supabase credentials in .env (see below)

# 5. Start the dev server
npm run dev
```

Vite will print a local URL (by default `http://localhost:5173`). Open it in your browser.

## Environment Variables

Copy `.env.example` to `.env` and set both values. Vite only exposes variables prefixed with `VITE_` to client code.

| Variable | Description | Where to find it |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Your Supabase project URL | Supabase Dashboard → Project Settings → API |
| `VITE_SUPABASE_ANON_KEY` | Public anonymous API key | Supabase Dashboard → Project Settings → API |

Example `.env`:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

**Security notes**

- `.env` is listed in `.gitignore`. Never commit it.
- Only use the **anon** key in the frontend. Never put the `service_role` key in any `VITE_` variable, because it would be bundled into public JavaScript.
- Protect your data with Supabase **Row Level Security (RLS)** policies, since the anon key is visible to every visitor.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with hot reload |
| `npm run build` | Create an optimised production build in `dist/` |
| `npm run preview` | Serve the production build locally for testing |
| `npm run lint` | Run ESLint across the project |
| `npm run typecheck` | Run the TypeScript check for the app |

## Project Structure

Current repository contents:

```text
modave/
├── .env.example          # Template for required environment variables
├── .gitignore
├── eslint.config.js      # ESLint flat config
├── index.html            # Vite HTML entry point
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json         # TypeScript project references
├── tsconfig.app.json     # TypeScript config for app code
├── tsconfig.node.json    # TypeScript config for Vite/Node tooling
└── vite.config.ts
```

Expected layout once the source is added (suggested):

```text
src/
├── main.tsx              # App entry
├── App.tsx               # Root component and routes
├── index.css             # Tailwind directives
├── components/           # Reusable UI components
├── pages/                # Route-level views (Home, Shop, Product, Cart, ...)
├── hooks/                # Custom React hooks
├── lib/
│   └── supabase.ts       # Supabase client
├── types/                # Shared TypeScript types
└── assets/               # Images, fonts
```

A minimal Supabase client (`src/lib/supabase.ts`) would look like:

```ts
import { createClient } from '@supabase/supabase-js';

const url = import.meta.env.VITE_SUPABASE_URL;
const anonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

if (!url || !anonKey) {
  throw new Error('Missing VITE_SUPABASE_URL or VITE_SUPABASE_ANON_KEY');
}

export const supabase = createClient(url, anonKey);
```

## Supabase Setup

1. Create a project in the [Supabase dashboard](https://supabase.com/dashboard).
2. Copy the project URL and anon key into `.env`.
3. Create your tables (for example `products`, `categories`, `orders`, `order_items`, `profiles`) and enable RLS on each.
4. Add policies, e.g. public read access to `products`, and per-user access to `orders` and `profiles`.
5. Optionally create a Storage bucket for product images.

> If you add SQL migrations, keep them in a `supabase/migrations/` folder and link them here.

## Deployment

The app builds to static files, so it can be hosted anywhere that serves static content (Vercel, Netlify, Cloudflare Pages, GitHub Pages, etc.).

```bash
npm run build      # outputs to dist/
npm run preview    # sanity-check locally
```

Typical host settings:

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Output directory | `dist` |
| Node version | 20.19+ or 22.12+ |
| Environment variables | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` |

For a single-page app with client-side routing, configure a fallback rewrite of all paths to `index.html`.

## Code Quality

Run these before opening a pull request:

```bash
npm run lint
npm run typecheck
npm run build
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `npm run dev` or `build` fails because `src/` is missing | Add the application source; it is not yet in the repository |
| Vite refuses to start or reports an unsupported Node version | Upgrade to Node 20.19+ or 22.12+ |
| Supabase requests fail or return `Invalid API key` | Check `.env` values, then restart the dev server (Vite reads env only at startup) |
| Queries return empty arrays | Check your RLS policies; with RLS on and no policy, reads return nothing |
| Changes to `.env` have no effect | Restart `npm run dev` |

## Roadmap

- [ ] Commit the application source (`src/`)
- [ ] Add database schema / migrations
- [ ] Add screenshots and a live demo link
- [ ] Add automated tests (e.g. Vitest + React Testing Library)
- [ ] Set up CI (lint, typecheck, build) with GitHub Actions
- [ ] Add a LICENSE file

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Make your changes and run the [code quality checks](#code-quality)
4. Commit: `git commit -m "feat: describe your change"`
5. Push and open a pull request

## License

No license file is currently included, which means all rights are reserved by default. Add a `LICENSE` file (for example MIT) to state how others may use this project.

## Author

**Pankaj Soni** · [@pankajsoni-iitp](https://github.com/pankajsoni-iitp)
