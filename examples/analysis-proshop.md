# Project analysis

> Sample made by following the `/hotseat-analyse` steps by hand on https://github.com/bradtraversy/proshop_mern.

Date: 2026-12-26 | Commit: 1d20b5b

## Summary
ProShop is an online shop where customers browse, review and buy products, and admins manage products, users and orders. It is built with React and Redux on an Express and MongoDB server.

## Main feature, step by step
1. `frontend/src/screens/PlaceOrderScreen.js:26` the browser calculates item, shipping, tax and total prices
2. `backend/routes/orderRoutes.js:13` the logged-in user's order reaches the server
3. `backend/controllers/orderController.js:28` the prices are saved as the browser sent them
4. `frontend/src/screens/OrderScreen.js:204` the PayPal button takes the payment
5. `backend/controllers/orderController.js:64` the order is marked as paid

## Claim check (main claims)
| Claim | Where it is made | Verdict | Evidence or what is missing |
|---|---|---|---|
| PayPal / credit card integration | README | Weak | The button is real, but the server marks an order paid without asking PayPal (`orderController.js:61-68`) |
| Full featured shopping cart | README | Weak | Adding and removing works, but no server code lowers `countInStock` after an order |
| Product reviews and ratings | README | Proven | Saves the review and blocks a second one (`productController.js:119-135`) |
| Product search | README | Proven | Name search (`productController.js:14`) |
| Top products carousel | README | Proven | Top 3 by rating (`productController.js:155`) |
| Mark orders as delivered | README | Proven | Admin-only route (`orderRoutes.js:17`) |

## Strong points
- Admin routes check both login and admin rights (`orderRoutes.js:13,17`)

## Weak points
- Any logged-in user with an order's ID can view it or mark it paid, because ownership is never checked (`orderRoutes.js:15-16`)
- The server trusts prices sent by the browser, so a buyer could change the total (`orderController.js:28-31`)
- The image upload route needs no login (`uploadRoutes.js:37`)
- No test files were found

## Focus areas
### Payments and orders
- Why it suits this project: it is the main feature and holds the biggest risks
- Files: `orderController.js`, `OrderScreen.js`
- Ask about: who decides the price, and how the server knows PayPal was really paid

### Security
- Why it suits this project: login, admin roles and uploads are all present
- Files: `authMiddleware.js`, `uploadRoutes.js`
- Ask about: order ownership, and who can upload files

### Architecture
- Why it suits this project: there is a clear split between routes, controllers, models and Redux
- Files: `server.js`, `store.js`
- Ask about: why Redux, and what would change with 100 times more products

## Ownership
Two git authors, and the README refers to a paid course. If a candidate shows this project, ask which parts they added themselves.

## Not checked
User screens, CSS, and remaining README features (pagination, profile, admin user and product screens, seeder) were not written up in this sample.
