# How we work with Git

How the team changes Power BI reports through this repo, and what to watch out for. Superset comes later.

**In short:** GitHub keeps the recipe, not the meal. Definitions (pages, visuals, measures, queries) live in Git. Data lives on each laptop and in the Service, and moves only by refresh and Publish.

---

## 1. The idea

```text
Definitions:  Power BI Desktop ── pull request ──▶ GitHub main ◀── Git sync ──▶ Power BI Service ──▶ users
Data:         Power BI Desktop ── refresh, check rows, Publish ───────────────▶ Power BI Service
```

1. **`main` is the truth.** The Service is a copy of it.
2. **Every Desktop change is a pull request (PR).** The report's maintainer reviews and merges it.
3. **Small Service edits are fine** (hiding a page, for example), committed to `main` the same day.
4. **Git keeps definitions, never data or passwords.**

Who maintains which report: [`.github/CODEOWNERS`](../.github/CODEOWNERS).

---

## 2. One-time setup (each person, Windows)

1. **Install Git for Windows and GitHub Desktop.**
2. **In PowerShell:**
   ```powershell
   git config --global core.longpaths true
   git config --global user.name "<Your Name>"
   git config --global user.email "<your work email>"
   ```
   *Why:* Power BI projects have deep folders, and Windows limits paths to 260 characters unless long paths are on. Your name and email appear on every commit.
3. **Clone the repo to `C:\Users\<you>\git\bi-reports`** (GitHub Desktop → File → Clone repository → Local path). Then put a shortcut on your Desktop (right-click the folder → Send to → Desktop).
   *Why not the Desktop itself:* on many work laptops it's synced by OneDrive (check: `[Environment]::GetFolderPath('Desktop')` shows `OneDrive` in the path). Power BI projects in a synced folder can fail to save, OneDrive would upload the data cache, and the long path eats the 260 characters.
4. **The folder is named after the repo, not a branch.** A branch is which version of the files the folder holds right now. GitHub Desktop shows it as *Current branch*.

Only people who commit or update **from the Service** (maintainers, workspace admins) add a GitHub account in the workspace's Git settings, each with their own fine-grained token (resource owner: our organization; repository: this one; Contents: read and write). Never share a token.

---

## 3. Data: `cache.abf`

- Each report's data lives in `<Name>.SemanticModel\.pbi\cache.abf` on **your laptop only**. It's in `.gitignore`, so it's never pushed.
- **It survives pulls and branch switches.** Git never touches ignored files. So you need data **once per report per laptop**, not once per change.
- A fresh clone opens **empty**. To get data for a report the first time, in this order:
  1. **Refresh in Desktop**, if you have access to its sources.
  2. **Copy the latest cache** from the team's caches folder (`<caches folder>\<Report>\cache.abf`). With Power BI Desktop **closed**:
     ```powershell
     $m = "$HOME\git\bi-reports\powerbi\<ws>\<Report>\<Name>.SemanticModel\.pbi"
     New-Item -ItemType Directory -Force $m | Out-Null
     Copy-Item "<caches folder>\<Report>\cache.abf" "$m\cache.abf"
     ```
     If the model gained new columns or tables since that cache was made, refresh just those tables.
  3. **Last resort:** download the PBIX from the Service. Microsoft says this is unreliable once a report is deployed with Git. Open it in a temporary folder outside the repo, take only its data, and never commit from that copy.
- **Maintainers** replace their report's cache in the caches folder after each refresh and Publish. That folder holds data: keep its access restricted to the team.

---

## 4. Making a change

1. **Claim it.** Open an issue ("BoletimMensal: change the district filter") and assign yourself. *Why:* two people on the same visual means a conflict.
2. **Update and branch.** In GitHub Desktop: switch to `main`, **Fetch/Pull**, then **New branch**, e.g. `boletim/filtro-distrito`. *Why:* your work stays separate until it's approved.
3. **Open the report** with the `definition.pbir` file in its `.Report` folder. Edit. **Close & Apply** any Power Query edits. Go back to the **first page**, save, and **close Power BI Desktop**.
4. **Commit** with a message that says what changed and why, then **Push**.
5. **Open a pull request** to `main`: which pages, visuals or measures changed, with a before/after screenshot. Request the report's maintainer as reviewer.
6. **The maintainer reviews** the diff (measures are plain DAX; each visual is its own small file), and opens the branch in Desktop if needed.
7. **The maintainer merges** with **Squash and merge**, then **updates the Service right away**:

| Change | After the merge |
|---|---|
| Visuals or pages | Source control → **Update all**. No Publish |
| Measures, calculated columns or tables (DAX) | **Update all**. The Service recalculates them; no refresh needed |
| Power Query, or new columns from a source | Pull `main`, **refresh in Desktop**, **Publish**, then check Source control shows 0 changes |
| Refresh only (no definition change) | On a freshly pulled `main`: refresh, check row counts, **Publish**. No PR |

**Only maintainers Publish.** Publish sends your laptop's data along with the definitions: a copy with old or no data would put old or no data in front of users.

**Why "right away":** the workspace holds many reports, and **Update all** brings in every report's merged changes at once. Until someone updates, nobody can commit Service edits in that workspace.

---

## 5. Two people on the same report

- Each person works on **their own branch**.
- **Split by page or visual.** Different pages and different measures merge by themselves. The same visual or the same measure is a conflict.
- When the first PR is merged, the second person runs **Branch → Update from main** in GitHub Desktop, chooses a version for any conflicting file, then **Continue merge** and **Push**.
- Keep PRs small and merge often.

---

## 6. Edits in the Service

- After an edit in the Service (e.g. hiding a page), open the workspace's **Source control**, commit it with a clear message, and tell the team. Everyone then pulls `main` before opening Desktop.
- **After every Publish, open Source control:**
  - 0 changes: done.
  - Only format changes (a `$schema` version, a new setting): commit once from the Service, then `git pull`.
  - Real content changes: someone published a copy that wasn't merged. Stop and ask the maintainer.

---

## 7. Things to never do

- Commit `cache.abf`, a PBIX, a CSV or any file with data.
- Put passwords, tokens or keys anywhere in the repo.
- Open Power BI Desktop before pulling, or pull and switch branches while Desktop is open.
- Publish without refreshing first, or Publish as a non-maintainer.
- Create, rename or delete report folders by hand in the repo. Rename and move in the Service, then commit.
- Give two items in the workspace the same name. Git sync fails on duplicates.

---

## 8. Noise you'll see in pull requests

Desktop rewrites some files on save. These changes are harmless:

- `$schema` version bumps in files Desktop rewrote.
- `activePageName` in `pages.json` (save on the first page to avoid it).
- Tiny position changes on visuals.
- `diagramLayout.json` (the model diagram's layout).
- A **synced slicer** is stored once per page, so one slicer change shows in several `visual.json` files.

---

## 9. What Git sees

| You do this | In Git? |
|---|---|
| Change a visual or a page | Yes: files under `<Name>.Report/definition/pages/` |
| Change a measure, table, relationship or Power Query step | Yes: `.tmdl` files under `<Name>.SemanticModel/definition/` |
| Change the theme or a logo | Yes: `StaticResources/` |
| Refresh data | **No.** Data stays in `cache.abf` on your laptop |
| Edit in the Service | Yes, as a change in Source control, to commit |

Fabric syncs reports and semantic models. Items it doesn't support (for example, older dataflows) stay in the workspace and are simply not synced.
