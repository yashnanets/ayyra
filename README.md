# AYYRA — Invisible Grills & Safety Nets

A standalone static website for AYYRA. The site is built with Vite and plain HTML, CSS, and JavaScript. It does not require a React framework, server runtime, database, API key, or platform-specific editor.

## Run locally

Requirements: Node.js 20.19 or newer.

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

Vite writes the production website to `dist/`.

## Deploy to Vercel

- Framework Preset: **Vite**
- Root Directory: `./`
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

Product images and the logo are served from `public/original-images/` at `/original-images/`.
