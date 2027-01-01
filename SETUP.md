# GitHub Daily Commit Chart — Setup

Prepared for the profile repository `muttuvittal818/muttuvittal818`.

## Included files

- `.github/workflows/contribution-chart.yml` — generates the chart daily and when manually run.
- `README.md` — the chart embed snippet.
- `.gitignore` — ignores common local OS files.

## Install

1. Open https://github.com/muttuvittal818/muttuvittal818
2. Upload the contents of this folder to the repository root. Preserve `.github/workflows/`.
3. Replace the existing `contribution-chart.yml` workflow with this version if prompted.
4. Keep your existing profile README content. Copy only the chart section from this folder's `README.md` into your existing `README.md`.
5. Open **Actions** → **Update GitHub Commit Chart** → **Run workflow**.
6. After success, open the `output` branch and confirm `contributions-commits.svg` exists.
7. Refresh your profile README.

## Chart settings

- `types=commit`: commits only.
- `granularity=day`: one bar per day.
- `cumulative=false`: no cumulative total line.
- `style=clean&theme=light`: clean, light appearance.
- `period=365`: latest 365 days, not strictly January 1 through December 31 of the current calendar year.

The default `github.token` reads public contribution data. For private repository activity, use a Personal Access Token with appropriate repository access, save it as a repository secret (for example `GH_PAT`), and change the workflow's token line to:

`github_token: ${{ secrets.GH_PAT }}`

Never paste a token into README or workflow source.

The gcchart action publishes the generated SVG to the `output` branch. The README image URL points to that file.
