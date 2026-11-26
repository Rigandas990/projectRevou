# Design Document

## Overview

The expense tracker is a pure client-side single-page application delivered as three files: `index.html`, `css/styles.css`, and `js/app.js`. There is no build step, no framework, and no server. All state lives in the browser's memory during a session and is persisted to `localStorage` between sessions.

The application has four visible regions — a transaction input form, a running total balance display, a pie chart showing spending by category, and a scrollable transaction list — that all stay synchronised through a central state object. When state changes (add or delete), a single `render()` pass updates every region and flushes the updated collection to `localStorage`.

Chart.js v4 (UMD build, loaded from CDN) draws the pie chart on a `<canvas>` element. No other third-party library is used.

---

## Architecture

### High-Level Approach

A single JS module (`app.js`) owns the application lifecycle:

1. On `DOMContentLoaded`, load persisted transactions from `localStorage`, then run the first `render()`.
2. User actions (form submit, delete click) mutate the in-memory `state.transactions` array, persist it, then call `render()`.
3. `render()` delegates to four pure view functions — one per UI region — each of which reads `state` and writes to the DOM.

There is no virtual DOM and no reactive framework. Direct DOM manipulation is acceptable because the dataset is small (bounded by the user's own expense history) and render calls are triggered by explicit user actions, not continuous data streams.

```mermaid
flowchart TD
    DOMReady["DOMContentLoaded"] --> LoadStorage["storage.load()"]
    LoadStorage -->|ok| Render["render()"]
    LoadStorage -->|error| WarnBanner["showStorageWarning() → render()"]

    Render --> RenderForm["renderForm()"]
    Render --> RenderBalance["renderBalance()"]
    Render --> RenderChart["renderChart()"]
    Render --> RenderList["renderList()"]

    UserAdd["Form submit"] --> Validate["validator.validate()"]
    Validate -->|valid| AddTx["state.add(tx)"]
    Validate -->|invalid| InlineError["show inline errors"]
    AddTx --> Persist["storage.save()"]
    Persist -->|ok| Render
    Persist -->|error| Rollback["state.rollback() → show error"]

    UserDelete["Delete click"] --> DeleteTx["state.delete(id)"]
    DeleteTx --> Persist2["storage.save()"]
    Persist2 -->|ok| Render
    Persist2 -->|error| Rollback2["state.rollback() → show error"]
```

### File Structure

```
index.html          Single HTML entry point; loads CSS and JS
css/
  styles.css        All styling; includes responsive breakpoint at 600 px
js/
  app.js            All application logic (state, storage, validation, rendering)
```

---

## Components and Interfaces

### 1. State Module

Owns the canonical in-memory list of transactions. Exposes:

| Function | Signature | Description |
|---|---|---|
| `state.load(txList)` | `(Transaction[]) → void` | Replaces current list with a loaded set. |
| `state.add(tx)` | `(Transaction) → void` | Appends a new transaction; records a rollback snapshot. |
| `state.delete(id)` | `(string) → void` | Removes transaction by ID; records a rollback snapshot. |
| `state.rollback()` | `() → void` | Restores list to the snapshot taken before the last mutation. |
| `state.getAll()` | `() → Transaction[]` | Returns a shallow copy of the current list. |

### 2. Storage Module

Wraps `localStorage`. All calls are synchronous (as required by the `localStorage` API).

| Function | Signature | Description |
|---|---|---|
| `storage.load()` | `() → { ok: boolean, data: Transaction[] }` | Reads and JSON-parses the stored list. Returns `ok: false` on parse error or missing key. |
| `storage.save(txList)` | `(Transaction[]) → { ok: boolean }` | JSON-serialises and writes the list. Returns `ok: false` if the write throws (e.g., quota exceeded). |

### 3. Validator Module

| Function | Signature | Description |
|---|---|---|
| `validator.validate(formData)` | `(FormData) → ValidationResult` | Returns `{ valid: boolean, errors: { name?: string, amount?: string, category?: string } }`. |

Validation rules:
- `name`: non-empty string, stripped of leading/trailing whitespace, max 100 characters.
- `amount`: parseable as a finite number, in range [0.01, 999999.99] inclusive.
- `category`: one of the three permitted enum values (`Food`, `Transport`, `Fun`).

### 4. Renderer — `renderForm()`

Resets the form fields to their default state (name = `""`, amount = `""`, category = `"Food"`) after a successful submission. Inline error messages are injected adjacent to the relevant `<input>` or `<select>` and cleared on the next successful submission.

### 5. Renderer — `renderBalance()`

Reads `state.getAll()`, sums absolute values of all amounts, formats to two decimal places prefixed with `$`, and sets the text content of `#balance-display`.

### 6. Renderer — `renderList()`

Sorts transactions by `createdAt` descending. For each transaction, writes an `<li>` with:
- Item name (truncated to 50 chars with CSS `text-overflow: ellipsis` or JS slice)
- Amount formatted as `$X.XX`
- Category badge
- Date formatted as `YYYY-MM-DD`
- A delete `<button>` carrying `data-id` attribute

When the list is empty, renders a single `<li class="empty-state">` with the no-expenses message.

### 7. Renderer — `renderChart()`

Uses Chart.js v4. The module holds a reference to the single `Chart` instance; on each render call it calls `chart.destroy()` if an instance already exists, then creates a new `Chart` on `#spending-chart` canvas.

Category totals are computed by summing absolute amounts per category. If the total is zero or no transactions exist, the canvas is hidden and a text empty-state element is shown instead.

### 8. Event Listeners

Registered once on `DOMContentLoaded`:
- `#expense-form` → `submit` → prevent default → validate → add → persist → render
- `#transaction-list` → `click` (delegated) → if `event.target` matches `[data-id]` → delete → persist → render

Event delegation on the list avoids re-binding listeners after every render.

---

## Data Models

### Transaction Object

```js
{
  id:          string,   // crypto.randomUUID() or Date.now().toString() fallback
  name:        string,   // 1–100 characters, trimmed
  amount:      number,   // positive float, 0.01–999999.99
  category:    "Food" | "Transport" | "Fun",
  createdAt:   number    // Unix timestamp ms (Date.now())
}
```

### Persisted Format

The `localStorage` key is `"expense-tracker-transactions"`. Value is a JSON array of Transaction objects:

```json
[
  {
    "id": "1718000000000",
    "name": "Coffee",
    "amount": 4.50,
    "category": "Food",
    "createdAt": 1718000000000
  }
]
```

### ValidationResult Object

```js
{
  valid:  boolean,
  errors: {
    name?:     string,  // human-readable error message
    amount?:   string,
    category?: string
  }
}
```

### State Snapshot (internal)

```js
{
  transactions:         Transaction[],  // current list
  _rollbackSnapshot:    Transaction[]   // copy before last write
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Successful form submission grows the transaction list by exactly one

*For any* transaction list and any valid form input (non-empty name ≤ 100 chars, amount in [0.01, 999999.99], valid category), submitting the form SHALL result in the transaction list length increasing by exactly one and the new transaction being present in both the in-memory list and `localStorage`.

**Validates: Requirements 1.2**

---

### Property 2: Invalid form input leaves the transaction list unchanged

*For any* transaction list and any form input that fails validation (empty or whitespace-only name, amount out of range, non-numeric amount, missing category), submitting the form SHALL leave the transaction list length and contents identical to their pre-submission state.

**Validates: Requirements 1.3, 1.4**

---

### Property 3: Transaction persistence round-trip

*For any* collection of transactions serialised to `localStorage`, reading and deserialising that value SHALL produce a collection structurally equal to the original (same IDs, names, amounts, categories, and timestamps in the same order).

**Validates: Requirements 5.1, 5.2, 5.3**

---

### Property 4: Balance equals sum of absolute amounts

*For any* collection of transactions (including those with negative amounts), the computed balance SHALL equal the sum of the absolute value of every transaction amount, formatted to exactly two decimal places and prefixed with `$`.

**Validates: Requirements 3.1, 3.4, 3.5**

---

### Property 5: Deleting a transaction removes it from the list and from storage

*For any* transaction list containing at least one transaction, deleting a transaction by its ID SHALL result in that transaction no longer appearing in the in-memory list and no longer present in the JSON-parsed `localStorage` value.

**Validates: Requirements 2.4, 5.2**

---

### Property 6: Chart segment proportions match category totals

*For any* collection of transactions spanning one or more categories with positive amounts, the proportional value assigned to each category's chart segment SHALL equal that category's total absolute amount divided by the sum of all absolute amounts (within floating-point tolerance).

**Validates: Requirements 4.1, 4.2, 4.4**

---

### Property 7: Whitespace-only names are rejected

*For any* string composed entirely of whitespace characters (spaces, tabs, newlines), submitting it as the item name SHALL cause the validator to return invalid, SHALL NOT add a transaction, and SHALL leave the list length unchanged.

**Validates: Requirements 1.3**

---

### Property 8: Storage write failure triggers rollback to previous state

*For any* transaction list state, if the `localStorage.setItem` call throws during an add or delete operation, the in-memory transaction list SHALL be restored to its exact state from before the operation was attempted, with no partial change persisted.

**Validates: Requirements 5.5**

---

## Error Handling

| Scenario | Behaviour |
|---|---|
| `localStorage` unavailable or parse error at init | Initialise with empty list; show persistent banner warning that saved data could not be loaded. |
| `localStorage` write fails during add | Roll back `state` to pre-add snapshot; show inline error; transaction does NOT appear in list. |
| `localStorage` write fails during delete | Roll back `state` to pre-delete snapshot; show inline error; transaction REMAINS in list. |
| Delete target ID not found | No-op; list unchanged; no error shown (defensive guard). |
| `crypto.randomUUID` unavailable | Fall back to `Date.now().toString() + Math.random().toString(36).slice(2)` for ID generation. |
| Chart.js fails to load (CDN down) | Chart canvas area shows a text message: "Chart could not be loaded." `localStorage` and list features continue normally. |

Error messages are displayed in a `#error-banner` element that auto-dismisses after 5 seconds or on the next successful operation.

---

## Testing Strategy

### Unit Tests (Vitest or Jest, no DOM required for pure modules)

Focus: Validator, Storage, State, and balance/chart calculation logic.

- Validator: concrete examples for each error path (empty name, amount = 0, amount = 1000000, non-numeric string, missing category); edge cases at boundary values (0.01, 999999.99).
- Storage: mock `localStorage`; verify round-trip fidelity; verify graceful return on `JSON.parse` failure; verify `ok: false` return when `setItem` throws.
- State: verify `add` appends, `delete` removes, `rollback` restores, `getAll` returns a copy not a reference.
- Balance calculation: specific examples including zero transactions, single transaction, negative-amount guard.
- Chart data computation: specific examples for single-category, multi-category, and zero-total cases.

### Property-Based Tests (fast-check, running in Vitest)

Each property test runs a **minimum of 100 iterations**. Tag format: `Feature: expense-tracker, Property {N}: {title}`.

| Property | fast-check Arbitraries | What is verified |
|---|---|---|
| P1 — Form add grows list by one | `fc.array(validTx)`, `fc.record({ name: fc.string(1,100), amount: fc.float({min:0.01, max:999999.99}), category: fc.oneof(...) })` | `list.length` increases by exactly 1; new item in localStorage |
| P2 — Invalid input leaves list unchanged | `fc.array(validTx)`, invalid inputs generated by out-of-range/empty arbitraries | `list` before and after are equal |
| P3 — Storage round-trip | `fc.array(txArbitrary)` | `JSON.parse(JSON.stringify(txList))` deep-equals original |
| P4 — Balance equals sum of absolutes | `fc.array(txArbitrary)` (empty allowed) | Computed balance matches `Math.abs` sum formatted to 2dp; `$0.00` for empty |
| P5 — Delete removes from list and storage | `fc.array(txArbitrary, {minLength:1})`, pick random index to delete | ID absent from list and from parsed `localStorage` value |
| P6 — Chart proportions correct | `fc.array(txArbitrary, {minLength:1})` spanning ≥ 1 category | Each segment proportion = category abs sum / total abs sum (within epsilon); single category = 1.0 |
| P7 — Whitespace name rejected | `fc.stringOf(fc.char().filter(c => /\s/.test(c)), {minLength:1})` | Validation returns `valid: false`; list length unchanged |
| P8 — Storage write failure triggers rollback | `fc.array(txArbitrary)`, mock `setItem` to throw | List equals pre-operation snapshot; no partial state persisted |

### Integration / Smoke Tests (Playwright)

- Load `index.html` in a real browser (Chromium); verify initial render completes and form is interactive within 2 seconds.
- Add a transaction end-to-end; verify it appears in the list, balance updates, chart updates.
- Delete a transaction; verify list and balance update.
- Reload the page; verify persisted transactions reappear.
- Resize viewport to 400 px; verify no horizontal scrollbar and tap targets ≥ 44 × 44 px.
- Verify correct render in Firefox and WebKit (Safari engine) via Playwright multi-browser run.
