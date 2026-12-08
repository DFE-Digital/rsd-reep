---
name: govuk-prototype-kit-plugins
description: "Use when answering questions about GOV.UK Prototype Kit installed plugins, available plugins, features, versions, compatibility or updates, or when installing, configuring or using a plugin."
---

# GOV.UK Prototype Kit plugins

Help designers understand and use plugins with evidence from their prototype and current documentation. Use this workflow for plugin questions as well as requested changes; a question is not permission to change dependencies.

## 1. Establish the context

- For a project-specific question, locate the prototype: its `package.json` lists `govuk-prototype-kit` in dependencies or devDependencies, and it has an `app/views/` folder. Exclude `node_modules` and `.git` when searching for prototypes.
- If several prototypes exist, ask which one the question concerns. If none exists, explain that a local inventory is unavailable but still answer general plugin questions.
- For information-only requests, inspect relevant project evidence and documentation without creating a prototype, installing dependencies or requiring the full runtime-verification workflow.
- Check built-in capabilities and existing plugins before proposing a dependency.

## 2. Investigate installed and available plugins

- Inspect the project's dependency manifest, lockfile and installed plugin metadata to distinguish declared dependencies, locked versions and packages actually installed. Do not assume every npm package is a Kit plugin.
- For installed plugins, explain their purpose, installed versions and how to use relevant features, using project evidence and each provider's documentation.
- For available plugins and updates, consult the running prototype's Plugins page under Manage your prototype (`/manage-prototype`) where accessible, and current official Kit or provider documentation. The [Kit plugin tutorial](https://prototype-kit.service.gov.uk/install-and-use-plugins/) describes the installed and available lists and update notices.
- Distinguish installed plugins, those offered for installation and other documented options. Do not present remembered examples as a complete or current catalogue.
- Link to sources and report unavailable listings, unverified versions or compatibility uncertainty. Do not claim a package is installed based only on a manifest or lockfile.

## 3. Agree any dependency change

- Before installing or updating a plugin, explain its package name, provider, added capability, proposed version and compatibility requirements, then obtain the user's agreement.
- Check compatibility with the project's installed Prototype Kit, GOV.UK Frontend and any other dependencies required by the plugin. Do not silently upgrade those dependencies to satisfy requirements.
- The DfE UCD User Journey Builder explicitly allows installation of `@govuk-prototype-kit/common-templates` when needed to create pages, subject to its Create pages and content instructions. That exception does not authorise automatic updates. With another agent, require agreement unless its instructions explicitly allow the installation.

## 4. Install, configure and use

- Follow the documented Plugins screen workflow or the plugin's documented terminal installation instructions, adapting to the installed Kit version. Do not invent installation commands or assume installation alone completes setup.
- Follow the plugin's version-appropriate guidance for components, macro imports, styles and any additional setup.
- Organisation and community plugins are not automatically GOV.UK Design System guidance, and using them does not establish accessibility.

## 5. Verify and report

- After installation or an update, confirm the installed version and verify that the intended feature renders and behaves correctly. For updates, also check affected existing pages.
- Report dependency changes, completed checks and anything that could not be verified.
- For information-only answers, summarise the confirmed plugins or options, what they add, sources and uncertainties. Do not report changes or checks that were not performed.
