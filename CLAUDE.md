# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This repository is a personal archive of coursework submissions for Awet's 2020
"GADS" (Google/Grow with Google Cloud) training program. It is **not a software
project** — there is no build system, package manifest, source code, linter, or
test suite. Do not assume standard app conventions (npm/pip installs, CI, etc.)
apply here.

## Structure

- `README.md` — one-line repo title.
- `Translations/*.mdown` — lab writeups/notes (in Markdown, `.mdown` extension)
  documenting Google Cloud Platform lab exercises: App Engine, Compute Engine,
  Kubernetes Engine. These are step-by-step lab logs, not prose translations.
- `screenshots/*.JPG` — screenshots evidencing completed labs (Console/Cloud
  Shell, BigQuery, Cloud Marketplace, Compute Engine, Kubernetes Engine,
  Deployment Manager & Cloud Monitoring, Private Google Access/Cloud NAT, VPC
  Networking, Infrastructure Preview). Filenames correspond 1:1 with the
  `.mdown` lab names where both exist.

## Working in this repo

- Content is static documentation of completed work; there's nothing to run,
  build, or test.
- When adding a new lab writeup, follow the existing pattern: a `.mdown` file
  in `Translations/` with matching screenshot(s) in `screenshots/`, named after
  the lab title.
- Preserve the existing `.mdown` extension for new lab files instead of
  switching to `.md`, to stay consistent with the current files.
