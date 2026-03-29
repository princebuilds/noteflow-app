# NoteFlow App

A productivity notebook app built with React and Vite.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy on Render

This repo includes a `render.yaml` file for a static site deploy.

If you create the service manually in Render, use:

- Build Command: `npm install && npm run build`
- Publish Directory: `dist`

For a React single-page app, make sure all routes rewrite to `index.html`.

