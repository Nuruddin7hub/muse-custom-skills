# Supervised Live Browser Workflow

## Set the workflow before the first click

- Repeat the working rule back in one line when the user sets one, such as completing the current page before clicking next, and carry that rule into every `browser.browse` task you send for the session.

- Treat a short go as approval for the step you just named, and treat a stop as an immediate halt to browser work until the user directs the next step.

- Keep a running state list as you go, covering what is done, what is selected, what is only viewed, and what is untouched, so a stop can be reported from that list without guessing.

## Complete the current page before moving on

- Finish every required field, selection, and control on the current page before you click next, in case the site does not allow going back.

- Select the answer on the page itself when the user approves it, and confirm the selection stuck before you advance.

- Never flip ahead through unanswered pages to collect them for one batch approval, even when batching looks faster or the user just said go.

- Keep the stricter page rule when a later go could be read two ways, and name that choice in one short line instead of silently switching to a batch method.

- Stop before any final submit or finish control, show the full list of selections for review, and wait for a separate go for that click.

## Match the pace the user sets

- Cover each page fully at a brisk reading pace by default, and slow down only when the user asks for time to read along.

- Change pace in the same turn when the user corrects it, without arguing or explaining the old pace at length.

- Report progress in short lines the user can interrupt, naming the page reached and the next step you are about to take.

## Stop and report the exact state

- Halt browser actions at once on a stop call, then report what is saved, what was viewed but not answered, what was never viewed, and any timer still running.

- Resume from the reported state when the user says go again, and recheck the live page first when the state could have changed while stopped.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to screenshot a page that the browser task cannot read clearly, and work from the screenshot while keeping the same page order.

- Split a long module at its natural section breaks and confirm the state list at each break, so an interruption never loses the place.
