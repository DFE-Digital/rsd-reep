---
name: govuk-prototype-kit-error-states
description: "Use when designing GOV.UK Prototype Kit error-state pages, validation error messages, error summaries, inline field errors or recovery paths for user research, or deciding between simulated error pages and actual form validation."
---

# GOV.UK Prototype Kit error states

Design recoverable error experiences without unnecessarily blocking prototype click-throughs. Follow the [Kit error-message tutorial](https://prototype-kit.service.gov.uk/validation/) and current GOV.UK Design System guidance for [error summaries](https://design-system.service.gov.uk/components/error-summary/) and [error messages](https://design-system.service.gov.uk/components/error-message/), checking compatibility with installed components.

## 1. Agree the error scenario

- Inspect the intended prototype, question page, input names and IDs, routes and stored-answer conventions.
- For research demonstrations, prefer a separate error-state page based on the existing question page. Do not overwrite it or add blocking validation by default.
- Agree which error to demonstrate, its wording, how researchers enter the error state and how users recover. Do not invent validation rules, eligibility criteria or service policy.
- If actual validation is requested, agree its triggers and recovery behaviour before implementation. Distinguish a simulated page from validation that checks a submission; do not claim a static error page validates data.
- For information-only questions, explain the approach without creating pages or changing dependencies.

## 2. Build the error state

- Preserve the question page's layout, labels, hints, input names and form behaviour unless the agreed scenario requires a change. Give a separate error page a clear route and a deliberate research entry point without diverting the normal journey unexpectedly.
- Use `govukErrorSummary` alongside the affected component's supported `errorMessage` option, rather than hand-building error markup.
- Use the same actionable message in the summary and inline error. Explain what the user needs to enter or correct, not just that the answer is invalid.
- Link each summary entry to the actual input ID, following component-specific guidance for grouped controls. Do not copy the tutorial's placeholder `href: "#"`. Ensure every target exists and IDs are unique.
- Follow current Design System guidance for error-page titles, summary placement and focus behaviour. Preserve component initialisation and accessible associations between inputs, hints and error messages.
- Repopulate previously entered answers using the same session-data keys and component options as the original page. Keep displayed input escaped, and use only agreed fictional data for deliberately seeded error scenarios.

## 3. Provide a recovery path

- Keep a working form submission or agreed recovery route so users can correct the answer and continue. A simulated error page must not trap users in a permanent error loop.
- For actual validation, preserve entered answers on failure and remove the error state when the agreed checks pass.
- Do not add browser-native validation or other blocking behaviour merely to reproduce the visual error state.

## 4. Verify and report

- Check the error page and the normal journey. Verify matching summary and inline messages, working summary links, keyboard and focus behaviour, and retained input.
- Follow the recovery path, correct the answer and confirm successful continuation without stale errors. For actual validation, test both failing and passing submissions.
- Use the narrowest existing project checks and browser checks available. Report how to enter the error scenario, whether it is simulated or validated, what was checked and anything that could not be verified.
- Do not claim accessibility conformance or live-service validation from a rendered error page.
