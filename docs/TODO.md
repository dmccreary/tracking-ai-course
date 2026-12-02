# Zensical migration TODO (not fixed here — out of scope)

This file is excluded from the build (`exclude_docs: **/TODO.md`). It
documents real issues found during the MkDocs → Zensical migration that were
**not** fixed in this repo because the content lives in the
`docs/sims/shared/` git submodule (`dmccreary/shared-microsims`), not in
`tracking-ai-course` itself. Per the migration runbook, submodule content
bugs must be fixed in the submodule's own repo.

## Live regression: duplicate `og:image`/`twitter:image` tags on shared MicroSim pages

The `social` plugin is active in this repo's `mkdocs.yml`. Under production
(`zensical build`), any page with `image:` frontmatter but **without**
`social: {cards: false}` gets **two** `og:image`/`twitter:image` tag pairs —
one from this repo's `overrides/main.html` and one from Zensical's own
auto-generated social card. Confirmed empirically on
`sims/shared/technology-adoption/`.

The following pages, all inside the `shared-microsims` submodule, are
missing `social: {cards: false}` and need it added **in that repo**:

- `sims/shared/book-gen-workflow/index.md`
- `sims/shared/eight-ai-forces/index.md`
- `sims/shared/technology-adoption/index.md`
- `sims/shared/moores-law/index.md`
- `sims/shared/ai-cmm/index.md`
- `sims/shared/four-futures/index.md`
- `sims/shared/ai-flywheel/index.md`
- `sims/shared/projecting-ai/index.md`
- `sims/shared/hype-cycle/index.md`
- `sims/shared/ai-doubling-rate/index.md`
- `sims/shared/blooms-taxonomy/index.md`
- `sims/shared/ai-causes/index.md`

## Cosmetic: leading-`/` `image:` frontmatter on the same pages

The same 12 pages above have `image:` frontmatter starting with a leading
`/` (e.g. `/sims/shared/technology-adoption/technology-adoption.png`).
Combined with `site_url` already ending in `/`, this produces a
double-slash URL (`.../tracking-ai-course//sims/shared/...`). GitHub Pages
tolerates this (resolves 200 anyway), so it is not live-breaking, but it
should be cleaned up (strip the leading `/`) in the `shared-microsims` repo
for consistency with the rest of the fleet.

## Genuine missing image files (pre-existing, not fabricated)

Three pages in the submodule have `image:` frontmatter pointing at files
that do not exist on disk:

- `sims/shared/book-gen-workflow/index.md` → `/sims/book-gen-workflow/book-gen-workflow.png`
  (also missing the `shared/` path segment)
- `sims/shared/eight-ai-forces/index.md` → `sims/eight-ai-forces/eight-ai-forces.png`
  (also missing the `shared/` path segment)
- `sims/shared/four-futures/index.md` → `/sims/four-futures/four-futures.png`
  (also missing the `shared/` path segment)

These need real screenshots generated and the path prefix fixed, in the
`shared-microsims` repo.

## Not a bug, just documented: `mkdocs build --strict` false positives

`articles/winner-takes-all.md` has 10 markdown links of the form
`[...](../../sims/shared/cld-viewer/main.html?file=...)`. `mkdocs build
--strict` flags these as broken (it resolves relative links against the
*source* docs/ tree depth), but they are verified correct via
`urllib.parse.urljoin` against the real rendered page URL (which, for a
flat/non-`index.md` source file, is one directory level deeper than the
source nesting because of `use_directory_urls`). Do not "fix" these — doing
so would break the real, live links. Zensical's own build has no such
false positive for this page.
