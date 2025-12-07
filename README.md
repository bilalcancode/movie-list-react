# Movie List React

A small React + Vite demo app to explore movies, mark favorites, and learn basic state management using Context.

---

## Features

- Browse movies (sample data / API helper in `src/services/api.js`)
- Add / remove favorites using `MovieContext` (`src/contexts/MovieContext.jsx`)
- Client-side routing with React Router (`src/pages/Home.jsx`, `src/pages/Favorites.jsx`)
- Lightweight, Vite-powered developer experience

## Tech Stack

- React 19
- Vite
- React Router
- Plain CSS files (under `src/css/`)

## Quick Start

Prerequisites: Node.js (16+ recommended) and npm or yarn.

Install dependencies:

```bash
npm install
# or
# yarn
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Lint the code:

```bash
npm run lint
```

## Project Structure (important files)

- `index.html` — app entry
- `src/main.jsx` — React entry and router mounting
- `src/App.jsx` — top-level app component
- `src/components/` — reusable UI components (`MovieCard.jsx`, `NavBar.jsx`)
- `src/contexts/MovieContext.jsx` — favorites + movie state context
- `src/pages/` — `Home.jsx`, `Favorites.jsx`
- `src/services/api.js` — fetch/mock API helpers
- `src/css/` — app styles

## Screenshots

Below are sample screenshots from the running app. They are stored in the `screenshots/` folder.

![Home view](./screenshots/1.png)

![Movie details / Card grid](./screenshots/2.png)

![Favorites view](./screenshots/3.png)

## Notes & Next Steps

- If you plan to connect a real backend, update `src/services/api.js` with your API key for themoviedb and any required environment variables.
- Add unit tests (React Testing Library / Vitest) and CI (GitHub Actions) for PR checks.

## Contributing

Contributions are welcome. Open an issue or a pull request describing your change.

## License

This project is provided without a license. Add a `LICENSE` file if you want to set one.
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
