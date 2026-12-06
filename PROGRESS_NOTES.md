# Progress Notes: Exploring the Excalidraw Codebase

**Goal:** get familiar with how Excalidraw's pieces connect. Nothing fixed or changed.
**Repo:** `excalidraw/excalidraw` at commit `4ad1c82`. App run locally with Vite.

---

## Map of the repo (what I learned first)

| Folder | What it is |
|---|---|
| `excalidraw-app/` | The excalidraw.com website (collab, sharing). Thin wrapper around the library. |
| `packages/excalidraw/` | The editor itself, a React component library. **Most behavior lives here.** |
| `packages/excalidraw/components/App.tsx` | The giant main class component. Owns the scene, state, store and history. |
| `packages/excalidraw/components/App.*.ts` | Helper classes split out of `App.tsx` (`App.selectionTool.ts`, `App.duplicate.ts`, …). |
| `packages/excalidraw/actions/` | One file per user command (undo, delete, change color…). |
| `packages/element/` | Element data: creating, duplicating and mutating shapes. |
| `packages/history/` | `Store` (detects changes) and `History` (undo/redo stacks). |

**Big idea, the action system:** almost every user command is an **Action** object with:
- `perform()`: takes the current elements and appState, returns new ones
- `keyTest()`: "does this keyboard event trigger me?"
- `PanelComponent`: the button or control shown in the UI

The `ActionManager` (`actions/manager.tsx`) holds all actions and runs them. That's why
keyboard shortcuts and toolbar buttons can share one implementation.

### Navigation strategies I used
1. **Start from something visible:** a keyboard shortcut, a UI label, a `data-testid`.
   Then `grep` for it.
2. **Follow the name:** `actionHistory.tsx` → `createUndoAction` → who calls it?
3. **Follow the method call:** `this.app.duplicate.duplicateDraggedSelection(...)`.
   Find where `duplicate` is assigned in `App.tsx`, then open that file.
4. **Read comments near the code.** One comment ("a note's label passes the pick on to
   the note") led me to discover the native sticky note element.
5. **Confirm in the running app** that the behavior matches what the code says.

---

## Behavior 1: Undo / Redo (Ctrl+Z, Ctrl+Shift+Z)

**Tested in app:** made a sticky, Alt-dragged a copy, Ctrl+Z removed the copy, Ctrl+Shift+Z brought it back. ✅

### Trace
1. Key press → `App.tsx:5264`, `onKeyDown` calls `this.actionManager.handleKeyDown(event)`
2. `actions/manager.tsx:92` `handleKeyDown()` loops over **every** registered action and asks each
   one's `keyTest()`. If exactly one matches, it runs `action.perform()` (line 147).
3. `actions/actionHistory.tsx:85`, undo's `keyTest` matches Ctrl/Cmd+Z without Shift.
   Redo (line 128) matches Ctrl+Shift+Z **or** Ctrl+Y.
4. `perform()` → `executeHistoryAction()` (`actionHistory.tsx:28`). It **refuses to undo
   mid-gesture** (while dragging, resizing, typing or drawing) → then calls `history.undo()`.
5. `packages/history/src/history.ts:140`, `undo()` pops a delta off `undoStack`, applies it
   in reverse, and pushes it onto `redoStack`.
6. The result goes back through `App.syncActionResult` (`App.tsx:3094`), which replaces the
   scene's elements and sets React state → re-render.

### How things get *into* the undo stack (the other half)
- Every action result carries a **`captureUpdate`** flag (`packages/history/src/captureUpdate.ts`):
  - `IMMEDIATELY`: undoable right away (most user edits)
  - `EVENTUALLY`: folded into the next undoable change
  - `NEVER`: never undoable (remote collab updates, scene loading, and undo/redo itself)
- `syncActionResult` passes that flag to `store.scheduleAction()` (`App.tsx:3099`).
- After each render, `componentDidUpdate` calls `this.store.commit()` (`App.tsx:4469`).
  The Store diffs old vs new and emits a "durable increment".
- `App.tsx:3827` subscribes: `store.onDurableIncrementEmitter.on(inc => history.record(inc.delta))`.

### How the pieces connect
- **Calls:** `App` → `ActionManager` → undo `Action` → `History`.
- **Shared state:** `History` is created in the `App` constructor and **injected** into the
  undo/redo actions (`createUndoAction(this.history)`, `App.tsx:867`).
- **Event subscription:** `Store` → `History` via an emitter (publish/subscribe), not a direct call.
- **UI:** the undo button (`PanelComponent`) subscribes to `history.onHistoryChangedEmitter`
  so it greys out when the stack is empty.

```
keydown → App.onKeyDown → ActionManager.handleKeyDown → undo.keyTest ✓
        → undo.perform → History.undo (pop undoStack → push redoStack)
        → App.syncActionResult → scene.replaceAllElements + setState → render

any edit → syncActionResult(captureUpdate) → store.scheduleAction
         → componentDidUpdate → store.commit → emitter → History.record (push undoStack)
```

---

## Behavior 2: Alt + drag to duplicate (how we copied stickies on our charter board)

**Tested in app:** selected a sticky, held Alt and dragged. A copy appeared and the original stayed put. ✅

### Trace
1. Pointer move during a drag → `App.tsx` `onPointerMoveFromPointerDownHandler` (line 8988).
   It hands off to `this.selectionTool.handleSelectionDragOnPointerMove(...)`.
2. `components/App.selectionTool.ts:747` moves the selected elements with `dragSelectedElements()`.
3. `App.selectionTool.ts:1012`: `if (event.altKey && !pointerDownState.hit.hasBeenDuplicated)`
   → calls `this.app.duplicate.duplicateDraggedSelection(...)`.
4. `components/App.duplicate.ts:368`, `duplicateDraggedSelection()`:
   - sets `hasBeenDuplicated = true`, so it only duplicates **once** per drag
   - calls `duplicateElements({ type: "in-place", ... })` from `packages/element/src/duplicate.ts:133`
   - each copy gets a new `id` and a new random `seed` (`duplicate.ts:100`). The seed is why
     the hand-drawn wobble looks different on the copy.
   - **trick:** the *copies* stay where the originals were and the **originals** keep moving
     with the mouse. Then it swaps the selection to the copies (`App.duplicate.ts:505`).
   - `scene.replaceAllElements(...)` (line 513) puts everything into the scene.

### How the pieces connect
- **Calls / delegation:** `App` delegates to helper classes (`AppSelectionTool`, `AppDuplicate`).
  Each helper gets a reference back to the app (`this.app`) and reads or writes `app.state` and `app.scene`.
- **Shared mutable state:** `pointerDownState` is one object created at pointer-down and passed to
  every handler during the drag. Flags like `hasBeenDuplicated` live on it.
- **Different from Behavior 1:** this is **not** an Action. It's direct pointer-event code. It still
  ends up undoable, because it changes the scene and the Store picks that up on commit.

---

## Behavior 3: Changing a sticky's background color (left properties panel)

**Tested in app:** selected a sticky and clicked pink → it turned pink (`#fcc2d7`). Ctrl+Z → back to yellow. ✅

### Trace
1. The panel: `components/Actions.tsx:177` renders `renderAction("changeBackgroundColor")`.
2. `actions/manager.tsx:182`, `renderAction()` finds the action and renders its
   `PanelComponent`, **passing props down**: `elements`, `appState`, `app`, and an `updateData` callback.
3. `actions/actionProperties.tsx:451`: `actionChangeBackgroundColor.PanelComponent` renders a
   `<ColorPicker>` and wires `onChange={(color) => updateData({ color })}`.
4. Clicking a swatch → `updateData` → `manager.tsx` calls `action.perform(elements, appState, {color})`.
5. `perform()` maps over selected elements and makes **new** element objects with
   `newElementWith(el, { backgroundColor })` (line 491). Returns `captureUpdate: IMMEDIATELY` (line 527).
6. → `App.syncActionResult` → scene updated → render. The `IMMEDIATELY` flag is why one Ctrl+Z reverts it.

### Surprise discovery 🗒️
Excalidraw has a **native sticky note tool** (shortcut **N**, `"stickynote"` element type,
`packages/element/src/stickyNote.ts`). Sticky notes get **their own color palette** (yellow,
pink, green, blue, orange) via `actions/colorTargets.ts`. While you're editing a note's text,
the background picker colors the note itself.
→ For our team charter we built stickies from rectangles. The N tool would have been simpler.

### How the pieces connect
- **Passes data down:** `ActionManager.renderAction` → `PanelComponent` → `ColorPicker` (props).
- **Callback goes up:** `ColorPicker.onChange` → `updateData` → `ActionManager` → `action.perform`.
- **Immutable updates:** elements aren't edited in place. New copies replace them, which is
  what lets the Store diff old vs new for undo.

---

## Summary: the common pattern

All three behaviors funnel through the **same pipeline**:

```
user input (key / pointer / panel click)
   → logic (Action.perform  OR  App helper class)
   → new elements + appState
   → App.syncActionResult / scene.replaceAllElements + setState
   → React re-render + canvas redraw
   → componentDidUpdate → Store.commit → History.record  (if captureUpdate allows)
```

## Open questions to ask a mentor
1. In the `App` constructor, `this.history = new History(this.store)` appears **twice**
   (`App.tsx:851` and `App.tsx:864`). Is the first one needed, or left over from a refactor?
2. Why do undo/redo use `CaptureUpdateAction.NEVER`? (My guess: so undoing doesn't push
   itself onto the undo stack.)
3. `handleKeyDown` cancels if **two** actions match a shortcut. Is there a test that guards
   against shortcut collisions?
4. Why is Alt-drag duplication pointer code rather than an Action like "duplicate selection" (Ctrl+D)?

## Next steps
- [ ] Trace Ctrl+D (`actionDuplicateSelection.tsx`) and compare it to Alt-drag.
- [ ] Read the Store diffing in `packages/history/src/store.ts` / `delta.ts` more closely.
- [ ] Look at the tests (`actions/actionDuplicateSelection.test.tsx`, `tests/history.test.tsx`) to see how behaviors are verified.
