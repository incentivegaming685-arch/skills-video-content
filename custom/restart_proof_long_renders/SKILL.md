# Restart proof long renders

## Which renders this covers

- Use the format skill for story, look and audio choices, such as [Cartoon audio short](/home/hatch/workspace/custom-skills/cartoon-audio-short/SKILL.md) for a cartoon short or the blocky and 3D explainer skills for those formats.

- Use this skill for execution and communication once any local render may run for hours, whatever format skill produced it. Apply it at the render-ready or storyboard approval stage, before writing the render script, the service unit or the quiet check, not after the first stop. Its rules take precedence over a format skill's defaults and over any earlier project pattern that renders in the background under a periodic relaunch check. An earlier project finishing under check relaunches does not validate copying that pattern into the next one.

- When the user asks you to do everything, produce the script and voiceover yourself instead of asking for an upload, and ask only when a missing input truly blocks the work. Follow an explicit user request to upload their own voiceover or to see progress frames instead.

## Measure before committing

- Time a small sample of representative frames at each candidate resolution before starting a render that may run for hours.

- Multiply the measured seconds per frame by the total frame count and state the estimate for each resolution before the user commits.

- Let the user choose quality against speed when the difference is material. Keep that choice for the whole job and never downgrade resolution silently to recover time.

- Check whether another long render is already running before estimating or starting. Software renders share the same CPU, so two at once can multiply both finish times several times over and make a solo estimate worthless.

- Queue the new render behind the running one by default, and start it when the first finishes. Run renders concurrently only when the user chooses that after hearing the shared-load estimate, measured while both are actually competing.

## Make the render survive restarts

- Check every runtime dependency before frame one, including the browser engine and its installed browser. Reinstall and reverify dependencies after any machine replacement, because global installs may not survive it.

- Keep the canonical service unit, resume script and chosen render mode inside the project folder from the start, and install the auto resume service before the long render begins, not after repeated failures. Run it under the guest systemd service with a restart policy, absolute paths and a foreground resume script. Check the guest default target first and set the unit to be wanted by that target, which is `default.target` in this runtime, never a target the guest does not reach such as `multi-user.target`. When an earlier project in the same studio already has a proven unit, adapt that unit to the new project instead of dropping the service and keeping only its segmented script and check, and keep its target line unless the guest default has changed.

- Treat an installed unit and its restart policy as supervision inside the current machine only. They do not by themselves prove recovery after the machine is replaced, because the installed copy can be gone on the replacement. Until a replacement has been observed with the service back and segments advancing without a check restoring it, the quiet check interval is the real recovery bound, so run that check about every 5 to 10 minutes from the start, unless the user chooses a longer interval knowing it bounds recovery. A check that finds the service missing proves recovery is not automatic yet, however well the service ran before the replacement.

- Audit any render script or unit copied from an earlier project against the current project before frame one. Derive total frames, segment size and count, frame rate, audio file and duration, final mux duration, output, log and segment paths and the browser executable from the current project files and a probe of the current audio, and search the copied files for the earlier project name and its numbers. A copied mux duration from a shorter earlier video truncates the new one at the encode step, after all segments render.

- Treat a segmented render plus a periodic check that relaunches it with a background shell command as not restart proof on its own. A background process started from a chat or check session can die when that session ends or the machine is replaced, and then it stays dead until the next check, so progress becomes a few segments per check even when a segment itself takes only minutes.

- Before telling the user the render has started, and before calling it restart proof in any message or check body, verify the service itself is installed and active and the segment count is advancing under it. Segments advancing after a check relaunched the script prove only the check works. If the service cannot be made active, say plainly that the fallback is check-bound until the service is fixed.

- Size segments by their measured wall time including startup, not by frame count alone. A segment only checkpoints when it finishes and validates, so one that takes longer than the machine usually survives after a check ends loses all its work on every replacement. Where recent renders in this runtime repeatedly lost segments of a given size between checks, start the next render with segments about half that size unless a recent render proved the larger size survives, and record the measured segment time in the state file.

- Write the resume mechanism into the quiet check body itself, because check workers follow that body and may never reread this skill. The body names the unit and how to restore and start it, forbids a background relaunch as the primary resume route, gives the exact absent safe probe commands to run, and names a state file under the goal hidden files where each check records the segment count and whether it found the render stopped or the service missing. Create that state file before the first check, since a first check that reads it before it exists fails on an expected absence. The body also carries the stall escalation rule below in full, because a body that only says restore the service and report nothing makes every check repeat that restore even when no segment is completing. When the body carries a pre-approved release, it likewise carries the per destination release state and blocked retry rule below in full, because a body that only says schedule on both platforms makes every check repeat the whole scheduling attempt. Never copy an earlier project's check body forward without rewriting those parts. When a check changes the mechanism mid render, such as installing the service for the first time, that same check updates the check body to the new mechanism and reads it back before finishing. A note in memory or a state file is not a substitute, because the next check still follows the old body.

- Resume from the frames already on disk and preserve them. Never restart from frame zero when completed frames can be reused.

- Allow only one render writer at a time, across projects as well as within one job, and never launch a competing render beside the service.

- Use the check interval the user asks for, such as every 5 minutes instead of 20, and update the existing check rather than adding a second one. Lengthen the check to about every 30 minutes only after recovery after a machine replacement has been observed without a check restoring the service. Let one quiet check cover a queued render as well as the running one, confirm a new interval and the current frame count once, keep the checks themselves silent, and remove the check as soon as the finished file is delivered and any pre-approved release it carries is confirmed or honestly reported as failed.

- Judge stall from the recorded state across checks, not from one check alone. Two consecutive checks finding the render stopped, or any check finding the service missing after a replacement, is a failed or unproven resume mechanism even when each restore succeeded and new segments appeared, because a few segments per check is the check-bound signature, not health. Stop repeating the same relaunch and fix the service and its target first.

- Treat the same segment still unfinished at two consecutive checks as proof the surviving window is shorter than one segment, not as bad luck to retry unchanged. A restoring check that finds no new validated segment since the previous check does not simply reinstall the service and exit. It stays and monitors in that same check run until the next segment validates or a bounded wait expires, and records which happened, because segments that died between checks have completed in minutes while a check stayed watching. If a monitored restore still cannot validate a segment, or the same segment repeats again after one, subdivide only the remaining frame range into smaller checkpoints. Preserve every validated segment, give the subdivided pieces names or a range manifest that cannot collide with the old segment boundaries, and update the concat list, the segment total and the check body to match. Never just change the segment size constant in a script whose segment names assume the old size, since the skip logic would then map existing files to the wrong frame ranges.

- Probe for the final file, log markers, the service and the state file with commands that succeed and print an absent result when they are missing, ending the probe so an expected absence cannot fail the command. Never use a bare listing, search or service status call for something that may not exist yet, and never combine several such probes into one command whose exit code reports the expected absence as a failure.

## Communicate quietly

- Send a stills contact sheet before the long render when the user wants to approve the look.

- During the render, stay quiet until the finished file or a genuine failure that needs a decision. Send progress frames only when the user asks to see them.

- Report a failure with the frame count reached, the cause you verified and the recovery already in motion. Do not send repeated estimates that keep slipping.

- When the user asks how long is left, derive the estimate from the observed progress rate in the state file, validated segments per hour including replacement losses, not from the nominal minutes one segment takes while it runs. A render that gained only a few segments in its first hour will not finish in the time its segment size suggests.

## Finish and check

- Upscale smaller rendered frames to the delivery size before encoding when a lower render resolution was chosen.

- When the user has chosen burned-in captions, build them from the phrase timings and make the captioned file the delivered version. Verify caption text and placement on extracted stills at several timestamps, and keep the uncaptioned encode.

- Run the encode and quality checks for frozen spans, black frames and loudness on the file being delivered, and look at the quality sheet before delivering.

- Deliver the finished file with a short summary, after any pre-approved release below is confirmed or honestly reported as failed. Offer the next concrete variant instead of an open ended question.

## Hand off a pre-approved release

- When the check body carries a pre-approved upload or scheduled release, it also carries a release state in the same state file, one line per destination. Each destination is not attempted, attempt started with outcome unknown, blocked on a user only action, or confirmed with its link and scheduled time. Record attempt started before opening the browser task, and confirmed only from that platform confirmation or content list, never from the attempt having been launched.

- Attempt and verify each destination independently, recording its state before moving to the next. Never bundle destinations into one browser task that can stall at the first sign-in, because one platform sign-in block then prevents even confirming another platform that needs no such sign-in and may already be scheduled.

- Treat a timed out or sign-in blocked attempt as outcome unknown, not as not done. It may have partly succeeded. The next attempt for that destination first looks for the existing post or scheduled item in its content list and schedules only when it is absent, so recovering one destination cannot duplicate another.

- Do not let the frequent render cadence become frequent release attempts once the render is verified complete. If the release is blocked on a user only action such as a sign-in approval, ask once, record the blocked state and the next attempt time in the state file, and have checks before that time exit silently without starting another scheduling browser task. Back the retry off to about an hour or more while still leaving a final attempt early enough before the scheduled slot, and retry sooner only when the user replies or the approval lands. A fresh scheduling attempt on every render tick only queues repeated sign-in timeouts behind each other.

- Remove the check only when every destination is confirmed or the release is honestly reported as failed with what remains. A render complete line in the state file is not release confirmation.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Shorten the script or reduce the frame count before rendering when the measured estimate is longer than the user will accept.

- Render a short representative segment first to catch look and timing problems before committing hours to the full frame set.

- Use [Stills to short video](/home/hatch/workspace/custom-skills/stills_to_short_video/SKILL.md) instead when a finished video is needed sooner than a long render allows and frozen or agreed-motion stills will serve.
