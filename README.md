# BI reports

The team's Power BI reports and Superset dashboards.
| Folder | Oque tem |
|---|---|
| `powerbi/` | Power BI reports, synced with the Power BI Service workspace (Fabric Git integration) |
| `superset/` | Superset dashboard exports |
| `docs/` | |

## The four rules

1. **`main` is the truth.** What's on `main` is what users see. The Service is a copy of it.
2. **Every Desktop change is a pull request**, reviewed and merged by the report's maintainer ([CODEOWNERS](.github/CODEOWNERS)).