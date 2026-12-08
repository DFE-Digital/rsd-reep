---
name: govuk-prototype-kit-session-data
description: "Use when passing answers between GOV.UK Prototype Kit pages, formatting answers with built-in or custom Nunjucks filters, using date and time filters or date arithmetic, showing conditional content based on answers using Nunjucks if statements, repopulating checkboxes, displaying optional answers, setting default scenario data or query-parameter scenario links, using nested session values or non-persisted inputs, or clearing data between research sessions."
---

# GOV.UK Prototype Kit session data

Use the Kit's session-data facilities to build realistic, repeatable journeys with fictional data. Follow the [Pass data from page to page tutorial](https://prototype-kit.service.gov.uk/pass-data/) and [Store data in session tutorial](https://prototype-kit.service.gov.uk/session/), checking behaviour against the installed project and component versions.

## 1. Inspect the data flow

- Identify the intended prototype and inspect its forms, routes, defaults and existing data conventions. Ask which prototype to use if the target is ambiguous.
- Keep input names, template lookups, repopulation and server-side access consistent. A flat input named `first-name` is available as `data['first-name']` in templates and `req.session.data['first-name']` in routes.
- For information-only questions, explain the relevant behaviour without creating a prototype or changing files or dependencies.
- Use fictional data for research scenarios. Do not invent policy, eligibility rules or real participant details.

## 2. Display and repopulate answers

- Check the installed component's macro options. Most inputs use `value`; checkboxes use `values` to restore multiple selections from session data.
- Display multiple checkbox answers as a readable list using a Nunjucks loop rather than rendering the collection as comma-separated text. Use agreed display labels when stored values are internal codes.
- Preserve the project's established handling for deselected checkboxes. Test reducing the selection and deselecting all options so old answers do not reappear; investigate the installed Kit's handling before adding custom logic.
- For unanswered optional questions, use agreed fallback text, such as `data['first-name'] or "First name not given"`. Apply it consistently in summaries and other answer displays.
- Do not use fallbacks to conceal missing required answers. Nunjucks `or` treats false-like values as absent; where zero or false is a valid answer, distinguish it from an unanswered value explicitly.
- Keep user answers escaped when displaying them; do not mark submitted text as safe HTML.

## 3. Add default research scenarios

- Inspect the project's defaults file, commonly `app/data/session-data-defaults.js`, and preserve its module format and existing values.
- Add agreed fictional defaults using the same data keys as the forms. Defaults can represent a returning user; subsequent submissions must replace them rather than being overwritten on every request.
- Verify how defaults take effect in the installed Kit, including after clearing data. Do not claim editing the defaults file immediately replaces an existing session.

## 4. Set or clear data through scenario links

- Use query parameters only for intentional research-scenario links. The tutorial uses `/start?first-name=Amina` to set a value and `/start?first-name` to clear it; multiple keys are separated by `&`.
- Encode parameter names and values correctly, and escape the resulting URL for its HTML context. Confirm the target page or route exists.
- Distinguish clearing named keys from resetting the whole session; a scenario link must not silently imply that unrelated answers are cleared.
- Never put sensitive information or real user data in URLs, which can appear in history, logs and shared links.
- Confirm scenario values can subsequently be changed through the forms and that cleared keys behave as intended with defaults.

## 5. Use nested and non-persisted inputs

- For grouped data, use a nested input name such as `claimant[first-name]`, read it as `data['claimant']['first-name']`, and access it in routes as `req.session.data['claimant']['first-name']`.
- For journeys involving multiple people, use distinct groups such as `claimant[...]` and `partner[...]` so their answers do not collide. Verify that editing one person's answers leaves the other person's answers unchanged.
- Preserve the nested input name when repopulating it. Do not copy the tutorial's inconsistent example that switches the name back to the flat `first-name` key.
- Handle a missing parent object when reading nested data on direct visits or after a reset, following the project's conventions.
- Inputs whose names start with `_` are excluded from the Kit's automatic storage. Use this convention only intentionally and explain that custom route handling is needed to use the submitted value.
- Exclusion from automatic session storage is not a security guarantee or permission to collect secrets.

## 6. Show conditional content

Follow the [conditional-content tutorial](https://prototype-kit.service.gov.uk/conditional-content/) when changing content within a page based on stored answers.

- Use conditional content when only part of a page differs. Prefer branching to separate pages when most content differs, following the project's route conventions.
- Compare actual stored answer values, not assumed display labels. Use Nunjucks `{% if %}`, `{% elseif %}`, `{% else %}` and `{% endif %}`, with `and` and `or` where needed, rather than JavaScript operators.
- Agree the content and conditions with the designer; do not invent eligibility rules. Define missing-answer behaviour explicitly so an `else` does not silently treat an unanswered question as a particular answer or outcome.
- Keep conditions simple and readable. Avoid deeply nested templates and repeated decision rules; follow existing helpers or route conventions when logic needs to be shared.
- Place complete optional content blocks inside their conditions so hidden variants do not leave empty containers, broken heading structures or orphaned labels and links.
- Explain that these conditions run when the page renders. They do not update a loaded page immediately and are distinct from JavaScript interactions or Design System conditional-reveal components.

## 7. Format answers with filters

Follow the [filters tutorial](https://prototype-kit.service.gov.uk/filters/) to change how answers appear without changing stored session values.

- Check [built-in Nunjucks filters](https://mozilla.github.io/nunjucks/templating.html#builtin-filters) and existing project helpers before adding custom JavaScript. Apply presentation filters in templates, for example `{{ data['name'] | upper }}`, rather than overwriting the original answer.
- Before registering a custom filter, inspect the existing filter file, commonly `app/filters.js`, and verify the installed Kit's registration API. Follow its module conventions and avoid duplicate names or unintentionally replacing built-in filters.
- Define behaviour for missing answers and expected input types. Do not assume every value supports string methods such as `.toUpperCase()`, silently coerce arbitrary objects or conceal missing required answers.
- Prefer template markup or Design System components for presentation rather than HTML-producing filters. Keep submitted answers escaped; do not concatenate raw user input into output marked as HTML.
- If HTML output is genuinely necessary, escape interpolated values using an established escaping helper and verify the installed API's HTML-output option. The tutorial uses `renderAsHTML` in prose but `renderAsHtml` in code; do not guess the spelling or use `safe` to bypass escaping.
- Keep filter chains readable and check their order, since each filter receives the previous filter's output.

## 8. Use date and time filters

Follow the [date-filters tutorial](https://prototype-kit.service.gov.uk/date-filters/) and the [X-GOVUK filter documentation](https://x-govuk.github.io/govuk-prototype-filters/get-started/), checking the installed version's supported inputs and options.

- Check whether `@x-govuk/govuk-prototype-filters` is installed and its filters are registered before using them. They are not built-in Nunjucks filters. If installation or an update is needed, follow the [plugins skill](../govuk-prototype-kit-plugins/SKILL.md), including compatibility checks and the user's agreement.
- Prefer documented filters such as `govukDate`, `govukTime`, `monthName`, `daysAgo`, `plural` and `duration` for readable dates, times, month names, elapsed-day wording and date arithmetic rather than duplicating their logic.
- Agree whether a research scenario needs dynamic dates or fixed fictional dates. `"today"` and `"now"` are evaluated when rendered; do not use them to imply a stable past event.
- When a submission or other event date must remain stable, capture and store it once at the agreed event using the project's route and session conventions. Do not recalculate it on every page visit; confirm behaviour after refresh, editing answers and resetting the scenario.
- Use date arithmetic only to illustrate agreed rules or deadlines. Do not infer eligibility policy from the tutorial's age example.
- Confirm accepted date formats and timezone behaviour where they affect the scenario. Define missing or invalid-date handling explicitly rather than silently substituting today's date or displaying an invalid calculation.

## 9. Verify persistence, formatting, conditional content and reset behaviour

- Test submission, later answer displays, returning through Change links, editing and refreshing relevant question pages.
- Include multiple checkbox selections, fewer selections, no selections, blank optional answers and valid false-like values where relevant.
- Test defaults, scenario links and nested-data updates where used, confirming that user changes persist under the intended keys.
- For conditional content, test every intended variant, relevant combinations of answers and unanswered states, including direct page visits. Return to change answers and confirm obsolete content disappears when the page renders again.
- For filters, check normal and missing inputs, relevant value types, special characters and chained-filter order. Confirm that user-supplied markup remains escaped and the original stored answer is unchanged.
- For date features, check missing, invalid and future dates, singular/plural wording, month/year transitions and leap days where relevant. Check timezone boundaries when they affect the scenario and confirm recorded event dates remain stable across later visits.
- Verify the Clear data link and explain what the installed Kit does afterwards, including whether defaults are restored. Confirm one research scenario does not retain unintended answers from the previous one.
- Explain research-session isolation: use Clear data or a fresh private-browsing session between participants. Private windows may share a session while open, so close all private windows before starting another participant's private session; opening another tab does not create an isolated session.
- Verify a fresh start using the chosen reset method: previous answers must be absent and only intended defaults should return. Report if browser-session isolation could not be checked.
- Use the narrowest existing project checks and browser checks available. Report changed files, scenario entry links, checks completed and anything that could not be verified; do not claim persistence or reset behaviour without testing it.
