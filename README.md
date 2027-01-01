# StructLab Studio — Interactive Engineering Problem Solvers (Practice Edition)

A standalone, zero-dependency Civil Engineering problem solver web app built with pure **HTML, CSS, inline SVG, and vanilla JavaScript** in **SI units**. Designed as a practice build and reference architecture for GitHub Pages deployment.

## Included Problem Solvers

| Problem ID | Topic | Standalone File | Solver Function |
| :--- | :--- | :--- | :--- |
| **P1** | Simply Supported Beam Support Reactions (Inclined Point Load + UDL) | `solvers/ce3102-beam-reactions-p1-practice.html` | `solveP1()` |
| **P2** | Determinate 5-Member Plane Truss (Method of Joints) | `solvers/ce3102-plane-truss-p2-practice.html` | `solveP2()` |
| **P3** | Composite T-Section Centroid & Moment of Inertia (`Ix`) | `solvers/ce3102-composite-centroid-p3-practice.html` | `solveP3()` |

## Key Engineering & Technical Features

- **100% Standalone Single-File Solvers:** Each file in `solvers/` embeds its own CSS, parametric `<svg>`, math engine, and validation logic — works both on GitHub Pages and offline by double-clicking the `.html` file.
- **Strict Matching Problem IDs:** Every card, input, output, heading, and core JS function follows the `p1` / `p2` / `p3` naming convention (`id="solver-p1"`, `id="p1-P"`, `id="p1-out-Ax"`, `solveP1()`).
- **Live Parametric SVG Schematics:** Diagrams scale dynamically with dimensions and loads, support interactive click-to-inspect elements, and highlight structural states (such as Tension, Compression, and Zero-Force Members).
- **Defensive Validation:** Prevents `NaN`, `Infinity`, division by zero, and impossible geometry with clear inline engineering error alerts.

## Deploying to GitHub Pages

1. Push this repository to GitHub with `index.html` at the repository root.
2. Open **Repository → Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, select **`main`** and **`/ (root)`**, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.
