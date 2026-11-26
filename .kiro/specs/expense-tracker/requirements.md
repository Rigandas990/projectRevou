# Requirements Document

## Introduction

A client-side expense tracker web application built with HTML, CSS, and Vanilla JavaScript. The application allows users to log personal expenses by name, amount, and category, view a running total balance, manage a scrollable transaction list with deletion support, and visualise spending distribution through an auto-updating pie chart. All data is persisted in the browser LocalStorage - no backend or server is required.

## Glossary

- **App**: The expense tracker web application running in the browser.
- **Transaction**: A single expense entry consisting of an item name, a monetary amount, and a category.
- **Transaction_List**: The scrollable UI component that displays all stored transactions.
- **Form**: The input form used to create a new transaction.
- **Balance_Display**: The UI component at the top of the page that shows the total of all transaction amounts.
- **Chart**: The pie chart component that visualises spending distribution by category.
- **Storage**: The browser LocalStorage API used to persist transaction data.
- **Category**: One of the three fixed expense classifications - Food, Transport, or Fun.
- **Validator**: The client-side logic that checks Form input before submission.

---

## Requirements

### Requirement 1: Transaction Input Form

**User Story:** As a user, I want to fill in an expense form with a name, amount, and category, so that I can record a new transaction quickly.

#### Acceptance Criteria

1. THE Form SHALL display an item name text field accepting up to 100 characters, a numeric amount field, and a Category dropdown containing exactly the options Food, Transport, and Fun.
2. WHEN the user submits the Form with all fields filled and an amount between 0.01 and 999999.99 inclusive, THE App SHALL add a new Transaction to the Transaction_List and persist it to Storage.
3. WHEN the user submits the Form with one or more empty fields, THE Validator SHALL display an inline error message indicating which fields are missing and SHALL NOT add a Transaction.
4. WHEN the user submits the Form with an amount that is not a number, is less than 0.01, or is greater than 999999.99, THE Validator SHALL display an error message and SHALL NOT add a Transaction.
5. WHEN a Transaction is successfully added, THE Form SHALL clear the item name and amount fields to empty and reset the Category dropdown to Food.

---

### Requirement 2: Transaction List

**User Story:** As a user, I want to see a scrollable list of all my recorded expenses, so that I can review what I have spent.

#### Acceptance Criteria

1. THE Transaction_List SHALL display every stored Transaction in reverse-chronological order (most recent first).
2. THE Transaction_List SHALL show the item name (truncated to a maximum of 50 characters), amount (formatted as a two-decimal currency value), category name, and date for each Transaction.
3. WHEN the number of Transactions exceeds the visible area of the Transaction_List, THE Transaction_List SHALL be scrollable without affecting the rest of the page layout.
4. WHEN the user clicks the delete control for a Transaction, THE App SHALL remove that Transaction from the Transaction_List and from Storage, and THE Transaction_List SHALL reflect the updated list without requiring a full page reload.
5. IF a delete operation fails, THEN THE App SHALL display an error message indicating the Transaction could not be deleted and leave the Transaction_List unchanged.
6. WHEN no Transactions exist, THE Transaction_List SHALL display an empty-state message indicating no expenses have been recorded.

---

### Requirement 3: Total Balance Display

**User Story:** As a user, I want to see my total spending at the top of the page, so that I always know how much I have spent in total.

#### Acceptance Criteria

1. THE Balance_Display SHALL show the sum of all Transaction amounts prefixed with a dollar sign and formatted as a non-negative numeric value with exactly two decimal places (e.g. 1234.56).
2. WHEN a Transaction is added, THE Balance_Display SHALL update to reflect the new total within 1 second without requiring a page reload.
3. WHEN a Transaction is deleted, THE Balance_Display SHALL update to reflect the reduced total within 1 second without requiring a page reload.
4. WHEN no Transactions exist, THE Balance_Display SHALL display a value of 0.00.
5. IF a Transaction amount is negative, THEN THE Balance_Display SHALL treat its absolute value as the contribution to the total spending sum.

---

### Requirement 4: Spending Distribution Chart

**User Story:** As a user, I want to see a pie chart of my spending by category, so that I can understand where my money is going.

#### Acceptance Criteria

1. THE Chart SHALL render as a pie chart with one segment per Category that has at least one Transaction with an amount greater than zero.
2. THE Chart SHALL calculate each segment size as the proportion of that Category total Transaction amount relative to the sum of all Transaction amounts, where all Transaction amounts are treated as positive values.
3. WHEN a Transaction is added or deleted, THE Chart SHALL update to reflect the new distribution within 1 second without requiring a page reload.
4. WHEN only one Category has Transactions, THE Chart SHALL render a single full-circle segment for that Category.
5. WHEN no Transactions exist, THE Chart SHALL display an empty state containing a message indicating that no spending data is available.
6. IF the sum of all Transaction amounts equals zero, THEN THE Chart SHALL display the empty state containing a message indicating that no spending data is available.

---

### Requirement 5: Data Persistence

**User Story:** As a user, I want my expenses to be saved between browser sessions, so that I do not lose my data when I close or refresh the page.

#### Acceptance Criteria

1. WHEN a Transaction is added, THE Storage SHALL write the updated Transaction collection to LocalStorage before the App confirms the addition to the user.
2. WHEN a Transaction is deleted, THE Storage SHALL write the updated Transaction collection to LocalStorage before the App confirms the deletion.
3. WHEN the App initialises, THE App SHALL read all previously stored Transactions from LocalStorage and populate the Transaction_List, Balance_Display, and Chart within 500 milliseconds before the user can interact with the Form.
4. IF LocalStorage is unavailable or returns a parse error on initialisation, THEN THE App SHALL initialise with an empty Transaction collection and display a warning message indicating that saved data could not be loaded.
5. IF a LocalStorage write operation fails during Transaction addition or deletion, THEN THE App SHALL cancel the operation, retain the previous Transaction collection state, and display an error message indicating that the change could not be saved.

---

### Requirement 6: Visual Design and Layout

**User Story:** As a user, I want a clean, readable interface with a clear visual hierarchy, so that the app is easy to understand without any setup.

#### Acceptance Criteria

1. THE App SHALL load from a single HTML file and reference exactly one CSS file and exactly one JavaScript file.
2. THE App SHALL render correctly in the latest stable versions of Chrome, Firefox, Edge, and Safari without polyfills or build steps.
3. THE App SHALL apply a typographic scale in which heading text is at least 1.5 times the size of body text, body text is at least 16 px, and all text-to-background color combinations meet a contrast ratio of at least 4.5 to 1.
4. WHEN the App renders on a viewport narrower than 600 px, THE App SHALL reflow its layout so that no content is clipped or requires horizontal scrolling, and all interactive elements have a tap target of at least 44 by 44 px.
5. WHEN the App is loaded on a connection of 10 Mbps or faster, THE App SHALL complete its initial render and have all event listeners attached within 2 seconds, with no loading spinner or placeholder visible after that threshold.
