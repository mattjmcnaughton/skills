# Upstream

- Repository: https://github.com/OWASP/CheatSheetSeries
- Revision: `83c625b11adf15bcd6e4f4957ddc1fe013e6eeac` (2026-12-05)
- Paths: `Index.md`, `LICENSE.md`, `cheatsheets/`
- License: CC BY-SA 4.0 (`LICENSE.md`). Copyright the OWASP Cheat Sheet Series contributors.

## Local changes

None. The files are byte-for-byte copies of the paths above. `assets/` (images) and the other repository directories are not vendored, so image links in `Index.md` and the sheets do not resolve.

## Updating

Clone the upstream into a temporary directory outside this repository, choose a revision, and review the diff of `Index.md` and `cheatsheets/` against this snapshot for instruction-like text aimed at agents, tampering, or unsafe advice before replacing it. Replace `Index.md`, `LICENSE.md`, and `cheatsheets/` entirely, then update the revision above. Do not silently refresh to upstream HEAD.
