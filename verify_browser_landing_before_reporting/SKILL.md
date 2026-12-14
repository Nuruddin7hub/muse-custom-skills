# Verify a Browser Landing Before Reporting It

## Confirm the tab landed where you asked

- Read the tab URL after navigation and compare it with the target domain before you say you reached the site.

- Look for visible page content that belongs to the target site, such as its inbox, dashboard or main heading, before you treat the load as a success.

- Treat a new tab page, a blank page or a login wall as not reached, even when the navigation call returned without an error.

- Treat a redirect to a different approval or sign in domain as not reached, and name the domain you actually landed on.

## Treat a failed navigation as failed

- Count a navigation that timed out, returned an error or left the tab on its previous page as a failed attempt.

- Report the site as unchecked after two failed attempts, and name the attempts and what the tab showed instead of claiming you reached it.

- Do not retry the same navigation in the same check and then report the first attempt as a success when the retry also failed.

- Keep the failed check in the report as a failure, and say plainly what remains unverified because the page never loaded.

## Report only what the tab showed

- Report a site as reached only after the tab URL matched the target and its content was visible, and name both in the report.

- Say plainly that the check did not reach the site when the tab stayed on a new tab page or an approval page, and state what the tab actually showed.

- Correct an earlier reached claim openly in the same turn when a later check shows the tab never landed, and state what the tab actually showed instead of the claimed page.

- Never report an inbox, a timetable or an account as checked when the only evidence is that a navigation was attempted.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Re-check the same target later in the day when a single failed navigation may be transient, and report each attempt separately so a later success does not rewrite the earlier failure.

- Use a connected connector for the same inbox or account when one exists, because a connector read can settle the check without a browser landing.
