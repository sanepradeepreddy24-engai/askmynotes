# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.

## Backend connection

By default the app calls the backend through the Vite dev proxy at `/api`, which forwards requests to `http://localhost:8000` during local development.

If you deploy the backend separately, set `VITE_API_BASE_URL` to the backend origin, for example `http://localhost:8000` in local manual testing or your production API host in deployment. Example:

```bash
VITE_API_BASE_URL=http://localhost:8000
```

When you use a separate backend origin, make sure FastAPI allows your frontend origin in CORS.
