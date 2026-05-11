# WordPress plugin security review checklist

Use this reference when reviewing an existing plugin or validating a newly scaffolded one.

## Review order

1. Map entry points.
2. Trace untrusted input to validation and sinks.
3. Check authorization and nonce protection.
4. Review storage, file, network, and database behavior.
5. Summarize findings by severity and exploitability.

## Entry points

Inspect these first:

- admin post handlers
- settings pages and option saves
- `wp_ajax_*` and `wp_ajax_nopriv_*`
- REST API routes and permission callbacks
- shortcode attributes and rendered output
- block render callbacks
- cron jobs and async queues
- webhook receivers
- upload/import/export flows
- WP-CLI commands

## Input handling

- Identify all user-controlled input from `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, `$_FILES`, REST params, and external responses.
- Sanitize with context-appropriate functions such as `sanitize_text_field()`, `sanitize_key()`, `absint()`, `esc_url_raw()`, or custom allowlists.
- Validate enums, booleans, IDs, array shapes, MIME types, and URL schemes.
- Reject unexpected keys and values instead of silently accepting them.

## Output and sinks

- Use `esc_html()`, `esc_attr()`, `esc_url()`, `esc_js()`, `wp_kses_post()`, or equivalent sink-specific escaping.
- Check admin notices, settings pages, metaboxes, shortcode output, REST output, and block rendering for XSS.
- Review redirects for `wp_safe_redirect()` when target URLs are user-influenced.
- Review JSON and CSV exports for unsafe raw output.

## Authorization and CSRF

- For every state-changing action, verify both capability checks and nonce verification.
- Ensure `permission_callback` is explicit on REST routes.
- Ensure privileged actions do not rely on hidden UI alone.
- Verify nopriv endpoints are intentionally public and limited in capability.

## Database usage

- Use `$wpdb->prepare()` for all variable SQL input.
- Treat dynamic identifiers as risky; use allowlists for column names, sort fields, and directions.
- Prefer WordPress APIs for posts, options, users, metadata, taxonomy, and comments.
- Review custom table creation and migration code for capability and activation-time safety.

## File and path handling

- Reject arbitrary path traversal and filename injection.
- Validate uploads by capability, nonce, extension, MIME type, and storage path.
- Review unzip/import features for zip-slip and executable file risks.
- Check download/export endpoints for authz and predictable filenames.

## Remote requests

- Validate and constrain outbound URLs.
- Use timeouts and handle network errors safely.
- Avoid passing internal URLs or metadata endpoints from user-controlled input.
- Treat fetched HTML, JSON, CSV, and archives as untrusted input.

## Secrets and privacy

- Do not hardcode API keys, tokens, or credentials.
- Avoid logging secrets or sending them to the browser.
- Minimize stored PII and document any sensitive persistence.
- Review uninstall behavior if sensitive data is stored.

## Severity rubric

- High: privilege escalation, auth bypass, stored XSS for admins, arbitrary file write/read, SQL injection, unsafe deserialization, SSRF with internal reach.
- Medium: reflected XSS, missing nonce on privileged action with realistic exploit path, unsafe redirect, data exposure to unintended users.
- Low: weak hardening, overly broad capability, verbose errors, missing validation with limited exploitability.

## Reporting format

For each issue, report:

- title
- severity
- affected file and function
- exploit path
- concrete remediation
