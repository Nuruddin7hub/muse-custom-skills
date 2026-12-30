# Supervised Live Browser Workflow

## Set the workflow before the first click

- Repeat the working rule back in one line when the user sets one, such as completing the current page before clicking next, and carry that rule into every `browser.browse` task you send for the session.

- Treat a short go as approval for the step you just named, and treat a stop as an immediate halt to browser work until the user directs the next step.

- Keep a running state list as you go, covering what is done, what is selected, what is only viewed, and what is untouched, so a stop can be reported from that list without guessing.

## Start at once and prepare in parallel

- Start the authorized preparation in the same turn instead of asking the user to say go again or telling them to return whenever they are ready, when they have said they are ready and want the work moving now.

- Split independent items across parallel workers when the user asks for everything at once, and give each worker the same page rule and the same stop before final rule so no item is queued behind another without need.

- State any limit on what you can finish for the user once, plainly, in the same message that shows the preparation already moving, and do not repeat the refusal turn after turn while no work advances.

- Bring back one short decision point per item, naming the item that is ready and the single word the user can send to finish it, instead of asking for repeated go calls on every page.

## Complete the current page before moving on

- Finish every required field, selection, and control on the current page before you click next, in case the site does not allow going back.

- Play video and complete interactive parts on the current page before advancing, even when the page marks them optional, when the user has asked for the whole page to be done in case going back is not allowed.

- Select the answer on the page itself when the user approves it, and confirm the selection stuck before you advance.

- Never flip ahead through unanswered pages to collect them for one batch approval, even when batching looks faster or the user just said go.

- Keep the stricter page rule when a later go could be read two ways, and name that choice in one short line instead of silently switching to a batch method.

- Stop before any final submit or finish control, show the full list of selections for review, and wait for the submit word for that click.

- Treat a Continue or Next control on a last slide or last page as the final submit control, and stop before it, because that click can record completion instead of returning to a menu.

- Accept an advance submit word for a named next item when the user offers one, and record which item it covers so a later item still needs its own word.

- Treat a short agreed token such as a single letter the user defines as submit the same as the full word, and only for the item that is ready when it arrives.

- Never treat silence, a timed wait, or a message that may be stuck sending as the submit word, and never claim that arrangement was agreed when the user proposed it and you declined it.

- Keep the item ready at the final control without abandoning it while waiting, and say plainly that it stays ready until the word arrives and that an expired session can be reopened and redone.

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
