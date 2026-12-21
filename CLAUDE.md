# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is an online platform for playing games and competing for the highest score. It is at the initial scaffold stage (fresh `create-next-app`), so most of the product has yet to be built.

Development follows Spec Driven Design using the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (install with `npx skills@latest add Klerith/fernando-skills`). Write a spec before implementing a feature, then implement against it.

## Commands

- `npm run dev`: dev server at http://localhost:3000 (Turbopack)
- `npm run build`: production build (also runs type checking)
- `npm run start`: serve the production build
- `npm run lint`: ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)

No test framework is configured yet.

## Stack and architecture notes

- **Next.js 16.5 App Router** with React 19.3 and TypeScript (strict). As AGENTS.md says, APIs differ from older Next.js, so check `node_modules/next/dist/docs/` before writing Next-specific code.
- `next.config.ts` enables **`cacheComponents`** and **`partialPrefetching`**. Data fetching and caching follow the Cache Components model (`"use cache"`, `<Suspense>` boundaries for dynamic data) instead of the older `fetch` cache / route segment config options.
- **Tailwind CSS v4** is wired through Turbopack's `@tailwindcss/turbopack` loader in `next.config.ts`. There is no `postcss.config` and no `tailwind.config`. Theme tokens are defined in CSS with `@theme inline` in `app/globals.css`.
- Layouts and pages use the global typed-route helpers (for example `LayoutProps<"/">`) rather than hand-written prop types.
- The path alias `@/*` maps to the repo root.
