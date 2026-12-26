# Interview report

> Sample only. The answers are invented to show the format. The code details come from https://github.com/bradtraversy/proshop_mern. A real interview would cover more topics.

Date: 2026-12-26 | Level: fresher | Role: full-stack developer | Style: product company | Focus: Architecture | partial

## Score: 52/100
13 out of 25, from 5 topics. You know how the parts connect. You struggle when asked what the server checks and why.

## Skills
| Skill | Rating | Proof from your answers |
|---|---|---|
| Understanding | Strong | "The order goes from the React screen to the orders route, then the controller saves it in MongoDB" |
| Reasoning | Needs work | "MongoDB is popular with Node" |
| Depth | Needs work | "I think PayPal handles that" |
| Ownership | Okay | "I followed a course, then added things" |
| Clarity | Okay | "The order goes from the React screen to the orders route", a clear order |

## Every topic
| # | Topic | Score | What worked | What was missing |
|---|---|---|---|---|
| 1 | Order flow | 4 | Correct path with the right layers | A failure case |
| 2 | Why MongoDB | 2 | Knew it fits with Node | A reason tied to this project's data |
| 3 | Payment check | 1 | Knew where the PayPal button is | The server never confirms the payment |
| 4 | Price calculation | 3 | Saw the risk after a follow-up | How to fix it on the server |
| 5 | Your own part | 3 | Honest about the course | Naming one decision that was yours |

## Your three weakest answers, improved
### Your server marks an order as paid. How does it know PayPal received the money?
- You said: "I think PayPal handles that"
- Problem: `orderController.js:61-68` marks the order paid using only what the browser sends.
- Stronger answer: "Right now it doesn't, and that is a real gap. The browser tells my server the payment worked, and the server trusts it. I would send the PayPal order ID to the server, ask PayPal whether it was paid and for how much, and only then mark the order as paid."

### Why MongoDB and not a relational database?
- You said: "MongoDB is popular with Node"
- Problem: popularity is not a reason tied to the project.
- Stronger answer: "An order keeps its own copy of the item names and prices, so I can save and read it as one document. The downside is that orders, users and products are related, and a relational database would enforce those links for me. For this size, MongoDB was simpler."

### Which part did you build yourself?
- You said: "I followed a course, then added things"
- Problem: honest, but no example.
- Stronger answer: "I built the base from a course. My own addition was `<feature>`. I chose `<approach>` because `<your reason>`."

## Wording to fix
| Now | Change to | Why |
|---|---|---|
| PayPal / credit card integration | PayPal checkout in the browser (server-side verification not added yet) | The server does not confirm payments |

## Practice plan
1. Read `backend/controllers/orderController.js` and explain aloud what each check does and does not do.
2. Add the PayPal check on the server, then update the README line.
3. Calculate prices on the server from the product records.
4. Prepare one decision that was yours, with the reason.

## Compared with last time
This is your first report.
