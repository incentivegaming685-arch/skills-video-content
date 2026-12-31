# Social publishing platform limits

## When this correction applies

- Apply this beside Social Publishing when scheduling or uploading five or more videos in one session. The base skill still supplies approval, copy, media and per post verification rules.

- Apply it also for an account pivot or rebrand, taking scheduled posts off schedule or private, a pre-approved series queue or one video per cycle channel, creating or signing into a separate account where another account is signed in or queued, and pausing, resuming or repackaging one queue while others publish to the same platforms.

- Apply it also when published posts disappear from a profile or content list, the account username, display name or privacy changes without the user confirming they made the change, or a saved login for the right account is rejected. Re-uploading, publishing under the new identity or retrying at once can duplicate posts that later return, post into an account someone else may control, or spend the last sign-in attempts before a lockout.

## Preflight the account before promising the batch

- Check each account for verification gates before promising that the whole batch will be scheduled in one session. A blocked custom thumbnail, a verify prompt or a new unverified channel is a warning that a daily upload cap may also apply.

- Count what the account already uploaded today, public and scheduled together, before adding the batch. The cap counts uploads made today, not the future dates they are scheduled for.

- Warn the user before uploading begins when the batch plus today's uploads may hit a cap. Offer the real choices once, such as completing the platform verification now or splitting the batch across days, and follow their pick without nagging.

- Confirm the first scheduled slot has not already passed in the account timezone, then list the exact date and time for every item before scheduling. A daily time that has passed today starts tomorrow.

## Split cleanly when a cap hits

- Stop uploading to the capped platform once it reports a daily limit. Do not keep retrying the remaining items in the same session, and do not disturb items already scheduled.

- Keep a ledger per platform and per item with its title, scheduled date and time, and link once one exists. Mark blocked items as not uploaded and check for a stray draft before any later retry so nothing duplicates.

- Finish the platforms that are not capped, then report the split plainly by platform. Name which items are scheduled, which are waiting, and the exact dates the waiting items will take.

- Set the follow up for the waiting items with their exact titles, descriptions, covers and scheduled times carried over. Report back only when they are verified as scheduled, or when the follow up genuinely fails.

## Unschedule or privatise without deleting

- Confirm what remove means before touching anything when it could mean delete, unschedule or make private, and confirm whether live posts stay untouched. A no delete instruction rules out every delete route until the user picks that exact route for those exact posts.

- Check each platform's scheduled post controls before promising to unschedule or privatise there. Controls differ by platform and between web and app, and a scheduled post may offer only Delete on the surface you can reach even when a live post there offers privacy settings. Inspect the controls on one scheduled item first before promising or working through the rest.

- Stop that platform unchanged when its only route is Delete and the user said not to delete. Finish the platforms that can privatise, verify each item in the content list, and report the split plainly with the first remaining scheduled date and time in the account timezone.

- Present the real routes once with their costs, such as privatising immediately after each post publishes and accepting brief public exposure, deleting the scheduled copies and reuploading the source files as private, the user checking the mobile app for a privacy control, or leaving the posts scheduled. Silence, or a bare ok to a different update, is not a pick for the delete route.

- Bring an unpicked route back once before the first remaining slot when silence would let a post publish against the pivot. Name the deadline and the exact choice still needed, and do not treat the reminder itself as permission to delete.

## Preflight a rebrand name and profile

- Check name acceptance, handle or username availability and display name change locks before announcing the new name as settled or building final assets around it. A platform can reject a plain name, a matching handle can be taken, and a display name can be locked for days after the last change.

- Carry an approved fallback order into the browser task, such as the chosen name, then the same name with an existing channel number or word the user already uses, then keeping the current name. Try only variants the user approved or delegated, keep the original username when the wanted one is unavailable, and do not invent further variants mid-task.

- Publish the fields that can change now, such as picture, banner, bio, description and keywords, and schedule any locked field for just after its unlock date with the exact value to set. Tell the user which fields are done, which are waiting and when the waiting change will run.

- Verify the finished profile or channel page, not only the settings form. Report the final name, handle and profile state per platform, including any name that differs from the one first announced and why.

## Run a pre-approved series queue by destination

- Keep one ledger line per episode and destination, with production stage recorded separately from release state and the confirmed publish time for that destination. An episode published on one platform and blocked on another is neither unpublished nor done, and a single episode status cannot carry both facts.

- Gate the next episode's production on the production resource being free, such as the previous render finishing, never on the previous episode being confirmed on every destination. Waiting on one platform sign-in burns the buffer before the next slot on the platforms that work.

- Anchor spacing per destination: earliest next publish is that destination's previous confirmed publish plus the cadence interval. A catch-up or off-slot publish re-anchors it, so a fixed slot before the new earliest time is skipped without opening the site at all, for warmup, views or duplicate checks as well as the upload.

- Publish in episode order on each destination. A later episode never jumps ahead of a blocked earlier one, and a cleared backlog goes out spaced by the cadence from each actual catch-up publish, never dumped together or compressed into missed slots. Other destinations keep their own anchors, so episode numbers differ per platform until the backlog clears.

- Carry these gate, ledger, anchor, backlog, pending head, verification retry, missing or rejected login pause, cooldown guard, disappearing posts and identity change hold and pause scope rules in full in the queue check body and state file, since queue workers follow that body and may never reread this skill. When the user changes cadence or approval mid-queue, rewrite body and state file to match and read them back in the same turn.

- Keep the queue body to rules and a pointer to the state file, which wins on conflict. Remove or replace a dated current-state snapshot in the body in the same turn that supersedes it, since it goes stale and instructs later runs to publish what is already live. The duplicate check is a backstop, not a reason a stale instruction is safe.

- Compare production time with the cadence interval at setup and say plainly whether one episode at a time can hold the slots. Start each episode early enough for its earliest slot, and report a slot at risk once, with the new expected time, if a block or slow render eats the buffer.

- Report a split queue by destination, naming which episodes are live where, which are blocked and why, and the next slot on each destination. Keep production and the unblocked destinations moving while a destination waits.

- Treat a ready but unpublished item as the head of its queue. The next run checks the pending ledger before choosing or producing anything new, duplicate-checks, and uploads it first, so the pending check belongs in the body step order, not only a ledger note. On a one video per cycle channel that fills the cycle, and a still blocked pending item ends it with one report and no new item ahead of it.

- Treat a user-only verification prompt as belonging to the live session that raised it. Relay its number only while that session waits and the user is present, never from an earlier attempt, state file, handoff or another chat. An approval for an ended attempt does not carry into the next, which raises a fresh prompt.

- Classify a blocked release before retrying it. A human check, aborted upload or verification prompt that may not be demanded next time can clear later, so retry those backed off, pending item first, honoring a user instruction to retry verification automatically. Send one plain note, then keep retries silent until one succeeds or the block changes type, relaying no fresh prompt number and asking nothing again while the user is away. When the user is present, verify and publish in one live session, duplicate check first.

- Pause release attempts when retrying cannot clear the block, such as signed out with no saved login for that account or only a different account login saved. Never submit a different account login. Record blocked awaiting the correct login, send one plain note with the secure way to save it, and resume when it is saved, the user signs in or replies. Production and other destinations keep moving.

- Treat a rejected saved login for the right account the same way: stop submitting that credential. When attempts remaining are shown, no queue cadence, verification retry rule or bare re-saved reply may spend them. Have the user confirm the credential on their own device or sign in themselves, warn a replacement save can replace another account login for that site, then make exactly one try. If rejected again, stop and report attempts remaining.

- Stop the run on an automated access block or cooldown, or an unsolvable security verification. Confirm nothing uploaded, record the duplicate check inconclusive when the page never loaded, keep the pending item at the head, and retry at the next backed off slot, never minutes apart or immediately after reporting it. The exception is the user present asking for one live attempt now. Record the cooldown end where every job touching that site and account reads it: the guard covers warmup, views, analytics and duplicate checks too, so answer views from last checked numbers with their check time instead of opening the site.

- Keep queue cadence apart from long render check cadence. For a long local render stage, apply `restart_proof_long_renders` and carry its quiet check interval and stall escalation in the queue body. Buffered publish slots do not make a few segments per restore healthy.

- Close the queue only when every episode on every destination is confirmed or honestly reported as failed with what remains. All episodes produced, or all live on one platform, is not queue completion while a backlog is still owed elsewhere.

## When published posts disappear or the account identity changes

- Check read only first, on more than one surface, before naming a cause: public profile, signed in profile and studio content list, one known post link, analytics, and violation or removal notices in account and email. Verify the signed in account before trusting an empty studio, which can mean the wrong account. Ask the user once what their app shows, including any app only account check.

- Report each surface as it stands and do not call posts deleted while evidence disagrees. Followers and bio present, analytics still showing views and comments, and no removal notice point to account data not being served. An unavailable post link proves it does not play now, not that it was removed for good.

- Do not re-upload missing posts while their data may return: duplicates and split views if originals come back, and no clean before and after record for support. Keep source files and links, and re-upload only on confirmed removal or an explicit pick from the user knowing the duplicate risk.

- Hold new uploads to that destination only, pending item at the head, while production and other destinations move. Publishing into a profile showing nothing is a user decision, not a queue default. Recheck backed off, upload the held item once old posts return, and bring the choice back with the checked surfaces if they stay missing.

- File the platform support or feedback report with the checked facts, the surfaces that disagree and the absence of any notice, and record whether a ticket number was given. Do not change privacy settings, profile fields or account region while diagnosing, since each change muddies which state the platform is being asked to restore.

- Treat a username or display name the user did not confirm, the old handle no longer found while the same bio and follower count sit under a new handle, a device removed notice, or a known post link turning private as a possible account takeover, not a display glitch. Check the account system and security notifications and the account email for the change time, device and region before naming a cause, and preserve that exact wording and time for the user and any support report.

- Alert the user at once, once, with the checked change and one question: did they make it. Give the phone only recovery steps, such as changing the password in the app, reviewing security alerts and signed in devices, and restoring the username there, and warn them never to share a code. Later updates carry only new facts, such as a post link turning private or the security notification being found, never the same alert again.

- Stop automated sign-in attempts with the saved login on that destination until the user confirms the change or recovers the account, and keep rechecks public and read only. Repeated sign-in tries can trigger fresh codes and lockouts and muddy the security record, and restoring the name, privacy or profile yourself can fight recovery by the user and lock the field. Do not upload, warm up or engage under the new identity.

- Resume that destination only when the original identity and old posts return, or the user explicitly confirms the new identity is theirs and picks publishing under it. Re-verify the profile, privacy and post list first, then release the held item in its original order, with the other destinations never held meanwhile.

## Pause, resume and repackage by lane

- Treat a pause or resume as scoped to one series lane and destination unless the user names a wider scope. Several lanes can publish to the same platform, so a platform name alone, and still more a short pronoun after a status list covering every queue, does not mean every queue or every destination on that platform stops.

- Resolve an ambiguous pause to the narrowest lane in discussion, naming in the same reply which lane and destination stopped and which queues keep running with next slots, so a scope mistake is correctable in one message. Ask one short scope question first only when no lane is clearly the subject.

- Verify the stop or resume actually took effect in the schedule and the queue state before reporting it done, and report a partial result plainly when a stop call fails. A reply claiming everything stopped while the jobs still run, or the reverse, leaves the next slot to discover the truth.

- Restore a wrongly paused lane immediately when the user corrects the scope, back to its original cadence and anchor, without making them re-approve work they never paused. Confirm the restored next slot in the reply.

- Resume each destination separately, the other staying paused until named. Apply agreed packaging changes only to pending items on the resumed destination, record them in posting packages and queue state, keep live posts untouched and old covers and files.

## Coordinate work on the same account

- Check for other active work on the same account, including from another chat, before an upload, rebrand or privacy change. Serialize settings changes and uploads where you can, so a profile change does not land mid-upload.

- When two tasks must run at once, give each task the other task's scope in plain terms and name the fields and posts it owns and must not touch. A task that notices the account changed under it reports that fact and finishes only its own assigned work.

- Treat signing out as a change to every queue publishing to that account. Before logging it out for a separate account, check which queues depend on the session and whether a saved login can sign it back in. Prefer add account or a separate browser profile that leaves it signed in.

- Warn the user before a logout or a saved login replacement that would leave an existing account unable to publish, naming the queue and destination that will block and what only they can restore. A request for a new separate account is not by itself agreement to break the existing account queue, so get their pick when the two cannot both stay signed in.

- Verify which account is signed in before every upload, and restore or record the existing session when separate account work ends. If it cannot be signed back in, record the destination blocked awaiting the correct login at once.

- Set up a new or separate account before its first upload, unless the user explicitly says to upload first. Set the display name, try the wanted username, add the bio and profile picture, and verify the profile page, then publish. A first post on a bare account with a default name and no picture wastes the launch the setup was meant to support.

- Check which account the session or switcher is on before calling a verification method missing or a passkey prompt user only. It can mean the wrong account is selected while the correct one is already signed in. Only then ask the user to sign in or change security settings.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- Use these through `browser.browse` when no connector covers the account. Carry exact approved titles, descriptions, media and times, and have it verify each item in the content list and return its link or scheduled time. For a pivot carry the no delete boundary, name fallback order and owned fields. For a queue carry the exact signed in account, episode order, earliest anchored slot and backlog state.

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos, checking verification prompts and daily upload limit messages, privatising scheduled videos and editing channel name, handle and customization.

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for uploading and scheduling TikTok videos, verifying the scheduled list and its available controls, and editing profile name, username, picture and bio.

## Alternatives for better results

- Schedule the batch over two upload days from the start when the account is unverified and the user does not want to verify. The release dates can stay daily even when the uploads are split.

- Verify the account once before a large series launch when the user agrees. On platforms that gate both on verification, it removes the thumbnail block and the daily cap surprise for later batches.

- Keep the source files, covers and posting text for every scheduled item until its slot passes. They are what make a delete and private reupload route possible at all if the user later picks it, and they cost nothing to retain.

- Produce one buffer episode ahead of the cadence when production time is a large share of the interval. A ready episode absorbs a blocked platform or a slow render without moving the slots that can still publish.
