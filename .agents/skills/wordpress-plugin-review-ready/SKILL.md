---
name: wordpress-plugin-review-ready
description: Build or review a standard WordPress plugin that is intended for reuse, release, or WordPress.org submission. Use when Codex needs to scaffold a plugin, choose a compliant plugin name/slug, write or fix a WordPress.org-compatible readme.txt, review plugin security, align plugin headers and metadata, or prepare the plugin for Plugin Check, PHPCS, and WPCS validation before review.
---

# WordPress Plugin Review Ready

## Overview

Build the plugin as if it will be submitted to WordPress.org even when the immediate target is private distribution.
Favor review-safe defaults: distinctive naming, predictable file layout, correct headers, internationalization readiness, escaping/sanitization, and explicit validation steps.

## Workflow

1. Define the plugin goal in one sentence.
2. Propose 2–4 candidate names/slugs that are distinctive and not overly generic.
3. Check candidate names for similarity and trademark/project-name risk before generating code.
4. Scaffold the plugin with standard WordPress structure and a unique prefix.
5. Write `readme.txt` using the WordPress.org format, not GitHub-style README conventions.
6. Review security-critical surfaces before broad linting: input handling, output escaping, authz/authn, nonce usage, file access, remote requests, and database access.
7. Run or recommend Plugin Check first, then PHPCS + WPCS, then fix issues in that order.
8. Deliver a short release checklist that identifies anything still requiring manual verification.

## Naming Rules

- Start from a specific functional description plus a unique identifier such as a brand term, coined word, or author prefix.
- Reject names and slugs that are too generic, hard to distinguish, or differ from an existing plugin only by a generic modifier such as `pro`, `simple`, or `advanced`.
- Treat similarity semantically, not only character-by-character. Look for similar phrasing, naming patterns, and confusingly close meanings.
- Respect third-party trademarks and project names. If the plugin integrates with another product that the author does not own, place that product name after a phrase such as `for` or `with`, not at the beginning.
- Do not create altered forms or blends of trademarks or project names.
- Keep the distinguishing term at the beginning. `dragonit09 Prices Updater for WooCommerce` is safer than `Prices Updater for WooCommerce by dragonit09`.
- When asked to name a plugin, always produce:
  - `Plugin Name`
  - `Slug`
  - one-line rationale
  - risk notes for similarity/trademark issues
- If internet access is available, search candidate names and close variants before finalizing. If not, explicitly mark the name check as incomplete and ask the user to verify externally before submission.

Load `references/naming-and-submission.md` when selecting or reviewing names.

## Plugin Structure Defaults

- Keep the main plugin file at the plugin root.
- Match the text domain to the plugin slug unless there is a strong existing convention to preserve.
- Use a unique PHP prefix for functions, constants, options, transients, nonces, REST namespaces, and database artifacts.
- Add direct-access protection where appropriate.
- Prefer WordPress APIs over raw PHP or direct SQL when an equivalent API exists.
- Escape output late, sanitize input early, and validate capability and nonce checks for state-changing actions.
- Prepare strings for translation and keep the text domain consistent.
- Keep assets, vendor code, generated files, and build tooling out of the distributable package unless they are required at runtime.

## Security Review

- Review every data entry point: admin forms, AJAX actions, REST routes, query vars, cron callbacks, webhooks, CLI commands, and file uploads.
- Sanitize input as early as possible with context-appropriate WordPress helpers, then validate allowed shape and values.
- Escape output as late as possible for the final sink: HTML, attribute, URL, JS, textarea, SQL placeholders, redirects, and JSON responses.
- Require capability checks for any privileged action, not only nonce checks.
- Use nonces for state-changing requests and verify them on every mutating action.
- Prefer `$wpdb->prepare()` and WordPress APIs over interpolated SQL. Treat dynamic table, column, order-by, and meta-query fragments as high risk.
- Restrict file operations to explicit safe paths. Reject arbitrary path input, direct filesystem writes without justification, and unsafe upload handling.
- Review remote requests for SSRF-like behavior, unvalidated URLs, missing timeouts, and unsafe response handling.
- Avoid exposing secrets, debug data, stack traces, raw exception messages, or internal paths to users.
- If the plugin stores options or custom data, verify least-privilege defaults and safe autoload behavior where relevant.

Load `references/security-review-checklist.md` when reviewing code paths or generating a review report.

## `readme.txt` Standard

- Use `readme.txt`, not `README.md`, for the WordPress.org listing format.
- Keep the short description plain text and concise.
- Ensure `Stable Tag` matches the plugin version being released.
- Ensure header metadata is internally consistent across:
  - main plugin file header
  - `readme.txt`
  - release/tag version
- Include only meaningful sections. Favor clarity over marketing copy.
- Start from `assets/readme.txt.template` and adapt it to the actual plugin.

Load `references/readme-txt-standard.md` when writing or fixing `readme.txt`.

## Validation Order

1. Run Plugin Check.
2. Fix repository-blocking issues first.
3. Run a manual security pass for sinks and privileged actions that automated tools may miss.
4. Run PHPCS with WPCS rules if available.
5. Reconcile any differences between automated tools and WordPress.org-specific expectations.
6. Report remaining manual checks separately from automated pass/fail status.

When Plugin Check is available, prefer it as the first gate because WordPress.org explicitly recommends it for pre-review checking.

## Delivery Format

For scaffolding or review tasks, finish with:

- chosen plugin name and slug
- prefix/text-domain used
- files created or updated
- security findings and severity
- validation already run
- validation still recommended
- submission risks that still need manual confirmation

## Resources

- `references/naming-and-submission.md` — naming policy, similarity checks, and trademark positioning rules.
- `references/readme-txt-standard.md` — WordPress.org `readme.txt` structure and field reminders.
- `references/security-review-checklist.md` — reusable WordPress plugin security review checklist.
- `assets/readme.txt.template` — reusable baseline template for plugin directory readmes.
