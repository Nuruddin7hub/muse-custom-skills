# Verify a Live Deploy Renders

## Check the build path before you deploy

- Read the build output and confirm asset paths start with the deployed subpath, such as /kind-hub/, when the site lives under a subpath.

- Treat a build that points at the domain root as not ready to deploy when the live site lives under a subpath.

- Confirm the production build passes with zero errors before you push, and record the commit or build you pushed.

## Load the live page in a real browser

- Open the live canonical URL in a real browser with `browser.browse` after the push, and use a fresh cache-buster query when a previous load may be cached.

- Wait for the page to mount and confirm you can see the actual content, not a blank page or a loading shell.

- Check the browser result for failed requests and console errors, and treat any failed asset request as a failed deploy even when the page returns 200.

- Do not treat file existence on disk, a successful push, or a 200 status as proof the page renders.

## Report only what the browser showed

- Report the deploy as live only after the browser showed content mounted with zero failed requests and zero console errors.

- Name the URL you loaded, the cache-buster you used if any, and what content you saw mounted.

- Say plainly that the deploy is unverified when the browser showed a blank page, a failed asset, or a console error, and name the failing asset or error.

- Correct an earlier live claim openly in the same turn when a browser check contradicts it, and state what the browser actually showed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Re-check the canonical URL without the cache-buster after the cache window passes, so a cached copy cannot hide a stale canonical page.

- Check the same live URL on a second viewport when the deploy changes layout, because a desktop render does not prove a mobile render.
