# Save Files Safely

## Test the write before you touch the real file

- Test writes with a small throwaway file before you save the real one, and write it with explicit flush and fsync followed by a read back of the file.

- Treat a failed test write as a blocked write environment, and stop all file writes for that run until a fresh test passes.

- Treat a bare write call that reports success as unproven, because buffered data can sit in memory while the real flush fails at shutdown.

- Do the work that needs no file write while writes are blocked, such as auditing scores against files already on disk or drafting a resume brief, and show that work instead of waiting silently, except on a frequent repeating job where the quota section below says to end the run without scanning.

## Never retry a failed save in place

- Leave the target file untouched after a failed save, and never retry the same save against the same file in the same run.

- Hold the new data where it already lives, such as a dashboard, an artifact, or the source messages, and name that place when you report the failed save.

- Write to a new temporary file in the same folder when writes work again, flush and fsync it, read it back, and only then rename it over the target.

- Check the target file size and record count after any save, and treat a zero byte file or a shrunken file as data loss, not as an empty file to append to.

## Handle a full workspace quota

- Treat a disk quota exceeded error (errno 122) as a workspace quota limit even when the volume still shows free space, and expect file tools and artifact database writes to fail too, unlike an exec write block where file tools still work.

- Stop writing for that run after the first quota failure, and do not write a copy to an alternate location or append a run log to record the failure.

- Leave any watermark or state file unadvanced past newly synced content until the destination write and its bookkeeping both verify, so the next run retries the same items through their idempotent keys instead of skipping or duplicating them.

- Start every run of a job that repeats every few minutes with one small test write in the state file folder before you scan the source, when both the destination and the state file need writes to finish.

- End that run without scanning or reprocessing the source when the test write fails, because queued content stays in the source for the next run and scanning only grows the list of failure handoffs to re-read.

- Check workspace usage and the largest folders before a long loop or any large file generation, and surface the cleanup decision before starting when the expected output could exhaust the remaining headroom.

- Inventory any sole copy stranded in temporary storage by path and size, report it as at risk on a reset, and copy it back and verify it before you log or critique that work once space is freed.

- Never delete existing files to free quota on your own initiative, and instead propose one exact cleanup scope with its size and what stays kept, then delete only the scope the user approved and verify with a fresh test write.

## Keep one canonical state file for a repeating job

- Read and write the exact watermark or state path the job definition names, and do not probe a guessed alternate path such as a goal folder variant on every run.

- Treat a missing alternate copy as no failure at all when the canonical file reads fine, and do not report that expected absence as a recovered error run after run.

- When a generic instruction and the job definition name different state paths, surface the conflict once so the definition can be corrected, and migrate the existing state once with a read back check instead of maintaining two copies that can drift apart.

- Preserve the existing watermark chain until that migration verifies, because starting a second watermark at the alternate path can skip or reprocess items.

- Log a state change or a content failure once in a repeating job, and avoid appending a full run log entry and refreshing a timestamp on every silent no-op run, because a job that runs every few minutes grows its log without bound and eats the workspace quota.

- Treat a goal folder convention or a generic bookkeeping instruction as no reason to add a second state file or a run log when the job definition names its own state path and sandbox folder.

- Track the newest content item processed in the watermark, and exclude the job's own handoffs, failure notices, and silent run records from that advance, because advancing to its own handoff makes every run create the next run work.

- Treat the state as already current and make no write at all when the only items newer than the watermark are the job's own handoffs or other non-content turns.

- Treat a job definition step that orders a bookkeeping write this skill forbids as a conflict to resolve rather than an order to repeat, and name the exact step wording in your report, such as advance to the newest item seen even when no content was found, note every failure in the run log, or scan the source before any state write.

- Skip only the conflicting bookkeeping step in that run, and still do the content work the job exists for when the test write passes, so resolving the conflict never skips pending content to save bookkeeping.

- Surface one exact definition edit for approval the first time that conflict causes a failed or no-op run, with the old step and its replacement step written out, instead of reporting only the quota error or the failure count.

- Check recent reports for that same proposal before surfacing it again, and never edit the definition or its schedule without approval, so a pending proposal does not become a repeated ask on every run.

- Report the content work complete with bookkeeping deferred, not unfinished, when the destination is up to date, nothing was missed, and only a watermark or log refresh failed, and do not count that run toward a failure escalation threshold.

- Report the work unfinished and name the queued items when content is still unsynced, even when the cause is the same quota failure, because pending content and a deferred timestamp refresh are different outcomes.

## Rebuild from the source of truth

- Rebuild a damaged or emptied file from its source of truth before you append anything to it, and use the dashboard, the original alerts, or the ledger that already holds every record.

- Compare the rebuilt record count with the source count, and read back a sample of records before you call the rebuild verified.

- Report the failed save plainly with the file name, the place holding the new data, and the rebuild count, and give no new completion estimate until the next save verifies.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the records behind a tracked file in a dashboard or artifact as a rebuild source, never as a second live watermark or state copy that a job also advances.

- Shorten the gap between saves and verifications when a file has already failed once, so the next failure is caught before more data piles up.
