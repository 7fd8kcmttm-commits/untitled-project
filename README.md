# untitled-project

A Next.js starter template (package name `ideavo-nextjs`) with TypeScript, Tailwind CSS v4 and a set of shadcn/ui components, set up to run in the Ideavo sandbox. The home page is still the default `create-next-app` screen.

## Tech stack

- Next.js 16.3.3 (App Router, React Compiler enabled)
- React 19.2.8 and TypeScript 5
- Tailwind CSS 4 with `tw-animate-css`
- shadcn/ui (New York style) on Radix UI, with Lucide icons
- React Hook Form and Zod for forms, Recharts for charts, Framer Motion for animation
- Bun for package management

## Getting started

You need [Bun](https://bun.sh) and a Node.js version supported by Next.js 16.

```bash
git clone https://github.com/7fd8kcmttm-commits/untitled-project.git
cd untitled-project
bun install
bun run dev
```

Then open http://localhost:3000. The Ideavo sandbox uses port 4000 instead:

```bash
bun run dev --port 4000
```

## Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Start the development server |
| `bun run build` | Build for production |
| `bun run start` | Serve the production build |
| `bun run typecheck` | Check types without emitting files |

## Project structure

```
src/
  app/              Layout, home page, global styles, favicon
  components/ui/    UI components (shadcn/ui)
  hooks/            use-mobile
  lib/              Shared utilities
public/             Static SVG assets
next.config.ts      Next.js configuration
proxy.ts            Pass-through request proxy
components.json     shadcn/ui configuration
AGENTS.md           Instructions for AI coding agents
```

Start editing at `src/app/page.tsx`. Import paths use `@/*` for `src/*`.

## Things to know before deploying

- **Type errors don't fail the build** (`ignoreBuildErrors: true`). Run `bun run typecheck` first.
- **Remote images are allowed from any host**, over HTTP and HTTPS. Restrict `images.remotePatterns` for production.
- **`layout.tsx` loads an external Ideavo script** from jsDelivr at `@latest`. Pin or remove it if you deploy outside Ideavo.
- **Page metadata is still the default** ("Create Next App").
