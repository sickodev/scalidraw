# Agent Instructions

## Project goal
Maintain a small offline diagram editor for developers preparing system design and low-level design diagrams.

## Constraints
- Keep the application in the single `index.html` file.
- Use only browser APIs: no dependencies, frameworks, CDN links, or network calls.
- Keep `index.html` under 400 lines.
- Use plain JavaScript and add clear comments where behavior needs explanation.

## Testing
Open `index.html` directly in a browser and run the checklist below. Confirm the app works offline. No build step is required.

### Manual test checklist
- Add a box, add an arrow between two boxes, add text
- Drag, select, delete, and double-click edit each work
- Undo reverses each action type
- Export PNG downloads a valid image
- Save JSON, then Clear All, then Import JSON restores the diagram
- Import a hand-written JSON with missing fields and it still loads
- Import a non-JSON file and it shows an alert without changing the canvas

## Code style
Use plain JavaScript, clear comments, readable names, and keep the app under 400 lines. Preserve the one-file, offline design.
