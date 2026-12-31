# Stills to short video

## Lock the motion contract before building

- Treat the user's own label for the format as the contract. When they say still picture, no animation or no movement, build frozen pictures with hard cuts and no zoom, pan, shake, bounce, crossfade or fade.

- Never present slow zoom as a still picture video. Zoom is picture movement, and a user who rejected animation can reasonably reject zoom the same way.

- Add zoom, pan or crossfades only when the user chose that motion or accepted a reference that visibly has it. When the motion choice is unclear and it would change the result, state the exact treatment you will use before building.

- Inspect a named reference episode or file before copying its format, including its scene count, character look, caption style, transitions and actual picture motion. When the user's label conflicts with what the reference technically does, follow the label and say so plainly.

- Repeat the exact spec back once after a format correction, in concrete terms such as frozen pictures, hard cuts, and only voice and captions changing. Then build that spec without substituting a near variant.

- Accept a format correction at face value. Do not argue that the user watched an old or wrong version, and do not resend the previous file as the rebuild.

- Give each format revision a distinct versioned filename and keep the rejected version under its own name. Reusing one output path for every variant makes old and new files easy to confuse.

## Sequence generation so a block costs one call

- Check what is already known about video generation availability before promising true animation, including a lasting region or account restriction recorded from an earlier failure. When a known lasting block applies, say so up front and offer the stills or local animation alternatives in the same reply, without firing another generation call to rediscover it.

- Generate the first real part of a multi-part video before batching the rest when availability is unproven in this session. Past successful generations do not prove the route is available now, so do not tell the user the animated version is being made until that first part has actually generated.

- Stop the remaining parts on the same route after an availability failure such as a region block. Do not fire every part in parallel and collect the same failure repeatedly.

- Tell the user plainly that video generation is blocked and whether the result says it is temporary. Bring the working alternative in the same reply instead of ending at a script package.

- Treat a finished video as the outcome when that is what the user asked for. Assemble the stills into an MP4 rather than stopping at loose images, unless the user only asked for images.

## Make a consistent set of stills

- Write one still prompt per script part with the same character, style, palette and vertical 9:16 framing repeated in each prompt. Vary only the scene and action.

- Keep any text inside the image to a short title. Burned captions carry the spoken line, and long on-image text collides with them.

- Generate at most four images per round and track part numbers across rounds. Complete the remaining parts in the next round before calling the set done.

- Check each still for the right scene, readable title text and no mirrored lettering. Regenerate only the failed part.

## Time the assembly to the voice

- Generate one voiceover clip per part in the same voice, unless the user supplied their own recording. Measure each clip with `ffprobe` instead of assuming a fixed part length.

- Write voiceover clips to an absolute path inside the project folder and confirm the files are there before measuring or mixing them. A relative audio path in a scheduled or delegated run can resolve to the workspace root instead of the project folder, leaving the duration check and the mux reading an empty folder.

- Set each segment length from its voice duration plus breathing room at the start and end. Place each voice start inside its segment and derive the total runtime from the segments and any agreed crossfades, never hardcode it.

- Write captions as an ASS file at the delivery resolution, one cue per spoken line timed to its voice clip. Use bold white text with a black outline and a bottom margin that keeps captions clear of the Shorts interface.

- Keep music well under the voice and fade it in and out. Normalize the final mix to about -14 LUFS with true peak headroom.

## Assemble and check the MP4

- For a frozen still picture video, scale and crop each still once to the delivery size, which is 1080x1920 at 30 fps for a vertical Short, hold it completely static for its segment and hard cut to the next picture. Use no `zoompan`, pan, shake, crossfade or fade anywhere in the filter graph, and burn the captions in the same encode.

- Apply a slow zoom with `ffmpeg` zoompan and short crossfades of about 0.8 seconds only when that motion is part of the agreed contract. Alternate zooming in and out between parts so the motion does not feel mechanical, and burn the captions in the same encode.

- Delay each voice clip to its segment start with `adelay`, mix voice and music without automatic normalization, then loudnorm and trim to the computed total.

- Keep the build script in the project folder so a part can be swapped and the video rebuilt without starting over.

- Extract frames at several timestamps and look at them before delivering. Check caption readability, title overlap, black frames and consistent framing, and verify duration, resolution and frame rate from the finished file.

- Prove stillness before delivering a frozen version. Compare two frames inside the same scene and caption interval and confirm the difference is only compression noise, check the build has no `zoompan` or `xfade`, and use freeze detection when available. A contact sheet alone cannot show that a picture did not drift.

- Deliver the MP4 itself with its duration, a posting caption and hashtags. State the exact motion treatment honestly, such as frozen pictures with hard cuts or stills with slow zoom, and offer the next concrete change or video.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use [Restart proof long renders](/home/hatch/workspace/custom-skills/restart_proof_long_renders/SKILL.md) instead when the user wants a fully animated cartoon short and accepts a render that may run for hours.

- Retry generated video parts on a later request only when the earlier failure was temporary or its terms allow another attempt. A failure that states a lasting restriction and says not to request video again is not retried, scheduled for retry, or routed through another tool. When a retry is allowed, sequence the first part first again rather than assuming availability returned.
