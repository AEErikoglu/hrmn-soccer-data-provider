# HRMN Soccer Data Provider

Angular application for working with soccer data. The project provides a modern frontend foundation with Angular Material, Tailwind CSS and configurable API/environment values.

## Technology

- Angular 22
- Angular Material
- Tailwind CSS 4
- TypeScript
- RxJS
- Vitest
- Vite-style environment files generated from `.env`

## Features

- Angular application structure with routed frontend support
- API configuration through `NG_APP_*` environment variables
- Angular Material and Tailwind-based UI foundation
- Unit-test setup through the Angular test builder and Vitest

## Requirements

- Node.js version supported by Angular 22
- npm

Angular 22 expects an even-numbered supported Node release. Use a current supported even-numbered Node version rather than an experimental release.

## Setup

```bash
git clone https://github.com/AEErikoglu/hrmn-soccer-data-provider.git
cd hrmn-soccer-data-provider
npm install
```

Create a local `.env` file when API configuration is required:

```dotenv
NG_APP_NAME=HRMN Soccer Data Provider
NG_APP_API_URL=http://localhost:3000
NG_APP_API_VERSION=v1
```

Only variables prefixed with `NG_APP_` are exposed to the Angular application. Keep credentials out of `.env` files committed to Git.

## Commands

```bash
npm start       # development server
npm run build   # production build
npm test        # tests
```

## Status

The repository is a frontend/data-provider foundation and is still evolving.

## License

No license has been specified yet.
