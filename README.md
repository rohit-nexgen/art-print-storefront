# Art Print Storefront

A responsive storefront front page for "Artistry", a shop for photographic art prints. It includes a header with navigation, a hero section, a featured prints gallery with four sample prints and prices, a section of feature highlights (quality guarantee, free shipping, craftsmanship, and returns), and a footer with about text and quick links.

## Tech stack

- React 18 and TypeScript
- Vite for development and builds
- Tailwind CSS and PostCSS for styling
- Lucide React for icons
- ESLint for linting

## Setup

Prerequisites: Node.js 18 or later and npm.

```bash
git clone https://github.com/rohit-nexgen/art-print-storefront.git
cd art-print-storefront
npm install
npm run dev
```

Open the local address printed by Vite, usually http://localhost:5173.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the production files into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```text
index.html                  Page entry point
src/main.tsx                React entry point
src/App.tsx                 Page layout
src/components/layout/      Header and link components
src/components/home/        Hero section
src/components/products/    Product grid and product card
src/components/features/    Feature highlights
vite.config.ts              Vite configuration
tailwind.config.js          Tailwind configuration
package.json                Dependencies and scripts
```





































