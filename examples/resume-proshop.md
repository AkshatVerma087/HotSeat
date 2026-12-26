# Resume check

> Sample only. The resume bullets are invented to show the format. The code details come from https://github.com/bradtraversy/proshop_mern.

Claims: 2 proven, 1 weak, 1 unsupported, 1 can't tell

| Your bullet | Verdict | Why |
|---|---|---|
| Built an online shop with React, Redux, Express and MongoDB | Proven | All four are used in the main order flow |
| Added role-based access for admins | Proven | Admin routes check login and admin rights (`orderRoutes.js:13,17`) |
| Integrated secure PayPal payments | Weak | The PayPal button works, but the server marks an order paid without asking PayPal (`orderController.js:61-68`) |
| Wrote unit tests for the backend | Unsupported | No test files were found |
| Used by 500+ customers | Can't tell | Code cannot show this. Bring analytics or remove it |

## Lines to change

- **Now:** Integrated secure PayPal payments
- **Better:** Integrated PayPal checkout, with order status tracking for customers and admins
- **Expect:** How does your server know that the payment went through?

- **Now:** Wrote unit tests for the backend
- **Better:** Remove this line, or write the tests first
- **Expect:** Which part did you test first, and why?

- **Now:** Used by 500+ customers
- **Better:** Used by `<number you can prove>` customers, or remove it
- **Expect:** How did you count them?

## Worth adding

- Product search with pages of results (`productController.js:14,22`)
- One review per customer, enforced on the server (`productController.js:119-123`)
