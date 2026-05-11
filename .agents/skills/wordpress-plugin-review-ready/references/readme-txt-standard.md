# WordPress.org readme.txt standard

Use this reference when creating or correcting `readme.txt`.

## Required mindset

- Treat `readme.txt` as WordPress.org listing metadata, not as a marketing brochure.
- Keep it brief, accurate, and consistent with the plugin header.
- Prefer the official WordPress.org readme structure over custom markdown conventions.

## Baseline structure

```text
=== Plugin Name ===
Contributors: yourwporgusername
Donate link: https://example.com/
Tags: tag-one, tag-two
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Short plain-text description under 150 characters.

== Description ==
Explain what the plugin does, who it is for, and key behavior.

== Installation ==
Provide installation and first-run steps if needed.

== Frequently Asked Questions ==
= Question =
Answer.

== Screenshots ==
1. Screenshot description.

== Changelog ==
= 1.0.0 =
Initial release.

== Upgrade Notice ==
= 1.0.0 =
Upgrade notes if relevant.
```

## Important field reminders

- `Contributors` should contain WordPress.org usernames.
- `Tags` should be relevant and not padded with competitor names.
- `Stable tag` should be the plugin version being released.
- `Requires at least` and `Requires PHP` may still exist in readmes, but WordPress currently reads these values from the main plugin file for directory requirements handling.
- Keep the short description plain text with no markup.
- Keep version metadata synchronized across the main plugin file and `readme.txt`.

## Section guidance

- `Description`: explain value and scope; avoid hype.
- `Installation`: include only necessary setup steps.
- `FAQ`: add real user or reviewer questions, not filler.
- `Screenshots`: include only if screenshots exist.
- `Changelog`: keep current release concise; move long historical detail elsewhere if needed.
- `Upgrade Notice`: use only when users need special upgrade guidance.

## Common mistakes

- Using `README.md` as the only public readme.
- Letting `Stable tag` drift from the actual plugin version.
- Repeating marketing copy instead of behavioral detail.
- Listing invalid contributors.
- Overstuffing tags.
- Keeping headers inconsistent with the main plugin file.
