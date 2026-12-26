# Change it live

> Sample only. The answers are invented to show the format. The files come from https://github.com/bradtraversy/proshop_mern.

Date: 2026-12-26 | Level: fresher

## Change 1 (medium)
**Interviewer:** The client wants customers to cancel an order until it is delivered. Which files would you change, and why?

**Answer:** "I'd add a cancelled field in the order model, a new route and controller function, and a button on the order page."

**Interviewer:** What stops me from cancelling someone else's order?

**Answer:** "The user has to be logged in."

**Twist:** The order was already paid. What happens now?

**Answer:** "I'd have to refund it through PayPal, but I haven't done that before."

## Feedback

| | Files |
|---|---|
| Found | `backend/models/orderModel.js`, `backend/routes/orderRoutes.js`, `backend/controllers/orderController.js`, `frontend/src/screens/OrderScreen.js` |
| Missed | `frontend/src/actions/orderActions.js`, `frontend/src/reducers/orderReducers.js`, `frontend/src/constants/orderConstants.js` and `frontend/src/store.js`, because the button needs its own Redux action. `frontend/src/screens/OrderListScreen.js`, because the admin must see that an order is cancelled |
| Not needed | None |

- **Good:** the plan covered the database, the server and the screen, in a sensible order.
- **Biggest risk:** being logged in is not enough. The server must also check that the order belongs to that user.
- **Study next:** how an action travels through Redux, starting with `orderActions.js`.
