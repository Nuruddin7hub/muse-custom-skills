# Security Alert Confirmation

## Name the alert plainly

- State the account, the event, and the time in one line, and say how this alert differs from any earlier one the user already confirmed.

- Ask about one alert at a time when alerts cover different accounts or times, so a single yes cannot confirm an event the user never saw.

## Say what confirming does

- Write the confirming choice in full, such as yes, that was me, mark it confirmed so reports stop flagging it.

- Add one short line that confirming changes nothing on the provider side, and never use shorthand such as close it or clear it for this choice.

- Write the other choice just as plainly, such as no, that was not me, help me secure the account.

## Record the answer

- Record a confirmation against that exact alert, account, and time, so later reports stop flagging it without treating a new alert as confirmed.

- Give the securing steps for the provider when the user says the event was not theirs, and do not mark the alert confirmed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Link the provider security page for the account when the user wants to check the event themselves before answering.

- Present several alerts in one message only when each keeps its own plainly worded choice and its own answer, so one yes never confirms more than one alert.
