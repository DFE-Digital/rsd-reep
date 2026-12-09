---
name: govuk-prototype-kit-assets
description: "Use when adding, changing or troubleshooting CSS, Sass, JavaScript, images, downloadable documents or other public assets in a GOV.UK Prototype Kit prototype, including asset URLs and page or layout script and stylesheet blocks."
---

# GOV.UK Prototype Kit assets

Add assets using the Kit's existing pipeline, preserving Design System behaviour and accessibility. Follow the [official asset tutorial](https://prototype-kit.service.gov.uk/adding-css-javascript-and-images/), checking paths and syntax against the installed project.

## 1. Inspect before editing

- Identify the intended prototype and inspect its existing asset folders, Sass and JavaScript entry points, page templates, layout inheritance and package scripts. Ask which prototype to use if the target is ambiguous.
- Prefer established Design System styles and components before adding custom CSS or interactions. Preserve existing project conventions and do not edit dependency files in `node_modules`.
- Verify actual layout paths and template extensions: the tutorial inconsistently uses `layout` and `layouts`. Do not copy either path blindly.
- Respect the User Journey Builder's restriction on changing GOV.UK publishing-template layouts or styling when working with that agent.

## 2. Use the asset pipeline

- The Kit processes files under `app/assets` and serves them under `/public`. Use served URLs in page markup, not filesystem paths.
- Use the existing folders where present: `app/assets/sass`, `app/assets/css`, `app/assets/javascripts`, `app/assets/images` and suitable subfolders such as `app/assets/downloads`.
- Treat these files as publicly served content. Do not include secrets, sensitive information or real user data in images, documents, scripts or other assets.

## 3. Add styles

- Use the existing Sass entry point, commonly `app/assets/sass/application.scss`, for custom styles. Scope selectors to the intended page or feature rather than broadly overriding GOV.UK classes.
- For larger stylesheets, follow the project's Sass partial and import conventions. The tutorial uses `_admin.scss` with `@import "admin";`; confirm the installed Sass setup supports the chosen syntax rather than changing the project's build approach.
- Put standalone CSS files under `app/assets/css` and reference `/public/css/<filename>.css` from the appropriate template's supported `stylesheets` block.
- Preserve inherited stylesheet inclusion with `{{ super() }}` where appropriate. Check the existing block and parent layout before adding another inclusion so files are not loaded twice.

## 4. Add JavaScript

- Inspect the existing `app/assets/javascripts/application.js` before extending it; preserve existing initialisation.
- Put additional scripts under `app/assets/javascripts` and reference `/public/javascripts/<filename>.js`.
- For a single-page interaction, use the page's supported `pageScripts` block. Use the shared layout's `scripts` block only for behaviour needed across its pages, retaining inherited scripts with `{{ super() }}` where appropriate.
- Do not duplicate existing script loads or component initialisation. Keep shared scripts safe on pages without the relevant elements.
- Preserve keyboard use, focus behaviour and accessible labels or announcements as appropriate to the interaction. Keep the underlying journey usable without JavaScript where appropriate, and identify any intentional JavaScript dependency rather than claiming a fallback exists.

## 5. Add images and downloads

- Put images under `app/assets/images` and use `/public/images/<filename>` in markup. Give informative images meaningful alternative text for their context; use `alt=""` for decorative images.
- Put documents and other downloads in an appropriate asset subfolder, such as `app/assets/downloads`, and link to `/public/downloads/<filename>` with descriptive link text.
- Use files supplied or approved for the prototype. If a requested file is missing, report that rather than inventing a working download or substituting unrelated content.

## 6. Verify and report

- Use the project's existing development or build command to check asset processing. Request each added or changed public asset URL and confirm that it returns the intended file, not just a successful status or an HTML fallback page.
- Check affected pages for styling, image rendering and alternative text, script behaviour and working download links. For shared inclusions or styles, check other affected pages for regressions.
- Check relevant interactions in a browser, including keyboard use and behaviour without JavaScript where appropriate; report browser checks that could not be performed.
- Summarise changed files and public URLs, how to try the feature, checks completed and any unresolved limitations. Do not claim accessibility conformance from successful rendering.
