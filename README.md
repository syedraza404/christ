# The Tree of Christian Thought (`christ.syedraza.com`)

An interactive HTML5 Canvas 2D intellectual genealogy mapping Christian thinkers across 21 centuries—built as part of **Networks of Knowledge** (`atlas.syedraza.com` / `syedraza.com`).

## Features
- **High-Density 60 FPS Canvas Engine**: Viewport frustum culling + greedy screen-space label collision avoidance designed to scale smoothly to 600–1,500+ thinkers.
- **Three Deterministic Layouts**: `Tree` (chronological era hierarchy), `Spread` (8 parallel tradition streams), and `Centuries` (horizontal century bands with sticky labels).
- **Spreadsheet-Driven Workflow**: Automatically loads `./data/christianity.json` (or `./data/christianity.xlsx` via SheetJS) and supports drag-and-drop `.xlsx`/`.json` uploads directly in the browser.
- **Scholarly Drawer & Check Chain**: Click any node to trace upstream teachers (amber) and downstream heirs (cyan), inspect contested classifications, verify cited sources, and step backward along the shortest BFS path to Apostolic roots.
- **Deep Linking**: Share specific thinkers and layouts via URL hash, e.g., `https://christ.syedraza.com/#thinker=augustine&layout=centuries`.

## Updating the Dataset
1. Open `data/christianity.xlsx` in Excel or Google Sheets.
2. Add rows to `Thinkers`, `Lineages`, `Debates`, and `Sources`.
3. Either drag-and-drop the updated `.xlsx` onto `christ.syedraza.com` and click **Key & Export -> Download JSON** to replace `data/christianity.json`, OR delete `data/christianity.json` so the site fetches `data/christianity.xlsx` directly.

## Deployment (GitHub Pages + GoDaddy)
1. Push this repository to `github.com/syedraza404/christ` (branch `main`).
2. In GitHub: **Settings -> Pages -> Build and deployment -> Deploy from a branch (`main` / `/ (root)`)**.
3. In GoDaddy DNS for `syedraza.com`: add a `CNAME` record with Host `christ` pointing to `syedraza404.github.io`.
4. Return to GitHub Pages settings, verify `christ.syedraza.com` appears as the custom domain (read from `CNAME`), and enable **Enforce HTTPS** once DNS propagates.
