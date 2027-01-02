# Reply to Comments in the User's Own Browser

## Use the browser the user named

- Treat the user's own device browser as part of the task when they name it, not as a preference another browser can replace.

- Treat device browser availability as a property of the current turn, not of the chat. A device browser reached through an extension is available for messages sent from that computer, and for other messages only when that message's browser status lists it, so a timer wake or scheduled handoff turn may have no device browser available at all even in the main chat.

- Check `browser.windows` for an existing window in the user's device browser and continue that window's `task_id` for the next check before starting a new task, since a new task in a turn without the device browser lands in the cloud browser instead.

- Run the check yourself with `browser.browse` in the conversation where the user gave the instruction, selecting their device browser when the tool offers that choice.

- Verify the tab is in that browser and signed in to the account the user named before reading or replying to comments.

- Stop without signing in or replying when the task lands in a cloud browser or a signed out page. That landing is the wrong browser, and it is never evidence that the user's device browser is offline.

- Count only attempts that actually reached the device browser as retries. Starting another new task after a cloud landing, or continuing onto another cloud browser, repeats the wrong browser and proves nothing about the device.

- Keep the check pending when the current turn cannot reach the device browser, and run it at the next user message whose browser status lists that browser, or when the user asks for the check themselves. Never ask the user to open their browser or to say a go word based on a cloud landing; ask only after attempts that reached the device browser itself have failed, and name those attempts.

## Run a repeating check without substituting a worker

- Set a repeating timer to wake the agent in the user's conversation, since a scheduled worker cannot select the user's device browser. Expect some wakes to arrive without that browser available and leave those checks pending.

- Keep a scheduled worker that cannot select that browser to handing the check back, with no attempt to open the platform, sign in, or reply from another browser.

- Carry the user's platform order, account for each platform, and the video and comment scope they set into each check exactly as they set it.

- Report which browser and account each platform check actually used, so a wrong browser landing is visible instead of reading as a completed check.

## Know the video before replying

- Check each video in scope against the notes from videos already watched, and treat a video with no notes as new.

- Download, watch, and listen to a new video in full before replying to its comments, then save notes that later checks can reply from.

- Reply from the saved notes for a video already watched, and do not claim to know a video from its title or thumbnail alone.

## Reply under the comment and verify placement

- Open the reply control on the viewer's own comment so the reply nests under that comment, rather than posting a top level comment.

- Read the thread back after posting and check where the reply appears before saying it is fixed or nested.

- Compare the result with any screenshot the user sends, because their view is the placement they are judging.

- Say plainly when platform sorting still surfaces an author reply near the top after a correctly nested reply, and do not keep deleting and reposting the same reply while claiming each attempt fixed the order.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube](https://www.youtube.com/) for the user's videos and their comments, opened through `browser.browse` in their device browser.

- [Instagram](https://www.instagram.com/) for the user's reels and their comments, opened through `browser.browse` in their device browser.

- [TikTok](https://www.tiktok.com/) for the user's videos and their comments, opened through `browser.browse` in their device browser.

## Alternatives for better results

- Keep one watched video note per video across platforms when the same video is posted in several places, and add platform specific comments to that note.
