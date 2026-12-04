<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Changelog and releases

`CHANGELOG.md` follows Keep a Changelog. A change users get has its line under `## [Unreleased]`,
added in one Markdown-only changelog PR after the code PRs merge (one per batch; CI-, test- and
internal-docs-only changes skip it). A release, only when a maintainer asks, is a prep PR that moves
those lines under `## [X.Y.Z] - YYYY-MM-DD`, leaves Unreleased empty, updates the compare links and
every place naming the version, and says "Part of #N", never a closing keyword; after it merges with
CI green, a maintainer tags `vX.Y.Z` on that merge commit and the GitHub release notes are that
section.
