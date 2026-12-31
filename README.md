# TapTry

TapTry is a guided interactive trial platform for the TapeOut ecosystem.

**Website:** https://mrmxblack.github.io/taptry/

Sixteen projects, five hands-on steps each, about three minutes per trial.
No wallet and no account are needed to try a project. English and
Simplified Chinese, light and dark, phone and desktop.

Every step says what it is:

- **SIMULATED** means practice inside TapTry, not the real chain.
- **LIVE** means the real external site.
- **VERIFIED** means checked against the linked source.
- **UNAVAILABLE** means it cannot be tested here, said plainly.

TapTry is an independent community tool. It is not official TapeOut,
and no project here has endorsed it.

## What works on GitHub Pages

This repository is the public GitHub Pages edition. The built site is
served from the repository root on the `main` branch.

Works fully in the browser:

- Home, Explore, project detail, all sixteen trials and all eighty steps
- Results, My Journey, saved projects and local progress
- English and Simplified Chinese
- Light and dark themes and reading settings
- Search, categories and progress filters
- Journey export, import, clear and undo on the visitor's device
- Completion and Journey cards generated on the device
- External project and source links

Progress stays on the visitor's device in browser storage. There is no
TapTry account and no wallet connection.

## Feedback and project submissions

GitHub Pages is static hosting. It cannot run TapTry's server, database,
private owner login, owner diagnostics, owner guide or research watchlist.

This edition therefore uses GitHub Issue Forms:

- Feedback form: https://github.com/MrMxBlack/taptry/issues/new?template=feedback.yml
- Project submission form: https://github.com/MrMxBlack/taptry/issues/new?template=project-submission.yml
- Triage: https://github.com/MrMxBlack/taptry/issues

The forms in TapTry prefill the GitHub form. Nothing is sent until the
visitor submits the GitHub form. A GitHub account is needed, submitted
issues are public, and feedback is not sent automatically to a project
team. Never put private details, seed phrases or private keys in an issue.

The Studio page in this edition explains this and links to GitHub Issues.
It does not fake private Studio data or counts.

## Editions compared

| Option | Website | Feedback and submissions | Studio | Tradeoff |
| --- | --- | --- | --- | --- |
| **GitHub Pages plus Issue Forms, used here** | Public GitHub domain | Public GitHub issues, GitHub account needed | GitHub Issues triage | Simple and public, but no private in-site inbox |
| Muse Share | Muse public link | Stored privately in TapTry | Full private owner Studio | Everything in one place, but not the GitHub domain |
| GitHub Pages plus external backend | Public GitHub domain | In-site forms stored by Supabase, Firebase, Cloudflare or similar | Private Studio with backend auth | Most complete on GitHub domain, but more accounts, secrets, cost and maintenance |

The Muse artifact edition remains the full server version with private
feedback, submissions, review, diagnostics, guide and watchlist. None of
that private material is included in this public repository.

## Develop

Requirements: Bun.

```sh
bun install
bun run check
```

`bun run build` writes the production browser bundle to `assets/`.
GitHub Pages serves `index.html` and `assets/` from the root of `main`,
so commit the built assets with source changes.

## Repository layout

- `index.html` and `assets/`: built GitHub Pages site
- `src/`: public browser source for the static edition
- `.github/ISSUE_TEMPLATE/`: feedback and project submission forms
- `.github/workflows/build.yml`: build check
- `scripts/build.mjs`: Bun production build

## Safety

- No wallet, signature or paid API is required.
- External demos are labelled and opened as external sites, or shown in
  a sandboxed preview where the trial says so.
- Submitted project links are not fetched by TapTry.
- Approving or discussing a submission does not publish a trial by itself.
