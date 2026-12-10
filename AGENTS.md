# PortfolioV2

Single-page portfolio for Seth Tafika: React 19 + TypeScript + Vite, one route (`/`) with every section stacked on a scrolling page (hero, stats, projects, stack, services, contact). French is the default locale, English the fallback. Project content is hardcoded data in `src/constants/index.ts`; UI strings live in `src/locales/{fr,en}/translation.json`.

## Dev environment

- Package manager: pnpm (`pnpm-lock.yaml`). Node 20 (v20.20.0 installed; no `.nvmrc` committed).
- `pnpm install`
- `pnpm dev` — Vite dev server, default port 5173.
- `pnpm build` — runs `tsc -b && vite build`; the project references make this the typecheck too. Verified working.
- `pnpm preview` — serve `dist/`.
- `pnpm lint` — `eslint .`; exits 1 on pre-existing issues (22 errors / 6 warnings across `App.tsx`, `logo-loop.tsx`, `prism.tsx`, `theme-provider.tsx`, `ui/badge.tsx`, `ui/button.tsx`, `pages/Projects.tsx`, `ui/cursor.tsx`). Don't assume it was green and don't reformat unrelated files to fix it.
- No test runner and no test script — there is no test command. Verify changes with `pnpm build` and manual/browser checks.

## Layout

- `src/pages` — sections, not routes. `Home.tsx` lazily renders Projects/Stack/Services/Contact and composes the hero, stats and 3D background. `App.tsx` declares only `/`; navigation scrolls to element ids (`projects`, `stack`, `service`, `contact`), the `home` nav entry is commented out.
- `src/components` — feature components, kebab-case filenames. `components/ui` holds shadcn-style primitives (new-york style, see `components.json`).
- `src/constants/index.ts` — `PROJECTS` (web), `MOBILES` (mobile/desktop), `SERVICES_CONFIG`, and the stack icon lists. Pure data, no fetching.
- `src/lib/cloudinary.ts` — Cloudinary client (cloud name `dlurulc0f`); `getImage(publicId, width)` builds resized/auto-formatted URLs.
- `src/lib/utils.ts` — `cn()` (clsx + tailwind-merge) and `animatePageIn()` (gsap).
- `src/services` — `emailJs.ts` (contact form) and `chat.ts` (POSTs the question to `VITE_API_URL`).
- i18n: root `i18n.ts` initializes i18next (fr default, en fallback); `src/main.tsx` imports it as `../i18n.ts`. Keep keys in sync in both JSON files; components use `t("key")` or `t("nav.projects")`.

## Conventions (observed)

- Path alias `@` → `src/`, configured in both `vite.config.ts` and `tsconfig.app.json`. Use it for internal imports.
- Tailwind v4 via `@tailwindcss/vite` — there is no `tailwind.config.js`. Theme tokens live in `src/index.css` (`@theme inline`); fonts are loaded with `@font-face` and exposed as utility classes such as `sansation-bold` and `eagle-lake-regular`.
- Project entry fields: `image` is the Cloudinary public id, `content` is hardcoded French prose, `stack` is `string[]`, `year` is a number, `client` is optional, `type` is `frontend | mobile`, `category` is `client | perso`. Missing/`""`/`"moi même"`/`"amis"` clients are treated as personal work by `getCategory` in `Projects.tsx`.
- Adding a project = add an entry to `PROJECTS` or `MOBILES` in `src/constants/index.ts`. Note project copy is not translated (services and nav are).
- Pages/features default-export components; `ui` primitives named-export (`Button`, `Badge`). Match the file you are editing.
- `ProjectCard` opens a dialog wrapping `ModalProject`; only `type === 'frontend'` renders a "visit" button.

## Pitfalls

- Env vars are read at runtime via `import.meta.env` and not committed (`.env` is gitignored, no `.env.example`): `VITE_API_URL` (chat backend), `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC` (contact form). Without them `pnpm build` still succeeds but the contact form and chat fail at runtime — create a local `.env` to test those flows.
- Several `MOBILES` entries have `url: ""`; the modal still renders an empty URL link, and only frontend projects get a visit button. Fill URLs when adding mobile projects.
- `App.tsx` creates a Lenis smooth-scroll instance in `useLayoutEffect` with no cleanup; a second mount/route effect will duplicate it.
- Home stats are hardcoded in `src/components/stats-card.tsx` (02 years / 24 completed / 09 delivered), not derived from `PROJECTS`/`MOBILES`.
- `src/components/layouts/MainLayout.tsx` contains a leftover `console.log(fullWidth)`; strip it when editing that file.
