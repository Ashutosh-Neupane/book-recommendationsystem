# Cosmic Library

A space-themed book browsing demo in Next.js. It generates 2,000 sample books in the browser; there is no backend or real recommendation engine.

## Features

- Search, genre filter and pagination
- Book details, favourites and a demo login
- Virtualised grid for long lists

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 3, shadcn/ui

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/book-recommendationsystem.git
cd book-recommendationsystem
npm install
npm run dev
```

Open <http://localhost:3000>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
app/
├── page.tsx              The whole app
├── components/           Login form and book grid
└── utils/book-generator  Sample data
```
