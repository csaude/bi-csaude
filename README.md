# BI reports

The team's Power BI reports and Superset dashboards, as text files.

| Folder | What's there |
|---|---|
| `powerbi/` | Power BI reports, synced with the Power BI Service workspace (Fabric Git integration) |
| `superset/` | Superset dashboard exports (later) |
| `docs/` | How we work ([WORKFLOW.md](docs/WORKFLOW.md)) and each report's drawings |

## The four rules

1. **`main` is the truth.** What's on `main` is what users see. The Service is a copy of it.
2. **Every Desktop change is a pull request**, reviewed and merged by the report's maintainer ([CODEOWNERS](.github/CODEOWNERS)).
3. **Small edits in the Service are fine** if they're committed to `main` the same day, from the workspace's Source control pane.
4. **Git keeps definitions, never data or passwords.** Data reaches the Service by refresh and Publish, never through Git.

Read [docs/WORKFLOW.md](docs/WORKFLOW.md) before your first change.
