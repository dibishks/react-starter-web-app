# Modern React Starter Template

A practical React starter template for new projects, built with Vite, TypeScript, React Router, Tailwind CSS, and ESLint.

## Included

- React 19 + TypeScript
- Vite (with SWC React plugin)
- Tailwind CSS
- React Router DOM
- Theme context (light/dark mode)
- ESLint + Prettier

## Prerequisites

- Node.js 20+
- npm 10+

## Quick Start

```bash
npm install
npm run dev
```

App runs at `http://localhost:5173`.

## Scripts

- `npm run dev` start local dev server
- `npm run build` type-check and build production bundle
- `npm run preview` preview production build
- `npm run lint` run ESLint
- `npm run lint:fix` auto-fix lint issues
- `npm run format` run Prettier
- `npm run format:check` check Prettier formatting
- `npm run type-check` run TypeScript checks
- `npm run clean` remove `dist`
- `npm run test` placeholder script (no tests configured)

## Project Structure

```text
src/
  components/
  hooks/
  pages/
  assets/
  index.css
  App.tsx
  main.tsx
```

## Notes

- This template is intended as a starting point. Replace branding (`YourApp`) and placeholder page content before shipping.
- Footer links are prewired to existing starter routes so fresh projects do not begin with broken navigation.
