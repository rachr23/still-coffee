# Build and Checks

The initial prototype was produced with AI assistance and has menu filtering, bag totals, removal, and a simulated checkout implemented in JavaScript. No database or real payment service is included.

## To verify with real testing

- [ ] Open the deployed shop at desktop and phone widths, including 375 px.
- [ ] Navigate the menu and bag with Tab and Enter; verify visible focus.
- [ ] Filter by Tea and confirm that no coffee or pastry items appear.
- [ ] Add two lattes, remove one, check quantities and totals.
- [ ] Complete a simulated checkout; confirm bag clears without collecting payment information.
- [ ] Have a classmate explain a user story and retest after any revision.

Record actual test dates, device/browser and results here. The original Version A checklist above remains pending verification; Version B results are recorded separately below.

## Version B — individual development and browser checks

Date: December 7, 2026. Tester: Derline Cosmeus. Environment: local VitePress preview at localhost:5173; browser version and exact device/viewport were not recorded. Results are student-reported browser checks, not independent AI-run tests or outside classmate testing.

| Check | Reported result |
| --- | --- |
| Desktop appearance and mobile responsiveness | Pass |
| Navigation, buttons, product selection and filters | Pass |
| Bag quantities and price calculations | Pass |
| Keyboard navigation and visible focus on removal | Pass after refinements; initial test skipped most product buttons |
| Simulated checkout and completed order history after refresh | Pass |
| Bag persistence after refresh | Initially failed; passed after pulling latest commit and restarting preview |
| Remove final item and refresh | Pass; bag remains empty |
| Checkout and refresh | Pass; bag stays empty and completed order remains in history |

### Changes and evidence

- [Initial menu-first build](https://github.com/rachr23/still-coffee/commit/a4b39bbe7bdcca8d64a2ab20ecd0930d00be4a70).
- [Layout, keyboard focus and order history refinements](https://github.com/rachr23/still-coffee/commit/d43dc94e2592201905c04ac5b9b9ee69ba3f0625).
- [Shopping bag persistence correction](https://github.com/rachr23/still-coffee/commit/98c021fd03abc34137996a71277195cb9b331290).

Derline directed the design and refinements, tested the browser preview, reported failures and confirmed the final regression checks. AI assisted with code implementation, source review and documentation. Version B is individually approved for documentation, not selected as the team launch version. Version A and main remain unchanged.

### Remaining team requirements

- [x] Derline independently reviewed all seven research and technical sources on December 7, 2026; see [Research](/research).
- [ ] Confirm Rachell's independent source verification, seek additional relevant target customer evidence and complete peer feedback issue #1.
- [ ] Confirm owner/reviewer assignments and have a peer explain the task back.
- [ ] Obtain approval for any shared functionality needed for a fair comparison; test A and B with the same uncoached outside classmate task.
- [ ] Publish both versions only after approval, record actual comparative results and team launch decision.
- [ ] Test selected version with a real classmate, record a meaningful feedback-driven change and have the same reviewer retest.
- [ ] Record each member's build and review contributions and final setup/submission links.

Local setup: switch to `derline/final-project`, pull the branch, run `npm install` and `npm run docs:dev`, then open `/still-coffee/shop/version-b.html` on the local server. No live Version B publication is claimed.
