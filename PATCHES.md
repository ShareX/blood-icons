# ShareX/blood-icons Patches

Fork of [decocereus/blood-icons](https://github.com/decocereus/blood-icons) (base `635a578`, tag `v0.1.1`).
Upstream files under `src/`, `style/`, `tools/`, `gallery/`, `docs/`, and `pack/` are left untouched so upstream updates merge cleanly.

| # | Area | Change | Upstream issue |
|---|---|---|---|
| 1 | `workspace.blood` | Register `desktop` and `desktop/demo` workspace members. | — (fork feature) |
| 2 | `desktop/` | Native desktop renderer (`blood_icons_desktop`) decoding `art.blood` directly into `ShareX/blood` `pkg/svg` paths with analytic AA clipping, open-icon dipping, `pkg/motion` exact CSS `cubic-bezier` keyframes for all 43 moves plus `bi-slosh`/`bi-dry`/`bi-wet`, `Renderer.render_move` override (e.g. `bi-shake` on missing tools), reduced motion, and `done` flag for zero idle redraws. | — (fork feature) |
| 3 | `desktop/demo/` | Native `pkg/ui` demo window (`camera`, `rocket`, `bell`, `arrow-right`) with fill presets, light/dark toggle, play button, frame counter, and `--headless-render`. | — (fork feature) |
