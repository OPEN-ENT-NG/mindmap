# Mindmap Frontend

React + Vite application. The package manager is **pnpm**.

## Install

### With Docker

Install all dependencies.

```bash
./build.sh init
```

The `NPM_TOKEN` and `TIPTAP_PRO_TOKEN` environment variables are passed to the container: export them before running the command if your dependencies need them.

### Without Docker

Install all dependencies.

```bash
./build.sh --no-docker init

# or directly
pnpm install
```

`node scripts/package.cjs` updates the `@edifice.io/*` versions of `package.json` to the dist-tag matching the current git branch.

## Dev

### Start project

Open your project with Vite Server + HMR at <http://localhost:4200>. API calls are proxied to the local platform (`http://localhost:8090`).

```bash
pnpm dev
```

### [Server Options](https://vitejs.dev/config/server-options.html)

You can change Vite Server by editing `vite.config.ts`

```bash
server: {
  host: 'localhost',
  port: 4200,
}
```

### Lint

```bash
pnpm lint
```

### Prettier

```bash
pnpm format
```

### Tests

```bash
pnpm test            # vitest
pnpm test:coverage   # with coverage
pnpm test:ui         # vitest UI
```

### Pre-commit

When committing your work, the husky `pre-commit` hook runs `pnpm run pre-commit` (lint-staged: lint + prettier on staged files), then `pnpm run build`.

## Build

TypeScript check + Vite Build

```bash
pnpm build

# with docker
./build.sh build
```

## Preview

Serves the build at <http://localhost:4300>.

```bash
pnpm preview
```

## License

This project is licensed under the AGPL-3.0 license.
