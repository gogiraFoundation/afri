# Afri Cleans frontend

React 19 and TypeScript marketing site for Afri Cleans, built with Vite. The Django API lives in `../backend`.

## Routes

Path selection is in `src/main.tsx` (`RootApp`). There is no React Router tree.

| Path | Page |
|------|------|
| `/` | Home: hero, about, services, process, testimonials, quote form, FAQ |
| `/pricing` | Pricing |
| `/services` | Services |
| `/cleaning-services-near-me` | Local SEO page |
| `/google-maps-seo` | Maps SEO page |
| `/brochure` | Brochure |
| `/one-pager` | One-pager |
| `/book` | Redirects to the home contact section (QR short link) |

Home sections live in `src/sections/`. Shared chrome is in `src/components/` (`MarketingLayout`, navbar, footer). API calls are in `src/api/`.

## Directory

| Path | Role |
|------|------|
| `src/` | Application source |
| `public/` | Static files copied by Vite |
| `index.html` | Vite entry |
| `vite.config.ts` | Vite config |
| `Dockerfile`, `nginx.conf` | Container image and nginx config |
| `deploy_frontend_cloudflare.sh` | Cloudflare deploy script |
| `deploy_frontend_cloudflare.md` | Deploy notes for that script |
| `.env.example` | Frontend environment template |

Logos and flyer art used as source files sit in `../assests/image/` (the folder name is spelt `assests`).

## Scripts

From this directory:

```bash
npm install
npm run dev
npm run build
npm run lint
npm run preview
```

`npm run dev` prints the local URL. Full-stack setup, including the API, is in `../README.md`.
