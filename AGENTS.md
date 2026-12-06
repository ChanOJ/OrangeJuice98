# OrangeJuice98: agent notes

Static, read-only archive of Orange Juice 1998 (classic ASP + flat text files, no SQL) on
bunny.net. Setup, regeneration, hardening, deploy: [README.md](README.md). It is the template of
the ASP-site archives (OrangeJuice99, LTP*, ...).

- `site/` is generated and committed: never edit it by hand. Fix `scripts/statify.py`,
  regenerate, run `scripts/verify_build.py`, then branch + PR.
- The raw originals (logins, visitor logs, ASP sources) live **outside** the repository:
  `~/Code/OrangeJuice98-private/site-raw/` (or `$OJ98_RAW`). Only copy: never move, edit or commit
  it, and never copy any of it into the repository, a commit, a PR or a published page. The
  published tree stays redacted (`????` placeholders, see "What was changed from the original").
- Merging a change under `site/` deploys automatically (CI); applying `infra/` is a manual
  workflow run. Never deploy by hand.
- Never rebuild `site/` while the user previews it without asking first.
- Pending cross-links: README "To Do".
