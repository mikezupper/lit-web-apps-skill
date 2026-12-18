# Changelog

A record of every research audit of this skill: what moved in the ecosystem, what was edited in response, how it was verified, and what is still open. Newest first. The audit procedure is in the README under [Keeping the skill updated](README.md#keeping-the-skill-updated).

Every audit gets an entry, including one that finds nothing to change.

<!--
Entry template — copy to the top of the list:

## YYYY-MM-DD — <one-line headline>

**Highlights**
- The two to four changes a reader must know about.

### What changed upstream
| Area | Previous audit | Now | Effect on the skill |

### Edits to the skill
- `file` — what changed and why.

### Verified
- What was actually run or read, and what was not.

### Still open
- Unreleased upstream work and deferred decisions (mirror into the README watch list).
-->

## 2026-12-18 — Toolchain majors: Hono 5, Vitest 5, TypeScript pinned to 6

**Highlights**
- **Lit itself did not move.** No npm release of `lit`, `@lit/*` or `@lit-labs/*` since the previous audit, and nothing graduated from Labs. All Lit guidance stands.
- **The Vitest browser config in `testing.md` was broken.** `provider: 'playwright'` (a string) fails at startup on Vitest 5; it is now the `playwright()` factory from `@vitest/browser-playwright`.
- **TypeScript is now pinned to `^6`.** TypeScript 7 removed the JS compiler API and crashes `lit-analyzer`, the only thing type-checking templates.
- **No more `"latest"` pins.** Scaffolds had silently jumped to Hono 5; tooling now pins majors.
- **`@types/node` is pinned to `^24`.** `@lit-labs/ssr` 4.1.0 rejects 25 and 26 at install time.

### What changed upstream

| Area | Previous audit (2026-07) | Now | Effect on the skill |
|---|---|---|---|
| `lit`, `@lit/context`, `@lit/task`, `@lit-labs/ssr`, `@lit-labs/signals`, other Labs packages | 3.3.3 / 1.1.6 / 1.0.3 / 4.1.0 / 0.3.0 | Unchanged | None |
| Labs graduations | — | None (`@lit/ssr`, `@lit/signals` do not exist) | None |
| Hono | 4.x | 5.0.3 — ESM-only, runtime adapters moved to `@hono/*`, Node ≥ 22.12 | Server wiring works unchanged; pin and Node floor added |
| `@hono/node-server` | 2.0.x | 2.1.13 | None |
| Vitest | 4.x | 5.1.2 — string providers gone, inline projects inherit root config, unawaited async assertions fail | Config snippet fixed; rules added |
| Vite | 8.1 | 8.4.4 (Rolldown + Oxc) | Stale "Rollup"/"Terser" wording corrected |
| TypeScript | skill pinned `^5.5` | 7.1.2 is `latest`; 6.0.3 is the last line with the JS API | Pinned to `^6` |
| Platform (Baseline) | — | Newly available: Navigation API (2026-01), scoped custom element registries and scroll-driven animations (2026-10), CSS anchor positioning and cross-document view transitions (2026-12-08), `<dialog closedby>` (2026-12-14). Widely available: Declarative Shadow DOM (2026-08) | "Where supported" hedges replaced with dates |
| lit monorepo `main` (unreleased) | — | `partMap` directive; SSR `</style` escaping fix (#5459); SSR `CSSStyleSheet` serialization (#5400). Open PRs: SSR CSP nonce (#5455), async-directive connection state under hydrate support (#5438) | Security notes added; watch-list entries added |

### Edits to the skill
- `SKILL.md` — stack table: TypeScript `^6` with the reason, Hono 5 and Node ≥ 22.12, Vite 8, Vitest 5 with `@vitest/browser-playwright`.
- `references/project-setup.md` — every `"latest"` pin replaced with a major; `@vitest/browser` replaced by `@vitest/browser-playwright`; `engines.node` added; new notes on the Node floor, the `@types/node` `^24` pin and the TypeScript 6 pin; Vite 8 build notes (Rolldown/Oxc, `rolldownOptions`, standard decorators need Babel); compiler's TypeScript 5.9 pin called out.
- `references/testing.md` — `provider: playwright()` factory; `vitest/browser` import path; await-every-async-assertion and strict-locator rules; note on inline projects inheriting the root config.
- `references/performance.md` — `@lit-labs/compiler` cannot run on TypeScript 7.
- `references/security.md` — `unsafeCSS` is a markup sink under SSR until the `</style` fix ships; SSR-emitted `<style>` tags cannot carry a CSP nonce yet.
- `references/interaction.md` — Baseline dates for anchor positioning, `closedby`, cross-document view transitions, scroll-driven animations, `command`/`commandfor`.
- `references/routing.md` — URLPattern and Navigation API Baseline status; fallback stays until Navigation API is widely available.
- `references/architecture.md` — scoped custom element registries are now a platform feature; the Labs mixin is the wrapper, not the mechanism.
- `references/rendering-modes.md` — Declarative Shadow DOM is Baseline widely available.
- `README.md` — badges (Vitest 5, DSD, audit date now links here); audit playbook gained a smoke-test step and a changelog step; watch list gained five entries and the Navigation API entry was reworded; update rules require a changelog entry and forbid `"latest"` pins.
- `CHANGELOG.md` — created.

### Verified
- **Ran:** all five apps in lit-web-apps-examples, upgraded to Hono 5.0.3, `@hono/node-server` 2.1.13, Vite 8.4.4, Vitest 5.1.2, TypeScript 6.0.3 on Node 26 — typecheck, build and all 74 tests pass. Over HTTP, `lit-shop` serves SSG, per-request SSR, CSR and 404 routes correctly from both its dev and prod servers; `lit-launch`, `lit-tasks`, `lit-pulse` and `lit-ui` serve from dev and preview.
- **Ran:** `npm install` with `@types/node` 26 alongside `@lit-labs/ssr` 4.1.0 fails with ERESOLVE; `^24` installs.
- **Ran:** `lit-shop` also passes typecheck, build and tests on TypeScript 7.1.2.
- **Ran:** the skill's `tsconfig.json` type-checks that app under both TypeScript 6.0.3 and 7.1.2.
- **Ran:** `lit-analyzer` 2.0.3 crashes under TypeScript 7.1.2 and runs under TypeScript 6.0.3.
- **Ran:** Vitest 5 rejects `provider: 'playwright'` with "Browser Mode was enabled, but provider was not specified".
- **Read:** Hono, Vite and Vitest migration guides; lit monorepo commits, pending changesets and open PRs since 2026-07; lit.dev Labs page; `web-features` 3.51.0 for Baseline dates.
- **Not run:** browser-mode tests in a real browser (no Chromium on the audit machine), so `@open-wc/testing` 5 under Vitest 5 is unconfirmed, and no page was loaded to confirm client-side hydration; `ts-lit-plugin` and `@lit-labs/compiler` against TypeScript 6 or 7.

### Still open
- `lit-analyzer` support for TypeScript 7 — until then the pin stays at `^6`.
- Next `@lit-labs/ssr` release (the `</style` fix, `CSSStyleSheet` serialization, possibly CSP nonce).
- Next `lit` minor (`partMap`).
- `@lit-labs/ssr-client` async-directive fix (lit/lit#5438).

## 2026-07-23 — Relicense

- Relicensed from MIT to CC BY 4.0, matching html-tags-com.

## 2026-07-22 — Initial release and road-test corrections

**Highlights**
- Initial release: `SKILL.md`, thirteen reference files, README with the audit playbook and watch list (research audit dated 2026-07).
- Building the five apps in lit-web-apps-examples surfaced corrections, all applied the same day.

### Edits to the skill
- `references/rendering-modes.md`, `references/security.md` — `safeJson` snippet uses escaped `\u2028`/`\u2029` in its regexes; serialized JSON must be emitted through one audited `unsafeHTML` call because bindings inside `<script>` are HTML-escaped.
- `references/data-and-state.md`, `references/rendering-modes.md` — SSR hydration traps found building the storefront: `@lit/task` initial/pending mismatch, client-only state restored too early, a parent's `firstUpdated` firing while children still hydrate.
- `SKILL.md`, `references/project-setup.md`, `references/performance.md`, `references/routing.md` — never use a blanket `:not(:defined) { visibility: hidden }` rule in an SSR/SSG app; scope FOUC guards to client-rendered tags.
- `README.md` — links the lit-web-apps-examples proof repo.
