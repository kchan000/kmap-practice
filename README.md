# K-Map Practice Lab

A dependency-free browser application for practicing Boolean simplification with two, three, or four variables.

## Run locally
Open `index.html` in a browser. No installation or server is necessary.

## Publish on GitHub Pages
1. Create a GitHub repository (for example, `kmap-practice`).
2. Upload `index.html` and `README.md` to the root of its `main` branch.
3. In Settings > Pages, choose Deploy from a branch, then `main` and `/ (root)`.
4. Save and use the Pages URL displayed by GitHub.

## Student workflow
Choose variables and SOP/POS. Generate a random map or create a custom map. Click target cells, then Add group. Groups can wrap around edges and overlap. Each group contributes a term to the expression. Cover every target cell. Reveal the optimized solution to compare.

## Draft decisions
- Binary cells only (no don't-care X entries yet).
- Random maps use independent random bits.
- Switching SOP/POS preserves cell values but resets student groups.
- Optimization enumerates all legal toroidal rectangles, retains prime implicants, then uses exact memoized set cover to minimize group count and break ties by literal count.
- Group membership is shown using colored labels, not drawn loops.
- All computation is client-side; no student data is collected.
