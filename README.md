# Diagram Canvas

Diagram Canvas is an offline browser tool for developers preparing system design and low-level design (LLD) diagrams. The planned editor lets contributors create boxes, labeled arrows, and text, then export diagrams as PNG or JSON.

## Project setup

This project has no third-party dependencies. The editor is a single HTML file and can be opened directly in a modern browser; no install or build step is needed. Node.js is available for optional local scripts, but the editor does not require a Node server to run.

## Contributing

- Keep the editor self-contained in `index.html` unless the project requirements are deliberately revised.
- Use browser APIs and plain JavaScript. Do not add frameworks, CDN links, external assets, or network calls.
- Keep the HTML file under 400 lines and use clear comments.
- Preserve JSON import compatibility by supplying defaults for omitted fields and leaving the current diagram unchanged when an import is invalid.
- Update `AGENTS.md`, `DESIGN.md`, and `PRODUCT.md` when changing contributor guidance, visual behavior, or product scope.
- Keep changes focused and describe any manual browser checks performed in the contribution summary.

## Testing

Open `index.html` directly in a browser and follow the manual checklist in [`AGENTS.md`](AGENTS.md). Verify the page works offline. There is no dependency installation or build step.

## Project notes

- [`AGENTS.md`](AGENTS.md): coding constraints and manual test checklist
- [`DESIGN.md`](DESIGN.md): visual and interaction design
- [`PRODUCT.md`](PRODUCT.md): product purpose, scope, and exclusions
