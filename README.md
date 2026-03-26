# Flow Board — Drag-and-Drop Kanban

A clean, tactile Kanban board built with vanilla JavaScript. No dependencies, no build step.

---

## Running Locally

```bash
# Option 1 — open directly
open index.html   # macOS
start index.html  # Windows

# Option 2 — local dev server (avoids any browser quirks)
npx serve .
# or
python3 -m http.server 8080
# then visit http://localhost:8080
```

No installation required. The app is a single `index.html` file with no external dependencies beyond two Google Fonts.

---

## Implementation Details

### Drag-and-Drop

Built entirely on the **HTML5 Drag and Drop API** — no libraries.

Key events used:

| Event | Where | Purpose |
|---|---|---|
| `dragstart` | Card | Captures the dragged card's ID; dims the original |
| `dragover` | Column | Prevents default (enables drop); calculates insertion point; shows placeholder |
| `dragleave` | Column | Removes visual feedback when cursor exits |
| `dragend` | Card | Cleans up styles and placeholder |
| `drop` | Column | Moves the card in state, saves, re-renders |

**Insertion logic** (`getDragAfterElement`): On every `dragover`, the Y-position of the cursor is compared against the midpoint of every non-dragged card in the column. The card where the cursor is above its midpoint becomes the "insert before" target. This gives a pixel-precise drop position, not just column-level sorting.

A animated **drop placeholder** (dashed outline) is inserted at the calculated position in real time so users can preview where the card will land.

### State Persistence

All state lives in a single JS object:

```js
{ cards: [ { id, col, text }, … ] }
```

- `loadState()` reads from `localStorage` at boot; falls back to seed data if empty or corrupted.
- `saveState()` is called on every mutation (add, move, delete).
- Key: `flowboard_v1` — versioned so future schema changes don't break old data.

---

## Key Design Decisions

**Single-file vanilla JS** — No build toolchain means zero setup friction. The whole app is one `index.html` you can double-click. For a task of this scope, a framework would add complexity without benefit.

**Re-render on every change** — Rather than surgically mutating the DOM, every state change calls `render()` which rebuilds the board. This is simple to reason about, and for this data size (tens of cards) is imperceptibly fast.

**Ordered array instead of column maps** — Cards are stored in a flat array with a `col` field. Their array order encodes their visual order within a column. This makes cross-column drag reordering trivial: remove from old position, splice into new position.

**No external drag library** — `react-beautiful-dnd`, `dnd-kit`, etc. are excellent but would require a build step and add KB. The native API is sufficient here and keeps everything dependency-free.

---

## Potential Improvements (with more time)

- **Edit cards in place** — click a card text to edit inline
- **Card metadata** — due dates, priority tags, assignee avatars
- **Keyboard accessibility** — full keyboard navigation for drag-and-drop (WCAG 2.1)
- **Undo / redo** — maintain a history stack; `Ctrl+Z` to undo last action
- **Search & filter** — filter cards by keyword or tag across columns
- **Multiple boards** — board switcher with named boards, all in localStorage
- **Smooth animations** — FLIP animation technique for cards sliding between columns
- **Drag handle** — dedicated drag handle icon instead of the whole card surface
- **Cloud sync** — replace localStorage with a backend (e.g. Supabase) for multi-device support
- **Column customisation** — add, rename, reorder, or delete columns
