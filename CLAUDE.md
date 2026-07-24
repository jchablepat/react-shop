# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start Vite dev server
- `npm run build` — production build
- `npm run preview` — preview production build
- `npm run lint` — lint via oxlint (no test runner configured in this repo)

## Architecture

React 19 + Vite + Tailwind v4 (via `@tailwindcss/vite` plugin) e-commerce app, routed with `react-router-dom`.

- Entry: [src/main.jsx](src/main.jsx) wraps `<App>` in `CartProvider` ([src/context/CartContext.jsx](src/context/CartContext.jsx)).
- Routing lives in [src/App.jsx](src/App.jsx): `/`, `/product/:id`, `/cart`, `/checkout` map to pages in `src/pages/`. `Navbar` and `Footer` render outside `<Routes>` so they persist across pages.
- `src/context/CartContext.jsx` currently only exposes `initialProducts` (from [src/data/products.js](src/data/products.js)) through context — no add/remove/quantity logic implemented yet. Treat this as scaffold, not a finished cart.
- `src/data/products.js` is an **empty stub** (`initialProducts = [{}]`) — product data needs to be populated before product listing/detail/cart features can work end-to-end.
- Reusable UI pieces live in `src/components/` (ProductCard, CartItem, CategoryFilter, SearchFilter, Navbar, Footer, Loading); page-level containers live in `src/pages/`.
- No test framework is set up in this repo.
