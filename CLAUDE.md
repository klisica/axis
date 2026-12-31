# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Axis is a personal manager app: a central place for a user to check their finance goals and the progress they are making toward them.

## State of the project

The codebase is a Nuxt 4 app (Vue 3, TypeScript) that is still the unmodified minimal starter. `app/app.vue` renders the `<NuxtWelcome />` placeholder and there are no pages, components, or server routes yet. Update this file as real structure lands.

## Commands

Use pnpm; `pnpm-lock.yaml` is the only lockfile. The README's npm/yarn/bun variants are starter boilerplate.

```bash
pnpm install    # also runs `nuxt prepare`, which generates .nuxt/ types
pnpm dev        # http://localhost:3000
pnpm build      # production server build into .output/
pnpm preview    # serve the production build locally
pnpm generate   # static prerender
```

No test runner, linter, or type checker is set up. `nuxt typecheck` needs `vue-tsc` and `typescript`, which are not dependencies.

## Structure

- Nuxt 4 layout: client code goes in `app/`, while `server/`, `shared/`, and `public/` sit at the repo root. `~`/`@` resolve to `app/`, and `~~`/`@@` to the repo root.
- `app/app.vue` has no `<NuxtPage />`, so files added under `app/pages/` will not render until it replaces `<NuxtWelcome />`.
- The root `tsconfig.json` only references configs generated in `.nuxt/`. Change TypeScript options through `nuxt.config.ts`, and run `pnpm nuxt prepare` if types or auto-imports look stale.
