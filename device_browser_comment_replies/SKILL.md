# Reply to Comments in the User's Own Browser

## Use the browser the user named

- Treat the user's own device browser as part of the task when they name it, not as a preference another browser can replace.

- Run the check yourself with `browser.browse` in the conversation where the user gave the instruction, selecting their device browser when the tool offers that choice.

- Verify the tab is in that browser and signed in to the account the user named before reading or replying to comments.

- Stop without signing in or replying when the task lands in a cloud browser or a signed out page, and report that landing as the wrong browser.

- Never use a cloud signed out landing as evidence that the user's device browser is offline.

- Retry reaching the device browser before reporting it unreachable, and report a single failed reach as one failed attempt rather than as the device being offline.

## Run a repeating check without substituting a worker

- Set a repeating timer to wake the agent in the user's conversation when only that agent can select the user's device browser.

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

- Ask the user to wake the device or open its browser only after retries in the correct browser have failed, and name the attempts that failed.

- Keep one watched video note per video across platforms when the same video is posted in several places, and add platform specific comments to that note.
