# Usability Evaluation Report: Foodpanda Customer App

**Method:** Heuristic evaluation using Nielsen's 10 Usability Heuristics
**Flow evaluated:** Home screen, restaurant page, item details, cart
**Severity scale:** 1 = cosmetic, 2 = minor, 3 = major, 4 = critical
**Evidence:** Screenshots in the screenshots folder

## Findings

| ID | Problem | Where | Heuristic violated | Severity | Evidence | Proposed fix |
|---|---|---|---|---|---|---|
| P1 | The cart total (Rs.482.60) does not match the listed amounts (560 - 227 + 60 + 89 = Rs.482). The item price in the cart (Rs.560) also differs from the item screen (Rs.333). | Cart, item details | Visibility of system status | 4 | 04-item-details.jpg, 05-cart.jpg | Show one correct price on every screen and recalculate the total from the visible amounts. |
| P2 | The drink selected on the item screen is 7up, but the cart shows Mirinda. | Item details, cart | Consistency and standards | 3 | 04-item-details.jpg, 05-cart.jpg | Display the exact selections the user made in the cart. |
| P3 | The cart gives no clear way to change the quantity or remove an item. | Cart | User control and freedom | 3 | 05-cart.jpg | Add clear plus, minus and remove buttons. |
| P4 | The home screen has many colored tiles, cut-off text and icons without labels. | Home | Aesthetic and minimalist design; Recognition rather than recall | 3 | 02-home-screen.jpg | Reduce clutter, add labels to icons and keep text fully visible. |
| P5 | "Rs.0.00" is repeated beside every option, and the Add to cart button does not show the price. | Item details | Aesthetic and minimalist design | 2 | 04-item-details.jpg | Hide zero-price labels and show the total on the Add to cart button. |
| P6 | The same offer is called "Food Fast Deals" on one screen and "Food Fest Deals" on another. | Home, restaurant page | Consistency and standards | 2 | 02-home-screen.jpg, 03-restaurant-menu.jpg | Use one consistent name for each offer. |

## Summary

| Severity | Count |
|---|---|
| 4 (critical) | 1 |
| 3 (major) | 3 |
| 2 (minor) | 2 |
| Total | 6 |

The most serious problem is the price mismatch in the cart, because it directly affects trust at the moment of payment. Three further major problems concern consistency, user control and clutter.

## Conclusion
The evaluation shows that even a popular application has usability problems that can be found quickly with a heuristic review. The proposed fixes are applied in the improved wireframes (wireframes folder) and will be carried into the TastyBite design.
