# Implementation Plan: Expense Tracker

## Overview

Build a pure client-side expense tracker as three files (`index.html`, `css/styles.css`, `js/app.js`). Implementation follows the design's central-state + single `render()` pass architecture. Tasks are ordered so each step produces working, integrated code — no orphaned modules.

## Tasks

- [ ] 1. Scaffold project files and HTML structure
  - Create `index.html` with semantic markup: `#expense-form`, `#balance-display`, `#spending-chart` canvas, `#transaction-list`, and `#error-banner`
  - Add a `<script>` tag loading Chart.js v4 UMD from CDN before `js/app.js`
  - Create `css/styles.css` with baseline reset, typographic scale (heading ≥ 1.5× body, body ≥ 16 px, contrast ≥ 4.5:1), four-region layout, and a `@media (max-width: 600px)` responsive reflow with tap targets ≥ 44 × 44 px
  - Create `js/app.js` as an empty IIFE stub
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 2. Implement the State module
  - [ ] 2.1 Write the `state` object inside `app.js`
    - Implement `state.load(txList)`, `state.add(tx)`, `state.delete(id)`, `state.rollback()`, and `state.getAll()` per the design spec
    - `add` and `delete` must record a `_rollbackSnapshot` before mutating
    - `getAll` must return a shallow copy, not the internal reference
    - _Requirements: 2.4, 5.1, 5.2, 5.5_

  - [ ]* 2.2 Write property test for State — P2 (invalid input leaves list unchanged)
    - **Property 2: Invalid form input leaves the transaction list unchanged**
    - **Validates: Requirements 1.3, 1.4**

  - [ ]* 2.3 Write property test for State — P5 (delete removes from list)
    - **Property 5: Deleting a transaction removes it from the list**
    - **Validates: Requirements 2.4**

  - [ ]* 2.4 Write property test for State — P8 (storage write failure triggers rollback)
    - **Property 8: Storage write failure triggers rollback to previous state**
    - **Validates: Requirements 5.5**

- [ ] 3. Implement the Storage module
  - [ ] 3.1 Write the `storage` object inside `app.js`
    - Implement `storage.load()`: reads key `"expense-tracker-transactions"` from `localStorage`, JSON-parses it, returns `{ ok: true, data: [...] }` on success or `{ ok: false, data: [] }` on missing key or parse error
    - Implement `storage.save(txList)`: JSON-serialises and writes the list; returns `{ ok: false }` if `setItem` throws (quota exceeded etc.)
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ]* 3.2 Write property test for Storage — P3 (round-trip fidelity)
    - **Property 3: Transaction persistence round-trip**
    - **Validates: Requirements 5.1, 5.2, 5.3**

- [ ] 4. Implement the Validator module
  - [ ] 4.1 Write the `validator` object inside `app.js`
    - Implement `validator.validate(formData)` returning `{ valid, errors: { name?, amount?, category? } }`
    - `name`: trim, non-empty, max 100 characters
    - `amount`: parseable as finite number, range [0.01, 999999.99] inclusive
    - `category`: one of `"Food"`, `"Transport"`, `"Fun"`
    - _Requirements: 1.1, 1.3, 1.4_

  - [ ]* 4.2 Write property test for Validator — P7 (whitespace-only names rejected)
    - **Property 7: Whitespace-only names are rejected**
    - **Validates: Requirements 1.3**

  - [ ]* 4.3 Write unit tests for Validator boundary values
    - Cover: empty name, amount = 0, amount = 0.01, amount = 999999.99, amount = 1000000, non-numeric string, missing category
    - _Requirements: 1.3, 1.4_

- [ ] 5. Checkpoint — verify pure-logic modules before DOM work
  - Ensure all tests pass for State, Storage, and Validator; ask the user if questions arise.

- [ ] 6. Implement ID generation utility
  - [ ] 6.1 Write `generateId()` inside `app.js`
    - Use `crypto.randomUUID()` when available; fall back to `Date.now().toString() + Math.random().toString(36).slice(2)`
    - _Requirements: 5.1_

- [ ] 7. Implement render functions
  - [ ] 7.1 Write `renderBalance()`
    - Read `state.getAll()`, sum `Math.abs(tx.amount)` for all transactions, format as `$X.XX`, write to `#balance-display`
    - Display `$0.00` when the list is empty
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ]* 7.2 Write property test for balance — P4 (balance equals sum of absolute amounts)
    - **Property 4: Balance equals sum of absolute amounts**
    - **Validates: Requirements 3.1, 3.4, 3.5**

  - [ ] 7.3 Write `renderList()`
    - Sort transactions by `createdAt` descending
    - For each transaction render an `<li>` with: item name (truncated to 50 chars), amount formatted as `$X.XX`, category badge, date as `YYYY-MM-DD`, and a delete `<button data-id="...">` 
    - When empty, render `<li class="empty-state">` with no-expenses message
    - _Requirements: 2.1, 2.2, 2.3, 2.6_

  - [ ] 7.4 Write `renderChart()`
    - Sum `Math.abs(tx.amount)` per category; if total is zero or list is empty, hide canvas and show text empty-state; otherwise create/destroy a Chart.js v4 pie chart on `#spending-chart`
    - If Chart.js fails to load from CDN, show "Chart could not be loaded." without breaking other features
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 7.5 Write property test for chart — P6 (segment proportions match category totals)
    - **Property 6: Chart segment proportions match category totals**
    - **Validates: Requirements 4.1, 4.2, 4.4**

  - [ ] 7.6 Write `renderForm()`
    - After a successful submission, clear name and amount fields to `""` and reset category dropdown to `"Food"`
    - Inject inline error messages adjacent to the relevant `<input>`/`<select>`; clear errors on the next successful submission
    - _Requirements: 1.1, 1.3, 1.4, 1.5_

  - [ ] 7.7 Write the top-level `render()` function
    - Call `renderBalance()`, `renderList()`, `renderChart()`, and `renderForm()` in sequence
    - _Requirements: 3.2, 3.3, 4.3_

- [ ] 8. Wire up event listeners and app initialisation
  - [ ] 8.1 Implement `DOMContentLoaded` handler
    - Call `storage.load()`; on `ok: false` show persistent `#error-banner` warning that saved data could not be loaded, then initialise with empty list
    - Load transactions into `state`, then call `render()`
    - _Requirements: 5.3, 5.4_

  - [ ] 8.2 Wire the form submit event on `#expense-form`
    - `preventDefault`, run `validator.validate()`, show inline errors on failure
    - On success: build a Transaction object using `generateId()` and `Date.now()`, call `state.add(tx)`, call `storage.save()`; on save failure call `state.rollback()` and show `#error-banner`; on save success call `render()`
    - _Requirements: 1.2, 1.3, 1.4, 1.5, 5.1, 5.5_

  - [ ]* 8.3 Write property test for form add — P1 (successful submission grows list by one)
    - **Property 1: Successful form submission grows the transaction list by exactly one**
    - **Validates: Requirements 1.2**

  - [ ] 8.4 Wire the delegated delete click event on `#transaction-list`
    - Match `event.target` against `[data-id]`; call `state.delete(id)`, call `storage.save()`; on save failure call `state.rollback()` and show `#error-banner`; on save success call `render()`
    - `#error-banner` auto-dismisses after 5 seconds or on the next successful operation
    - _Requirements: 2.4, 2.5, 5.2, 5.5_

- [ ] 9. Final checkpoint — full integration
  - Ensure all tests pass; manually verify add, delete, reload persistence, responsive reflow at 400 px; ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests use **fast-check** running inside **Vitest** with a minimum of 100 iterations each
- Unit tests use **Vitest** (or Jest); pure modules (State, Storage, Validator, balance/chart calculations) need no DOM
- Each property task references its design-document property number and the requirements clause it validates
- Checkpoints ensure incremental validation before DOM-dependent work begins
- The `#error-banner` pattern covers all runtime failure scenarios: storage unavailable at init, write failure on add, write failure on delete

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "3.1", "4.1", "6.1"] },
    { "id": 2, "tasks": ["2.2", "2.3", "2.4", "3.2", "4.2", "4.3"] },
    { "id": 3, "tasks": ["7.1", "7.3", "7.4", "7.6"] },
    { "id": 4, "tasks": ["7.2", "7.5", "7.7"] },
    { "id": 5, "tasks": ["8.1", "8.2", "8.4"] },
    { "id": 6, "tasks": ["8.3"] }
  ]
}
```
