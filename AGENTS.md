# AGENTS

## Principles
- Code: clarity and consistency over cleverness. Minimal changes. Match existing code patterns. These rules cover code structure, not visual design (see Visual design).
- Keep components/functions short; break down when it improves structure.
- TypeScript everywhere; no `any` unless isolated and necessary.
- No unnecessary `try/catch`. Avoid casting; use narrowing.
- Named exports only (no default exports, except Next.js pages).
- Absolute imports via `@/` unless same directory.
- Follow existing ESLint setup; don't reformat unrelated code.
- Zod type-only: `import type * as z from 'zod';`.
- Let compiler infer return types unless annotation adds clarity.
- Options object for 3+ params, optional flags, or ambiguous args.
- Hypothesis-driven debugging: 1-3 causes, validate most likely first.

## Layout
| Path | What goes there |
|---|---|
| `src/app/[locale]/(marketing)/` | Public pages. Layout in `layout.tsx`. |
| `src/app/[locale]/(auth)/` | Sign-in/up and the dashboard (behind Clerk). |
| `src/app/api/` | Route handlers. |
| `src/components/` | Shared React components. |
| `src/templates/` | Page shells (`BaseTemplate`). Placeholder look, see Visual design. |
| `src/libs/` | Configured third-party clients (`DB`, `Env`, `I18n`, `Logger`, `Arcjet`). |
| `src/models/Schema.ts` | Drizzle tables. A schema change needs a new file in `migrations/`. |
| `src/validations/` | Zod schemas shared by client and server. |
| `src/locales/` | next-intl messages. `en.json` is the source. |
| `src/styles/global.css` | Tailwind entry and `@theme` tokens. |

## Definition of done
`npm run lint`, `npm run check:types`, `npm run check:i18n` and `npm run test` pass. New logic has a test as described in Tests.
On a Windows checkout with `core.autocrlf=true`, `npm run lint` reports format issues in every file because of CRLF line endings. That is pre-existing: judge only the files you changed, and never run `lint:fix` on the whole repo to clear it.

## Token efficiency
- Skip recaps unless the result is ambiguous or you need more input.

## Commands
Use npm (`package-lock.json`). Only these scripts: `npm run build-local`, `npm run lint`, `npm run check:types`, `npm run check:deps`, `npm run check:i18n`, `npm run test`, `npm run test:e2e`.

## Git Commits
Conventional Commits: `type: summary` without scope. The summary should be a short, specific sentence that explains what changed and where or why, not a vague phrase. Types: `feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert`. `BREAKING CHANGE:` footer when needed.

## Env
All env vars validated in `Env.ts`; never read `process.env` directly.

## Styling
Tailwind v4 utility classes. Responsive. No unnecessary classes. Reuse shared components for behaviour (links, forms, auth, i18n); their look is free to change.

## Visual design
- The current look (`BaseTemplate`, gray text, `max-w-3xl` column, bordered header, demo pages) is an upstream placeholder, not a design system. Never copy it into new UI.
- `DESIGN.md` holds this product's visual direction. Read it before building or restyling UI.
- If `DESIGN.md` says `Status: not decided`: pick a direction that fits the product and its audience, write it into `DESIGN.md`, set `Status: decided`, then build. Restyle `BaseTemplate` to match.
- Once `DESIGN.md` is decided, every new screen follows it. Pick layout per page; there is no default container width.
- Colors, fonts, radii and spacing scales go in `@theme` in `src/styles/global.css`, not as one-off values.
- Demo code, to delete when a real feature replaces it: `src/components/{CounterForm,CurrentCount,DemoBadge,DemoBanner,Hello,Sponsors}.tsx`, `src/app/[locale]/(marketing)/{counter,portfolio}/`, `src/app/api/counter/`, `src/validations/CounterValidation.ts`, `tests/e2e/Counter.e2e.ts`, `tests/integration/Counter.integ.ts`, `counterSchema` in `src/models/Schema.ts` (drop the table with a new migration; never edit an applied one) and their `src/locales/*.json` keys. Importers to update: `src/app/[locale]/layout.tsx`, `src/app/[locale]/(marketing)/layout.tsx`, `src/app/[locale]/(marketing)/page.tsx`, `src/app/[locale]/(auth)/dashboard/page.tsx`, `src/app/sitemap.ts`, `tests/e2e/Visual.e2e.ts`, `tests/e2e/Sanity.check.e2e.ts`.

## React
- No `useMemo`/`useCallback` (React compiler handles it). Avoid `useEffect`.
- Single `props` param with inline type; access as `props.foo` (no destructuring).
- Use `React.ReactNode`, not `ReactNode`.
- Inline short event handlers; extract only when complex.

## Pages
- Default export name ends with `Page`. Props alias (if reused) ends with `PageProps`.
- Locale pages: `props: { params: Promise<{ locale: string }> }` → `await props.params` → `setRequestLocale(locale)`.
- Escape glob chars in shell commands for Next.js paths.
- Dashboard pages (sit behind auth); define meta once in layout, not in each page.

## i18n (next-intl)
- Never hard-code user-visible strings. Page namespaces end with `Page`.
- Server: `getTranslations`; Client: `useTranslations`.
- Context-specific keys (`card_title`, `meta_description`). Use `t.rich(...)` for markup.
- Use sentence case for translations.
- Error messages: short, no "try again" variants.

## JSDoc
- Start each block with `/**` directly above the symbol.
- Short, sentence-case, present-tense description of intent.
- Order: description → `@param` → `@returns` → `@throws` (only if it can throw).

## Tests
- `*.test.ts` for unit tests; `*.integ.ts` for integration tests; `*.e2e.ts` for Playwright tests.
- `*.test.ts` co-located with implementation; `*.integ.ts` and `*.e2e.ts` in `tests/` directory.
- Top `describe` = subject; nested `describe` to group scenarios or contexts.
- `it` titles: short, third-person present, `verb + object + context`. Sentence case, no period.
- Omit "should/works/handles/checks/validates". State what, not how.
- Avoid mocking unless necessary.
