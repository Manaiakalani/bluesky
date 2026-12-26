<div align="center">
  <img src="website/static/img/logo.png" alt="Bluesky.ms logo" width="96" />
  <h1>🦋 Bluesky.ms</h1>
  <p><strong>A crowd-sourced, searchable directory of the Microsoft community on <a href="https://bsky.app">Bluesky</a> — MVPs, Microsoft employees, and community folks, all in one place.</strong></p>
  <p>
    <a href="https://bluesky.ms"><img src="https://img.shields.io/badge/site-bluesky.ms-0285FF" alt="bluesky.ms" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/built%20with-Docusaurus%203-3ECC5F" alt="Built with Docusaurus 3" />
  </p>
  <p>
    <a href="#features">Features</a> &middot;
    <a href="#repository-layout">Repository layout</a> &middot;
    <a href="#quick-start">Quick start</a> &middot;
    <a href="#adding-or-updating-a-profile">Adding a profile</a> &middot;
    <a href="#tech-stack">Tech stack</a> &middot;
    <a href="#contributing">Contributing</a> &middot;
    <a href="#license">License</a>
  </p>
</div>

[bluesky.ms](https://bluesky.ms) helps the Microsoft community find and follow
each other on Bluesky. This repository contains the source data — one small
JSON file per person — plus the **Docusaurus** website that turns those files
into a sortable, filterable profile directory with starter packs and tips.

> **Project status:** this repository is a fork of
> [merill/bluesky](https://github.com/merill/bluesky) (created by Merill
> Fernando) that preserves the earlier Docusaurus community directory and its
> profile data. The `bluesky.ms` domain now serves a newer registration and
> verification site; the home page built from this repo shows an archived notice
> pointing visitors to [bluesky.ms](https://bluesky.ms). This is a community
> project and is **not** a Microsoft service.

## Features

- 🔎 **Searchable profile directory** — 947 community profiles in
  `website/config/*.json`, rendered with `react-table` (search, sort, and
  category filters).
- 🏷️ **Categories and badges** — profiles are tagged by topic (`azure`,
  `microsoft365`, `security`, `dev`, `dotnet`, `intune`, `businessapps`, `data`,
  `windows`, `ai`, `powershell`, `windows365`, `modernwork`, `exchange`) and by
  type (`microsoft`, `mvp`, or community/general).
- 🚀 **Starter packs** — curated follow lists for MVPs, Azure, .NET, Intune,
  Security, Power Platform, and more (`website/docs/starterpacks.md`).
- 🌟 **Tips and tools** — custom domains, follower importers, analytics, custom
  feeds, labelers, and alternative clients (`website/docs/tips.md`).
- 📦 **Portable data exports** — `website/static/profiles.csv` and
  `profiles.json` provide the same directory as flat data files.
- ⚙️ **Automated data build** — `website/buildscript/build.js` merges
  `website/config/*.json` into the table consumed by the site, and GitHub
  Actions validate JSON changes and process profile requests.
- 🔍 **SEO-ready static site** — per-page titles and descriptions, Open Graph
  and Twitter cards, favicon and web manifest, `robots.txt`, and a generated
  sitemap.

## Repository layout

```text
website/
├── config/                  # One JSON file per Bluesky profile (the source of truth)
├── docs/                    # Docusaurus pages: home, starterpacks, tips, about
├── src/
│   ├── pages/index.jsx      # Landing page with searchable profile table
│   ├── components/CommandsTable/  # react-table wrapper (search, sort, filters)
│   ├── tableHome/           # Generated table data + column definitions
│   └── css/custom.css       # Site styling
├── static/                  # Icons, OpenGraph image, profiles.csv/json, robots.txt
├── buildscript/build.js     # Generates src/tableHome/commands.table.js from config/
├── docusaurus.config.js     # Site title, URL, navbar, metadata
└── package.json             # Docusaurus 3.10 scripts
build/scripts/AkaUtils.ps1   # PowerShell helpers used by the issue workflow
.github/                     # Issue templates + GitHub Actions workflows
CODE_OF_CONDUCT.md           # Community code of conduct
LICENSE                      # MIT
```

## Quick start

Requires **Node.js 16.14+** (Node 22 LTS recommended).

```bash
cd website
npm ci            # or: npm ci --legacy-peer-deps  (see troubleshooting below)
npm start         # local dev server with hot reload
npm run build     # production build into website/build/
npm run serve     # preview the production build
```

The build runs `prebuild` (`node buildscript/build.js`) first, which regenerates
the profile table from `website/config/*.json`. `npm run clear` wipes the
Docusaurus cache.

### Troubleshooting

- **`npm ci` fails with `ERESOLVE`** — the lockfile pins React 17 and
  `@mdx-js/react` 1.6 while Docusaurus 3.10 declares React 18 / MDX 3 peers.
  Retry with `npm ci --legacy-peer-deps`.
- **A profile doesn't show up** — check that its file in `website/config/` is
  valid JSON (the `validate-json-files` workflow runs `Test-Json` on every
  file) and that it has no stray whitespace or `\r` in field values.

## Adding or updating a profile

Each profile is a small JSON file named after the person's Bluesky handle in
`website/config/`:

```json
{
  "title": "Elio Struyf",
  "category": "microsoft365",
  "bluesky": "eliostruyf.com",
  "twitter": "eliostruyf",
  "type": "mvp",
  "did": "did:plc:2s7bigqb4exnpcpx6slu4vvs"
}
```

| Field | Description |
| --- | --- |
| `title` | Display name shown in the directory |
| `category` | Topic filter (`azure`, `microsoft365`, `security`, `dev`, `dotnet`, `intune`, `businessapps`, `data`, `windows`, `ai`, `powershell`, `windows365`, `modernwork`, `exchange`, or `null`) |
| `bluesky` | Bluesky handle (used to link to `https://bsky.app/profile/<handle>`) |
| `twitter` | Optional X/Twitter handle |
| `type` | `microsoft`, `mvp`, or community/general |
| `did` | Optional Bluesky decentralized identifier (`did:plc:...`) |

Open a pull request with the new or edited JSON file, or
[open an issue](https://github.com/Manaiakalani/bluesky/issues/new?template=add-bug.yaml)
for bugs and feature requests. To refresh the generated exports, run
`node buildscript/build.js` from `website/` and commit the result.

## Tech stack

- **Framework:** [Docusaurus 3.10](https://docusaurus.io/) (classic preset, docs-only mode)
- **UI:** React, `react-table` (search/sort/filter), Tailwind CSS, PostCSS
- **Data tooling:** Node.js build script, PowerShell (`AkaUtils.ps1`), JSON configs
- **CI/CD:** GitHub Actions — JSON validation on PRs, issue-driven profile updates
- **Hosting:** static output from `npm run build` (originally GitHub Pages)

## Contributing

Contributions welcome — whether it's a new profile, a starter pack, a tip, or a
bug fix. Open an issue or PR against this repository. For the upstream project
see [merill/bluesky](https://github.com/merill/bluesky). Please follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

**Keywords:** bluesky.ms, Bluesky directory, Microsoft community on Bluesky,
Microsoft MVPs, Microsoft employees, Bluesky starter packs, Bluesky custom
domain, Docusaurus, crowd-sourced directory, social media.

## License

[MIT](LICENSE) © 2022 Merill Fernando. This repository is a fork of
[merill/bluesky](https://github.com/merill/bluesky).
