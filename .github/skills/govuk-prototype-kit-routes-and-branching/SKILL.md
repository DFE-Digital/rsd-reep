---
name: govuk-prototype-kit-routes-and-branching
description: "Use when creating, changing or troubleshooting GOV.UK Prototype Kit server-side routes, GET and POST handlers, form actions, session-answer decisions, redirects or branching journeys."
---

# GOV.UK Prototype Kit routes and branching

Connect forms and server-side decisions using the [Create routes tutorial](https://prototype-kit.service.gov.uk/create-routes/), adapting to the installed project's routing conventions. Preserve automatic page rendering where custom handling is unnecessary.

## 1. Inspect the existing routing

- Identify the intended prototype and inspect its route files, router setup, imports, registration order, forms and destination views. The tutorial uses `app/routes.js`; verify the actual project structure.
- Reuse the existing router and module conventions. Do not introduce a second router setup or duplicate handlers for an existing method and path.
- Check route order and middleware before adding a handler so it is reachable and does not intercept unrelated pages.
- Keep straightforward pages on the Kit's automatic view rendering. Add routes for decisions or other server-side behaviour that actually requires them.
- For information-only questions, explain the request flow without changing files or dependencies.

## 2. Plan the branching journey

- Follow the [Branching journeys tutorial](https://prototype-kit.service.gov.uk/branching-journeys/) to distinguish separate-page journeys from conditional content. Branch when the journey or most page content differs; use conditional content for smaller variations within a page.
- Before coding, agree which answers lead to which questions or outcomes and where paths rejoin. Keep this mapping explicit and do not invent service rules.
- For a branch that ends the journey, provide agreed wording explaining the outcome and what the user can do next.
- Agree how answers collected on a previously visited branch should be handled if the user changes a branching answer. Decide whether those answers remain relevant in summaries or later decisions; do not silently delete them.

## 3. Connect the request

- Match a form's `method` and `action` to the handler's HTTP method and path. Use POST for answer submissions and do not put the form destination on the Continue button.
- Recognise that following a link or entering a URL sends GET, not POST. Do not test a POST-only decision route solely by opening it in a browser.
- Confirm each redirect destination has an existing view or route and resolves correctly from the project's URL structure.

## 4. Implement an agreed decision

- Read submitted answers using the project's Kit session conventions, commonly `request.session.data['answer-key']`. Keep the key consistent with the input name and answer displays.
- Compare actual stored answer values using the project's JavaScript conventions; do not assume display labels are the submitted values or use assignment in place of comparison.
- Define destinations for expected answers and agree handling for missing or unexpected input. Do not copy the tutorial's broad `else` as an automatic "No" or ineligible outcome.
- Keep rules explicit and reviewable. Do not invent service policy, eligibility criteria or blocking validation to fill a missing decision.
- Complete every intended request path exactly once with a response or redirect, returning from the handler where needed. Avoid falling through after sending a response, redirect loops and requests that never complete.

## 5. Verify the complete connection

- Use the intended prototype's verified startup URL, including its actual port.
- Test the form submission through the handler to each agreed destination, retaining the session between requests. A destination that renders independently does not prove the route works.
- Check expected answers and agreed missing or unexpected-answer behaviour. Confirm existing routes and the normal journey still work.
- Follow each branch to its outcome or rejoin point. Return to change a branching answer and confirm the newly relevant path is followed, with previously collected answers handled as agreed in summaries and later decisions.
- Use the narrowest existing project checks and browser checks available. Report changed forms and routes, tested outcomes and anything that could not be verified.
