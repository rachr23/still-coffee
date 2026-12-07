# Plan

**Brand:** Still Coffee — a calm, minimalist fictional café.

**Target audience:** Visitors who want to find a drink or pastry and try an easy demo checkout.

**Design comparison:** A menu-first layout is faster for browsing; a story-first layout builds brand character but requires more scrolling. We chose a short hero followed by the menu.

**Visual direction:** Modernist layout, dark espresso brown, cream text, readable typography and simple product cards.

**Tools:** HTML, CSS and JavaScript for the interactive storefront, VitePress for documentation, GitHub Pages for static hosting. React components might be useful in a future, larger interface, but are unnecessary for this prototype.

| User story | Observable planned check |
| --- | --- |
| As a customer, I want to browse drinks by category so I can find my favorite. | Select Tea; only tea items appear. |
| As a customer, I want to add and remove items so I can manage an order. | Add two lattes, remove one, verify quantity and total. |
| As a customer, I want a simulated checkout so I can confirm a demo order. | Checkout with items; confirmation appears and bag clears. |
| As a mobile visitor, I want a readable menu so I can shop from my phone. | Check at 375 px and navigate with Tab and Enter. |

**Privacy:** No real payment processing, accounts or collection of customer information. **Measurement plan:** Ask classmates to locate and add a drink without help; record successes and blockers in a spreadsheet.

**Peer feedback and team decisions:** Pending actual reviewer input. We will record observations and revisions here.

## Version B development plan and decisions — December 7, 2026

The selected customer is Alex, a college student seeking a drink costing $6 or less. The finish state is a confirmed simulated order with an empty bag and a saved order record. Version A retains the short brand hero before the menu; Version B prioritizes the menu, bag and history before storytelling. Both use HTML, CSS and JavaScript; reusing the existing implementation avoids introducing a separate framework. VitePress and GitHub Pages remain the documentation and hosting tools.

| User story | Steps and expected result |
| --- | --- |
| Find an affordable drink | Select Tea, inspect prices and choose a drink at or below $6; only tea items appear under Tea. |
| Manage my bag | Add two vanilla lattes ($10), remove one ($5), refresh; the remaining latte and total persist in B. |
| Complete a demo order | Checkout with an item, refresh; confirmation is shown at checkout, bag remains empty and order history retains the order in B. |
| Use keyboard and phone | At phone width inspect layout; use Tab and Enter to reach product controls and remove items; focus remains visible. |

Version B saves bag quantities and completed demo orders in version-specific localStorage. No personal or payment information is collected. Storage is browser-local, not a server database. Version A is unchanged; comparable persistence in A requires team approval before final A/B testing.

Derline owns Version B development and has performed browser checks; Rachell is the proposed reviewer of B, subject to confirmation. Rachell owns the original A prototype; Derline is the proposed reviewer of A. Independent classmate task explanation and review are pending. Record uncoached task completion (success/failure) in a spreadsheet for both versions; do not claim comparative results before testing.
