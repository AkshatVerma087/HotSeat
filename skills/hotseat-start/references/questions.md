# Question guide

These are the kinds of questions interviewers usually ask about a project. Use them as starting points and rewrite each one around the real code. Do not read them out as they are.

Each area lists what a weak answer sounds like. That is your signal to follow up.

## Opening
- Explain your project in about two minutes. What problem does it solve, and for whom?
- Weak: starts with the technology list, or never says who uses it.

## Architecture
- Walk me through what happens from the moment a user does <main action> until they see the result.
- What are the main parts, and why did you split them this way?
- Why is <this logic> in <this layer> and not in <the other one>?
- Which part would break first if many more people used it?
- What happens to the rest of the system if <database or outside service> goes down?
- If you added <realistic feature>, which files would change?
- Weak: names the parts but not how they talk to each other, or says "it is MVC" without showing where.

## Technology choices
- Why <technology> and not <common alternative>?
- What did it make harder?
- Weak: "it is popular", "I already knew it" with nothing more, or "the tutorial used it".

## Data design
- Why did you structure <model or table> this way?
- Which query runs most often, and how would you make it faster?
- What happens if two people update <record> at the same moment?
- Weak: lists the fields without explaining a relationship or a trade-off.

## Security
- What stops one user from seeing or changing another user's <record>?
- What happens if someone skips the screen and calls <endpoint> directly?
- How do you store passwords and secrets?
- Weak: "we use JWT" with no mention of what is checked, or trusts the frontend to block things.

## Errors and testing
- What does the user see when <step> fails halfway?
- How do you know <main feature> works after you change something?
- Weak: "I tested it manually" with no example of what was tested.

## Challenges and debugging
- What was the hardest bug, and how did you find the cause?
- Your history shows <change or rewrite>. What led to that?
- Weak: a vague story with no cause, or a problem that solved itself.

## Ownership
- Which part did you build yourself, and which decision was yours?
- What came from a tutorial, a template or an AI tool, and what did you change?
- Weak: "we" all the way through, or cannot explain code they say they wrote. Using a tutorial or AI is not weak. Being unable to explain it is.

## Claims
- Your README says <claim>. Show me how the project does that.
- How did you measure <number>?
- Weak: repeats the claim in other words.

## What if
- The client now wants <changed requirement>. What would you change first?
- Weak: "I would rewrite it", or jumps to a tool before saying what the problem is.

## Explaining it clearly
- Explain <main feature> to someone who does not code.
- Now explain the same thing to a senior engineer in one minute.
- Weak: both versions sound the same, or the order jumps around.

## Closing
- If you built it again, what would you do differently, and why?
- Weak: "nothing", or only visual changes.
