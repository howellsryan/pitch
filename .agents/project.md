# Project profile

## Commands

- `npm ci`, then `npm run dev`. `npm run preview` serves the production build on port 4173. The legacy build needs Python 3.
- One test file: `npx vitest run src/modules/<name>.test.js`.
- The gate runs what `.github/workflows/deploy.yml` runs. The legacy validator reports a number of allow-listed failures; the bridge around it (`src/validate_p0.py`) must pass, and the count alone proves nothing.

[Verification](../docs/engineering/verification.md) has the conditional checks and the definition of done for roadmap phases.

## Proof

Open the running app and play the affected journey at 390 px, and wider if the layout changed. Look at the screenshots; a passing build says nothing about how a screen looks. There is no browser test suite and none may be added.

For simulation and persistence hot paths, measure the budgets in `AGENTS.md` by hand. For balance, compare the deep balance report before and after.

## High-risk areas

- **Saves** (`src/modules/db.js`, migrations, career slots). Old careers must load. Svelte state is a deep proxy that IndexedDB cannot clone, so convert it at the boundary that owns the write.
- **The event queue** (`save.pendingEvents`) and season settlement. One advance resolves one event.
- **Match maths** and anything that changes the order in which seeded random numbers are drawn. The same seed must give the same season.
- **Module order.** The legacy build concatenates `src/modules/`, so imports and top-level code there affect both builds.
- **Player data and ratings.** Use the pipeline and keep the provenance.

## Where things live

The table in `AGENTS.md` maps each area to its reference. The roadmap records status; `docs/engineering/delivery-baselines.md` is history, not current evidence.

## Delivery

Branch, then a pull request against `main` in small finished slices. Cloudflare builds a preview for each branch. In the handover give the pull request, the preview link for the final commit, the next milestone and anything unverified.
