# Power BI

Each Power BI Service workspace is connected to **one folder** here: `powerbi/<ws>/`.

- Fabric writes every report and semantic model of that workspace into its folder.
- **Folders inside the workspace become folders here**, so each report has its own: `powerbi/<ws>/<Report>/`, holding `<Name>.Report/` and `<Name>.SemanticModel/`.
- There's no `.pbip` file. Open a report in Power BI Desktop with the `definition.pbir` file inside its `.Report` folder.
- A `README.md` next to a report is ignored by Fabric. Keep drawings in `docs/<report>/`.
- Don't create, rename or delete item folders by hand, and leave the `.platform` files alone. Renames and moves are done in the Service, then committed.
