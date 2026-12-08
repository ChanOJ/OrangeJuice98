# OrangeJuice98: agent notes

Static, read-only archive of Orange Juice 1998 (classic ASP + flat text files, no SQL) on
bunny.net. Setup, regeneration, hardening, deploy: [README.md](README.md). It is the template of
the ASP-site archives (OrangeJuice99, LTP*, ...).
Shared rules of generated-site repositories (committed `site/`, `publish.sh`, checks, raw originals
kept out, never deploy by hand): skill `old-sites-orchestrator`.

- The raw originals live in `~/Code/OrangeJuice98-private/site-raw/` (or `$OJ98_RAW`). The
  published tree stays redacted (`????` placeholders, see "What was changed from the original").
- Applying `infra/` is a manual workflow run.
- Pending cross-links: README "To Do".
