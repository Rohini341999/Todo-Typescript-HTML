# TypeScript To-Do App

![TypeScript](https://img.shields.io/badge/TypeScript-4-3178C6)
![Snowpack](https://img.shields.io/badge/build-Snowpack-2E5E82)
![No framework](https://img.shields.io/badge/framework-none-lightgrey)

A small, dependency-light to-do app written in **TypeScript** and bundled with
**Snowpack**. Tasks persist in `localStorage`, and completing a task triggers a confetti
animation.

---

## Features

- Add, complete, and delete tasks.
- Persist tasks in `localStorage`.
- Unique IDs with `uuid`.
- Confetti celebration with `canvas-confetti` when a task is completed.
- Typed DOM helpers and strict TypeScript config.
- Prettier formatting and lint scripts.

## Tech stack

- TypeScript 4
- Snowpack 3
- `uuid`, `canvas-confetti`
- Plain HTML/CSS

## Run it

```bash
npm install
npm start          # http://localhost:8080
npm run build      # static build in build/
```

Other scripts:

```bash
npm run lint       # prettier --check
npm run format     # prettier --write
```

## Project structure

```
.
├── public/index.html
├── src/index.ts          # app logic + rendering
├── snowpack.config.mjs
├── tsconfig.json
└── types/static.d.ts
```

## Notes

- Snowpack is no longer actively maintained; the app is intentionally framework-free
  and can be migrated to Vite with little effort.
- State is local to the browser; there is no backend.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
