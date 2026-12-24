# LUXE

A demo fashion storefront. Browse a product catalogue, view product details, and manage a shopping bag.

Live: https://luxe-nu-mocha.vercel.app

## Features

- Shop page with category filter and title search
- Product page with image gallery, colour and size selection
- Bag with quantities, shipping method and a running total
- Demo checkout: no payment is taken and no order is sent

Products come from the public [DummyJSON](https://dummyjson.com) API. The bag is kept in memory, so it empties on a page reload.

## Stack

React 19, React Router 7, TypeScript, Tailwind CSS 4, Vite 8. Hosted on Vercel; `vercel.json` rewrites client routes to `index.html` so they can be opened directly.

## Run locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and build to dist/
npm run lint
npm run preview  # serve the build
```
