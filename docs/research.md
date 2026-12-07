# Research — Still Coffee

**IS117 group project | November 30, 2026**

## Team and contributions

| Member | GitHub | Contribution |
| --- | --- | --- |
| Rachell Rivera | [rachr23](https://github.com/rachr23) | Initiated the coffee-shop concept, selected the brown minimalist direction and requested AI-assisted prototype and research development. Source review and testing by the student remain to be confirmed. |
| Derline Cosmeus | [starlynn73](https://github.com/starlynn73) | Independently reviewed all seven original and supplemental sources on December 7, 2026, evaluated their relevance and identified limitations. Selected the menu-first approach for Version B, directed AI-assisted development and refinements, and conducted browser testing and regression checks. |

## Three relevant sites

Sources accessed November 30, 2026. Observations concern the accessible page content, not measured usability.

| Source | Observation | Connection to Still Coffee |
| --- | --- | --- |
| [Blue Bottle Coffee](https://bluebottlecoffee.com/us/eng) | Seasonal brand messaging, product descriptions, prices and add-to-cart controls. | Related coffee retailer and café business; packaged coffee and merchandise differ from our prepared-drink focus. |
| [Gregorys Coffee ordering page](https://order.online/store/gregorys-coffee-gc22-531390) | Featured items, prices, cart, pickup/delivery and categories for coffee, matcha, tea and food. | Directly relevant to a café ordering interface. This location-specific page is powered by DoorDash. |
| [Peet's Coffee menu](https://wnam-cdn.menuweb.menu/storage/media/companies_menu_pdf/114775038/peets-coffee-san-jose-menu.pdf) | Groups drinks and baked goods under product headings and lists some prices. | Relevant to menu organization. This is a third-party PDF listing, not an official interactive ordering site; categories are sometimes inconsistent, so it is supporting evidence only. |

**Supplemental competitor evidence:** Peet's official [Food & Bakery page](https://faq.peets.com/hc/en-us/articles/53402602695572-Food-Bakery) discusses bakery freshness, availability and food offerings. This supports including pastries alongside beverages, but does not establish the effectiveness of product categories or navigation. The original third-party menu remains supporting evidence for organization. AI-assisted review and independent review by Derline: December 7, 2026.

## Two product presentation approaches

- **Menu-first:** Categories, descriptions, prices and ordering controls are immediately accessible. Useful for a visitor who knows what they want, but provides less space for brand storytelling.
- **Brand-first:** Introduces atmosphere and brand personality before products. Useful for discovery, but can add scrolling for returning customers.

**Design hypothesis:** The original short hero followed by a filterable menu is Version A. Derline selected Version B to place the menu and bag before the brand story. Both retain the same brand, products and prices. B may reduce scrolling to reach products; A may better introduce the brand. Neither advantage has been established by comparative testing, and the team launch decision is pending.

## Two possible customers

These are hypothetical personas, not interviewed or roleplayed customers.

| Attribute | Alex | Taylor |
| --- | --- | --- |
| Profile | College student, 20 | Working professional, 29 |
| Goal | Find a drink between classes | Discover a welcoming café |
| Assumed priority | Price and convenience | Product quality and atmosphere |
| Useful features | Visible prices, filters, quick ordering | Descriptions and brand story |

**Selected persona:** Alex. **Task:** Find a drink costing no more than $6, add it to the bag and complete a simulated checkout.

### Target customer research

Our selected customer is a college student who wants to find an affordable drink between classes. Affordability and convenience are customer assumptions rather than confirmed research findings.

Tam et al. (2017) was initially considered during AI-assisted research. After independently reviewing the article on December 7, 2026, Derline determined that it was not relevant to our selected target customer and should not be used as supporting evidence. The target customer remains unchanged; the assumptions will be evaluated through additional research and usability testing.

Reviewed but not accepted as supporting evidence: [Tam et al. (2017), PubMed record](https://pubmed.ncbi.nlm.nih.gov/28359366/) ([publisher article](https://www.sciencedirect.com/science/article/pii/S0899900716301277)).

## Observation → feature → assumption → test

| Observation | Prototype feature | Assumption | Planned test |
| --- | --- | --- | --- |
| Gregorys groups products by category. | Coffee, Tea and Pastries filters. | Categories help customers locate drinks. | Ask a visitor to find a tea within 15 seconds without help. |
| Blue Bottle gives descriptions and prices. | Product names, descriptions and visible prices. | Shoppers need price information to stay within budget. | Ask a visitor to choose a drink costing $6 or less. |
| Peet's listing separates types of food and drinks. | Organized menu cards and pastry category. | Grouping reduces confusion. | Ask a visitor to locate a pastry without help. |
| Gregorys provides ordering and a cart. | Bag, quantity removal, total and simulated checkout. | Customers want to review an order before confirming. | Add two drinks, remove one, verify total and complete demo checkout. |

These research assumption tests with outside participants are planned, not completed; individual Version B functional checks are recorded in Build and Checks. Record time, success, errors and feedback; do not collect personal or payment information.

## Brand Studio

- **Brand:** Still Coffee — Good coffee. Slow mornings.
- **Proposed archetype:** The Innocent; calm, warm and approachable.
- **Design movement:** Modernism; simplicity, clear hierarchy and functional organization.
- **Visual direction:** Warm minimalism, espresso brown (#2b1d17), dark brown panels (#392820), tan (#d9b48b), cream (#f5e8d5), serif headings and simple cards.
- **Honest persuasion:** Visible prices, informative descriptions and an inviting aesthetic. Avoid invented reviews, fake scarcity and misleading discounts. The site explicitly identifies checkout as a simulation.

The design direction reflects the student's requested brown minimalist interface. Archetype and customer hypotheses are AI-assisted proposals for team review.

## Peer feedback and decision

A peer must open a source, question an assumption and record feedback. Pending actual feedback, reviewer identity, team decision (implement/investigate/defer/decline), revision and verification. No peer review is claimed yet.

## AI verification

AI assisted in drafting personas, comparisons, feature ideas and research documentation. The original three sources were reviewed with AI assistance on November 30, 2026; supplemental sources were reviewed with AI assistance on December 7, 2026. Derline subsequently completed an independent review. No customer interviews or test results are invented. No audio or AI customer feature is included.

### Independent source verification — Derline Cosmeus

**Review date:** December 7, 2026

Derline personally reviewed all seven sources and assessed whether they supported the existing observations and design decisions.

| Source | Assessment | Review outcome |
| --- | --- | --- |
| [Blue Bottle Coffee](https://bluebottlecoffee.com/us/eng) | Fully supports | Accepted existing observations; detailed personal notes not supplied. |
| [Gregorys Coffee](https://order.online/store/gregorys-coffee-gc22-531390) | Fully supports | Accepted existing observations; detailed personal notes not supplied. |
| [Peet's Coffee menu PDF](https://wnam-cdn.menuweb.menu/storage/media/companies_menu_pdf/114775038/peets-coffee-san-jose-menu.pdf) | Fully supports | Accepted existing observations; detailed personal notes not supplied. |
| [Tam et al. (2017)](https://pubmed.ncbi.nlm.nih.gov/28359366/) | Does not support | Derline determined that the article was not relevant to the selected target customer. |
| [Peet's Food & Bakery](https://faq.peets.com/hc/en-us/articles/53402602695572-Food-Bakery) | Partially supports | Discusses bakery freshness, availability and food offerings; does not establish menu organization effectiveness. |
| [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API) | Fully supports | Explains storing information for later use, supporting bag persistence after refresh. |
| [W3C Accessibility Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles/) | Fully supports | Supports keyboard accessibility when navigating and interacting with the website. |

Claims were reconsidered based on source relevance and limitations. Five sources were accepted, one partially accepted and one rejected as supporting evidence. Rachell's independent verification, peer feedback and outstanding team decisions remain unconfirmed.

## Submission links

- [Shared Research record](https://rachr23.github.io/still-coffee/research)
- [Storefront](https://rachr23.github.io/still-coffee/shop/index.html)
- [Repository](https://github.com/rachr23/still-coffee)
- [Feedback issue](https://github.com/rachr23/still-coffee/issues/1) — awaiting actual peer review.

