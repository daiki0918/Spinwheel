# Three Wheel Tabs Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (native implementation) to implement this plan task-by-task.

**Goal:** Add Numbers, Minor, and Major raffle tabs to the existing single-file wheel.

**Architecture:** Keep the existing shared canvas wheel and make its entries tab-dependent. Numbers has 150 numbers; Minor tracks remaining names; Major derives available names by excluding names already won in Minor.

**Tech Stack:** Vanilla HTML, CSS, JavaScript, Canvas, native buttons and dialog.

**Spec:** `docs/superpowers/specs/2026-12-15-three-wheel-tabs-design.md`

## Global Constraints

- Preserve existing animation, sound, confetti, result dialog, and reset behavior.
- Use an example name list in `index.html`.
- Minor winners are automatically excluded from Major.

## Review Focus

- Switching tabs while idle must render the correct entries.
- Major must exclude every name already won in Minor.
- Reset must restore 150 numbers and the full example name list.
- A winner must be removed from the correct tab only after the result dialog closes.
- Empty lists must disable spinning without breaking the shared renderer.

### Task 1: Add shared tab state and accessible tab UI

**Files:**
- Modify: `index.html`

- [ ] Add a native button tablist with Numbers, Minor, and Major buttons, plus three panels with initial HTML visibility state.
- [ ] Add CSS for a horizontally scrollable tab row and a non-color selected indicator.
- [ ] Add example names and state for active tab, 150 numbers, remaining Minor names, and Minor winners.
- [ ] Add `getActiveEntries()` and update the shared renderer/readout/status to use the active entries.
- [ ] Add tab click and keyboard handling using native buttons; switching tabs resets the wheel view safely when idle.

### Task 2: Connect winner removal and reset to tab rules

**Files:**
- Modify: `index.html`

- [ ] On result close, remove a winner from Minor when the removal toggle is enabled and record it in the Minor-won set.
- [ ] Make Major derive its entries from original names minus Minor winners.
- [ ] Preserve the number-tab removal behavior and make Reset restore all lists and the active tab state.
- [ ] Update result copy and accessible labels for number versus name winners.

### Task 3: Verify behavior

**Files:**
- No new files.

- [ ] Run the editor problem check on `index.html`.
- [ ] Open the file in a browser and verify all three tabs, 150-number status, example names, tab switching, and reset.
- [ ] Verify a Minor winner is absent from Major after the result dialog is continued.
