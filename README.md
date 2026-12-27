# Tennis Trends

A case study in quantitative tennis metrics on my own practice sessions: rally length, stroke speed, accuracy, net clearance and body metrics from video.

- **Dashboard:** https://johngavin.github.io/tennis-trends/
- **What is here:** the finished pages, charts, data downloads and short clips, written by an R pipeline. Nothing here is edited by hand; each release replaces the whole folder.
- **How it is made:** R, targets, DuckDB and Nix. Tested parsers read the tracking exports, every number is computed at build time, and layout and privacy checks run before each release.
- `export_manifest.tsv` lists every exported file with its size and SHA-256 hash.
