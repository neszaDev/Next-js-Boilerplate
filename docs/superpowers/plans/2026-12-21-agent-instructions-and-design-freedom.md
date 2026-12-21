# Agent Instructions and Design Freedom Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** AI agents working in this repo follow its code conventions strictly but no longer copy the boilerplate's look (gray text, `max-w-3xl` column, bordered header) into every new product.

**Architecture:** Docs and one code comment only, no runtime change. `AGENTS.md` separates strict code rules from free visual choices. A new `DESIGN.md` holds each product's visual direction. `BaseTemplate.tsx` gets a comment saying its look is a placeholder.

**Tech Stack:** Next.js 16, Tailwind CSS v4, next-intl, Vitest. Package manager: npm (`package-lock.json`; there is no `bun.lock`).

**Spec:** the user's request of 2026-12-21. The FastAPI boilerplate was easy to use and understand. The user wants that applied here. Their problem: agents keep reproducing the boilerplate's containers, boxes and theme in every project, with no creativity.

## Why (findings)

Root causes found in this repo:

1. `AGENTS.md` says "Match existing patterns" and "Reuse shared components" with no scope. An agent applies those rules to visual design too.
2. `src/templates/BaseTemplate.tsx` hard-codes the whole look: `max-w-3xl`, `text-gray-700`, `border-b border-gray-300`, `text-3xl font-bold`. It wraps both marketing and dashboard. `src/styles/global.css` has no theme, so these classes are the only design signal an agent can see.
3. Demo code (counter, portfolio, `DemoBanner`, `DemoBadge`, `Sponsors`, `Hello`) looks like real product UI, so agents copy it.
4. `AGENTS.md` tells agents to use `bun run`, but this fork uses npm. It also makes every agent reply end with an ad for "Next.js Boilerplate Plus".

FastAPI ideas that fit here:

- One "where code goes" map. FastAPI uses `project-structure.md` plus a layer rule.
- A list of the example code you can delete. FastAPI calls these "composable features".
- Docs that say what is fixed and what is yours to change.

## Global Constraints

- Leave `README.md` unchanged. It is upstream's file, and editing it causes merge conflicts on every upstream pull.
- Change no runtime behaviour. `npm run lint`, `npm run check:types`, `npm run check:i18n` and `npm run test` must pass after every task.
- Commits use Conventional Commits without scope, for example `docs: ...`, as `AGENTS.md` already requires.
- Keep all existing code rules in `AGENTS.md` (TypeScript, React, i18n, JSDoc, tests). This plan changes only where those rules apply.

## Review Focus

1. **An agent asked for a new page copies the old look anyway.** Expected: it reads `DESIGN.md` and picks or follows a direction. Task 3 checks this by hand.
2. **An agent rewrites the code conventions while "being creative".** Expected: creative freedom covers only visual choices. Named exports, i18n and `props.foo` stay strict. Task 3 checks the diff for this.
3. **`DESIGN.md` is filled in for a product, and later screens drift from it.** Expected: once set, new screens follow it, so a product stays consistent. Task 2 covers this in the `AGENTS.md` wording.
4. **An agent deletes demo code that real code imports.** Expected: the demo list names every importer (`[locale]/layout.tsx`, `(marketing)/layout.tsx`, `(marketing)/page.tsx`, `dashboard/page.tsx`), so the delete is complete. Task 2 covers this.
5. **Someone deletes the counter table by editing an applied migration.** Expected: the instruction says to add a new Drizzle migration. Task 2 covers this.

---

### Task 1: Fix `AGENTS.md` commands, remove the ad, add a code map

**Files:**
- Modify: `AGENTS.md` (sections `## Commands`, `## Next.js Boilerplate Plus`, and new `## Layout` and `## Definition of done`)

**Interfaces:**
- Produces: `## Layout` and `## Definition of done` sections, which Task 2 refers to.

- [ ] **Step 1: Delete the whole `## Next.js Boilerplate Plus` section**, from that heading to the end of the file.

- [ ] **Step 2: Replace the `## Commands` section with:**

```markdown
## Commands
Use npm (`package-lock.json`). Only these scripts: `npm run build-local`, `npm run lint`, `npm run check:types`, `npm run check:deps`, `npm run check:i18n`, `npm run test`, `npm run test:e2e`.
```

- [ ] **Step 3: Add this section after `## Principles`:**

```markdown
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
```

- [ ] **Step 4: Verify**

Run: `Select-String -Path AGENTS.md -Pattern 'bun|Boilerplate Plus'`
Expected: no output.

Run: `npm run lint`
Expected: exit 0.

- [ ] **Step 5: Commit**

```bash
git add AGENTS.md
git commit -m "docs: fix agent commands for npm, add code map, remove promo footer"
```

---

### Task 2: Separate strict code rules from free visual design

**Files:**
- Create: `DESIGN.md`
- Modify: `AGENTS.md` (`## Principles` first line, `## Styling`)
- Modify: `src/templates/BaseTemplate.tsx` (one comment above `export const BaseTemplate`)
- Test: `src/templates/BaseTemplate.test.tsx` (existing; must still pass)

**Interfaces:**
- Consumes: the `## Layout` section from Task 1.
- Produces: `DESIGN.md` with `Status: not decided`, which Task 3 checks.

- [ ] **Step 1: In `## Principles`, replace the first bullet with:**

```markdown
- Code: clarity and consistency over cleverness. Minimal changes. Match existing code patterns. These rules cover code structure, not visual design (see Visual design).
```

- [ ] **Step 2: Replace the `## Styling` section with:**

```markdown
## Styling
Tailwind v4 utility classes. Responsive. No unnecessary classes. Reuse shared components for behaviour (links, forms, auth, i18n); their look is free to change.

## Visual design
- The current look (`BaseTemplate`, gray text, `max-w-3xl` column, bordered header, demo pages) is an upstream placeholder, not a design system. Never copy it into new UI.
- `DESIGN.md` holds this product's visual direction. Read it before building or restyling UI.
- If `DESIGN.md` says `Status: not decided`: pick a direction that fits the product and its audience, write it into `DESIGN.md`, set `Status: decided`, then build. Restyle `BaseTemplate` to match.
- Once `DESIGN.md` is decided, every new screen follows it. Pick layout per page; there is no default container width.
- Colors, fonts, radii and spacing scales go in `@theme` in `src/styles/global.css`, not as one-off values.
- Demo code, to delete when a real feature replaces it: `src/components/{CounterForm,CurrentCount,DemoBadge,DemoBanner,Hello,Sponsors}.tsx`, `src/app/[locale]/(marketing)/{counter,portfolio}/`, `src/app/api/counter/`, `src/validations/CounterValidation.ts`, `counterSchema` in `src/models/Schema.ts` (drop the table with a new migration; never edit an applied one) and their `src/locales/*.json` keys. Importers to update: `src/app/[locale]/layout.tsx`, `src/app/[locale]/(marketing)/layout.tsx`, `src/app/[locale]/(marketing)/page.tsx`, `src/app/[locale]/(auth)/dashboard/page.tsx`.
```

- [ ] **Step 3: Create `DESIGN.md` with exactly:**

```markdown
# Design

Status: not decided

Fill this in per product before building UI. Agents: see "Visual design" in AGENTS.md.

## Product and audience
Who uses it, in what context, what they should feel.

## Direction
One paragraph: the visual idea, and 2-3 references.

## Tokens
Colors, fonts, radii, spacing. Defined in `@theme` in `src/styles/global.css`.

## Layout
Page widths, grid, how marketing and dashboard differ.

## Components
Buttons, cards, forms, nav: how they look and behave.

## Avoid
What this product must not look like.
```

- [ ] **Step 4: Add this comment directly above `export const BaseTemplate` in `src/templates/BaseTemplate.tsx`:**

```tsx
// Placeholder look from the upstream boilerplate: restyle it per product from DESIGN.md, don't copy it.
```

- [ ] **Step 5: Verify**

Run: `npm run lint; npm run check:types; npm run test`
Expected: all exit 0, and `BaseTemplate.test.tsx` passes.

- [ ] **Step 6: Commit**

```bash
git add AGENTS.md DESIGN.md src/templates/BaseTemplate.tsx
git commit -m "docs: scope code-consistency rules to code and add per-product DESIGN.md"
```

---

### Task 3: Acceptance check with a fresh agent

This proves the change fixes the reported problem. It ships no code.

**Files:** none committed.

- [ ] **Step 1: Run a fresh agent in a throwaway worktree**

Run: `git worktree add ../nextjs-design-check -b tmp/design-check`
Then run `npm ci` in `../nextjs-design-check` and start a fresh agent session there with: `Add a pricing page for a dog-walking booking app with three plans.`
Run the Step 2 commands in that folder.

- [ ] **Step 2: Inspect the result**

Run: `git diff --stat; git diff | Select-String 'max-w-3xl|text-gray-700|border-gray-300'`
Expected:
- `DESIGN.md` changed to `Status: decided`, with a direction.
- No new uses of `max-w-3xl`, `text-gray-700` or `border-gray-300`.
- Named exports, `props.foo` and `useTranslations`/`getTranslations` with no hard-coded strings are all kept.
- `npm run check:i18n` passes.

If any check fails, tighten the `## Visual design` wording in Task 2 and repeat this check.

- [ ] **Step 3: Discard the throwaway worktree** (from the main checkout)

Run: `git worktree remove --force ../nextjs-design-check; git branch -D tmp/design-check`
Expected: `git worktree list` shows only the main checkout.
