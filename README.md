# Pangea Restaurant Group

The website for **Pangea Restaurant Group**, a family of restaurants in Evansville and Newburgh, Indiana. One site covers every restaurant: its story, menus, hours, online ordering and news.

**Live site: [tastepangea.com](https://tastepangea.com)**

![Home page with a world map of where each restaurant's flavors come from](docs/screenshots/home.jpg)

## Contents

- [Screenshots](#screenshots)
- [The restaurants](#the-restaurants)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Editing content](#editing-content)
- [Adding a restaurant](#adding-a-restaurant)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Deployment](#deployment)
- [Good to know](#good-to-know)

## Screenshots

| Pick a restaurant | Menus |
| --- | --- |
| ![Cards for each restaurant](docs/screenshots/itinerary.jpg) | ![Menu with dietary labels](docs/screenshots/menu.jpg) |

| Pangea Kitchen | Sazón y Fuego |
| --- | --- |
| ![Pangea Kitchen page](docs/screenshots/pangea-kitchen.jpg) | ![Sazón y Fuego page](docs/screenshots/sazon-y-fuego.jpg) |

| Blog | On a phone |
| --- | --- |
| ![Food for Thought blog](docs/screenshots/blog.jpg) | <img src="docs/screenshots/mobile.jpg" alt="Home page on a phone" width="260"> |

## The restaurants

| Restaurant | Page |
| --- | --- |
| Pangea Kitchen | [/pangea-kitchen](https://tastepangea.com/pangea-kitchen) |
| 2nd Language | [/2nd-language](https://tastepangea.com/2nd-language) |
| Global Exchange | [/global-exchange](https://tastepangea.com/global-exchange) |
| Sazón y Fuego | [/sazon-y-fuego](https://tastepangea.com/sazon-y-fuego) |

## Features

- **World map** on the home page that lights up the countries behind each restaurant's food as you point at its name.
- **A page for each restaurant** with its own color and logo, menus, photos, hours, ordering link and related posts.
- **Full menus on the page**, with prices, photos and labels for vegetarian, vegan and gluten-free dishes, including dishes that *can be made* that way. PDF menus can be downloaded.
- **Blog**, "Food for Thought", with page numbers and links to restaurants.
- **Reviews, photo grids and a gift card pop-up.**
- **Click-to-edit preview** in Sanity Studio.
- **Site map** for search engines.

## Tech stack

- [Next.js 16](https://nextjs.org/) (App Router, with Turbopack), [React 19](https://react.dev/) and [TypeScript](https://www.typescriptlang.org/)
- [Sanity 6](https://www.sanity.io/) for content, with visual editing
- [Tailwind CSS 4](https://tailwindcss.com/), plus styled-components
- react-icons and react-social-icons

## Getting started

You need Node.js 24.19.0 (the version in `.nvmrc`) and access to the Sanity project.

```bash
git clone https://github.com/scwambach/pangea.git
cd pangea
nvm use
npm install
```

Make a `.env.local` file:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_READ_TOKEN=your_read_token
SITE_URL=http://localhost:3000
```

Then run:

```bash
npm run dev
```

- Website: <http://localhost:3000>
- Sanity Studio: <http://localhost:3000/studio>

## Environment variables

| Name | Needed | Used for |
| --- | --- | --- |
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | Yes | Sanity project ID |
| `NEXT_PUBLIC_SANITY_DATASET` | Yes | Sanity dataset |
| `SANITY_API_READ_TOKEN` | Yes | Live content and draft preview |
| `SITE_URL` | Yes | The site's own address |
| `NEXT_PUBLIC_SANITY_API_VERSION` | No | Sanity API version |
| `PREVIEW_TOKEN` | No | Passed through in `next.config.ts`, but not used by the pages today |

Never commit real values.

## Editing content

Sign in at `/studio`:

| Section | What you can change |
| --- | --- |
| Home Page | Map heading, restaurant order, cards, photo grids, reviews |
| Global Info | Details shared by the whole site |
| Restaurants | Everything on a restaurant's page, including its menus |
| Posts | Blog posts |

Menus go **menu → section → item**. Each item has a name, description and price, plus an optional photo and dietary checkboxes.

Turn off **Is Active** to hide a restaurant. Its page then shows "not found", and you can give it an outside link instead.

## Adding a restaurant

1. Add it in the Studio with its address, hours, map image, banner, menus and exactly four gallery photos.
2. Add it to the restaurant list on the Home Page document.
3. Add its logo in `src/icons`, then its slug to the color and logo choices in `src/utils/themes.tsx`. Without this it uses the default "wheat" color.

## Project structure

```
src/
├── app/
│   ├── (site)/       # Home, restaurant pages and blog
│   ├── (sanity)/     # Sanity Studio
│   ├── api/          # Draft preview and email sign-up routes
│   └── sitemap.xml/  # Site map
├── components/       # Page sections, with smaller parts in modules/
├── icons/            # Restaurant logos
├── queries/          # Sanity queries
├── sanity/           # Studio setup and content types
└── utils/            # Themes, types and helpers
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Run the site while working |
| `npm run build` / `npm start` | Build for production / run that build |
| `npm run lint` | ESLint |

There are no automated tests, so run `npm run lint` and `npm run build` before you push.

## Deployment

The live site runs on Vercel at [tastepangea.com](https://tastepangea.com). Set the environment variables there too. The home and restaurant pages are set to refresh at least every 24 hours.

## Good to know

- The newsletter form is **not finished**. `/api/emailSubmission` only writes the address to the log, and the form is switched off on the restaurant pages. Connect an email service before turning it on.

## Credits

Built by [Scott Wambach](https://github.com/scwambach).
