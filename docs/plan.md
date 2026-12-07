# Plan

**Brand:** Still Coffee — a calm, minimalist fictional café.

## Customer goal and project scope

**Target audience:** Alex, the hypothetical college student who wants an affordable drink between classes.

**Goal:** Find a drink costing $6 or less, add it to the bag and complete a simulated checkout.

**Finish state:** A confirmation appears and the bag clears; in Version B, the completed demo order remains accessible after refresh.

**Scope:** Product browsing, category filtering, visible prices, bag management, simulated checkout, responsive navigation and demo order history (implemented in B). Real payments, accounts, delivery and personal information collection are outside scope. Comparable persistence in A requires team approval.

## Design comparison and visual direction

Version A uses the original short brand hero followed by the menu. Version B puts the menu, bag and order history before storytelling. Menu-first may reduce scrolling; brand-first may better introduce the café. These are hypotheses, not comparative results. Both retain the Modernist layout, dark espresso brown, cream text, readable typography, simple product cards, visible prices and honest demo messaging. The team launch decision is pending.

## Development tools and decisions

| Approach | Benefits | Limitations |
| --- | --- | --- |
| HTML, CSS and JavaScript | Simple static implementation, reusable code and GitHub Pages compatibility. | Interface updates and browser storage must be managed manually. |
| React | Reusable components and structured state management for larger applications. | Adds complexity for this small prototype. |

The existing HTML, CSS and JavaScript approach is retained for both versions. VitePress supports documentation and GitHub Pages hosts the original storefront. [Version A live storefront](https://rachr23.github.io/still-coffee/shop/index.html); [Version B source](https://github.com/rachr23/still-coffee/blob/derline/final-project/docs/public/shop/version-b.html) (local preview only, not published).

Version B uses version-specific localStorage keys to save bag quantities and completed demo orders. JavaScript reads saved values on load, updates the bag on changes and clears it at checkout while retaining order history. Storage is browser- and origin-local, may be unavailable or cleared, and is not a database. Version A does not currently implement persistence.

Derline independently reviewed the MDN Web Storage API documentation on December 7, 2026, to understand how information can be stored and retrieved for later use. This supports Version B's persistence implementation when browser storage is available.

Reference: [MDN — Using the Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API). AI-assisted and independent review by Derline: December 7, 2026.

## User stories

| User story | Steps | Expected result |
| --- | --- | --- |
| As a customer, I want to browse drinks by category so I can find an affordable drink. | Open menu, select Tea and review prices. | Only tea products appear with descriptions and prices. |
| As a customer, I want to manage my bag so I can review my order. | Add two vanilla lattes, remove one and refresh. | Total changes from $10 to $5; in B the remaining item and total persist when storage is available. |
| As a customer, I want to complete a simulated checkout so I can confirm my order. | Add an item, checkout and refresh. | Confirmation appears at checkout and bag clears; in B the completed order remains in history when storage is available. |
| As a mobile or keyboard user, I want to navigate without difficulty. | Inspect at 375 px; use Tab and Enter to reach filters, product buttons and bag controls. | Layout is readable, controls are reachable and focus is visible. |

These are expected results, not a claim that both versions have passed. Actual individual B checks and outstanding A checks are in [Build and checks](/checks).

## Accessibility and privacy

Test keyboard navigation, meaningful headings, visible focus and responsive layout. These practices follow [W3C — Accessibility Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles/) (AI-assisted and independent review by Derline: December 7, 2026). Derline's review supports improving keyboard navigation so customers can access product buttons, filters and bag controls without relying on a mouse. Individual keyboard checks do not establish full WCAG compliance.

No real payments, accounts, names or email addresses are collected. Demo order data is stored in the browser only.

## Measurement plan

**Metric:** Unassisted task completion rate (successful attempts divided by total attempts for each version).

**Task:** Find a drink costing $6 or less, add it to the bag and complete a simulated checkout without help.

**Tool:** Spreadsheet recording version, success/failure, completion time and difficulties. Use the same task and comparable functionality for both versions. No comparative results are claimed yet.

## Team responsibilities and peer feedback

Derline owns Version B development and has performed browser checks; Rachell is the proposed reviewer of B, subject to confirmation. Rachell owns the original A prototype; Derline is the proposed reviewer of A. Independent classmate task explanation and review are pending.


## AI-assisted decision review

| Decision | Review and outcome |
| --- | --- |
| Menu-first layout | Derline selected this approach before initial B development to prioritize product discovery. |
| Bag placement | Derline reviewed the initial B layout and requested placement directly after the menu. |
| Keyboard accessibility | Derline reported skipped product buttons; the implementation was revised and retested. |
| Order persistence | Derline reported missing bag items after refresh; storage was added and subsequent regression checks passed. |

AI assisted with recommendations, approved code changes and documentation. Derline directed revisions and conducted browser testing. This retrospective record does not establish that all AI review occurred before initial coding. Rachell's original concept and prototype remain credited to her.
