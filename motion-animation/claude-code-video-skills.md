# Claude Code Video Skills

Use this guide to pick a workflow for product videos, explainers, shorts, edits, or breakdowns of reference videos. Follow the maintainer's setup instructions in your video workspace, then replace the bracketed fields and paste the prompt into Claude Code. The prompts here are original examples; upstream prompt collections are linked where available. For general setup, see the [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

Before installing a skill in your video project, review its `SKILL.md`, scripts, dependencies, and permissions. Confirm before sending private footage to external services, downloading assets, or using paid providers. Check asset usage rights, review a storyboard or short preview before rendering, and write outputs to a new directory so source media stays intact.

## Bang Motion

[Repository and setup](https://github.com/bangtutorial/bang-motion) · [Upstream example prompts](https://github.com/bangtutorial/bang-motion#example-prompts)

Use Bang Motion for browser-based openers, promos, and kinetic typography. It builds a single playable HTML file and offers a separate MP4 export workflow.

```text
Use Bang Motion to plan a 15-second opener for [product] using [logo, colors, and approved copy]. Keep one visual subject in view as it transforms from the opening hook into the end card. Show two visual directions. After I pick one, build a browser preview and explain how to export it to MP4.
```

## Video Talkcraft

[Repository and setup](https://github.com/Vincentwei1021/video-talkcraft) · [Skill file](https://github.com/Vincentwei1021/video-talkcraft/blob/main/SKILL.md)

Use Video Talkcraft when the script and recorded narration are ready and should drive the edit. It aligns words in the voiceover to timing cues for captions, evidence shots, and motion in Remotion.

```text
Use Video Talkcraft to make a narrated product walkthrough from [approved script], [recorded voiceover], and [UI captures]. Align captions and motion to the recording. Build a shot list with timestamps and preview one narrated scene before producing the rest. Keep the speaker's wording and flag any mismatch between the script and recording.
```

## Herk Edit Kit

[Repository and setup](https://github.com/nateherkai/herk-edit-kit) · [Edit Video skill](https://github.com/nateherkai/herk-edit-kit/blob/main/.claude/skills/edit-video/SKILL.md) · [Upstream prompt recipes](https://github.com/nateherkai/herk-edit-kit/blob/main/docs/PROMPTS.md)

Use this HyperFrames-based workspace when you already have a talking-head recording and need transcript-driven cuts and graphics. Use `/edit-video` for a full edit or `/short-form-edit` for a new reel or Short.

```text
Use /short-form-edit on [local interview.mp4] with [approved transcript]. Propose a 40-second vertical draft about [one key takeaway]. List cuts and timestamps before applying them; keep context intact. Add two brand-matched visuals only where they clarify the speaker's point. Show the captioned rough cut before polishing or exporting.
```

## Animated Shorts

[Repository and setup](https://github.com/mromidev/claude-animated-shorts) · [Skill file](https://github.com/mromidev/claude-animated-shorts/blob/main/SKILL.md)

Use Claude Animated Shorts for vertical stories with 2D characters moving through a 3D environment, rendered with Three.js and Remotion. The upstream skill is named `cartoon-3d-short`; its reference frames are for study, not reuse in your video.

```text
Use cartoon-3d-short to storyboard a 60-second vertical story about [topic] using [approved facts or fictional brief]. Design an original character and setting. Show the narration beats, camera moves, and three keyframes for review. After approval, produce a timed preview with safe margins for captions.
```

## Anything2Explainer

[Repository and setup](https://github.com/Vincentwei1021/anything2explainer) · [Skill file](https://github.com/Vincentwei1021/anything2explainer/blob/main/SKILL.md)

Use Anything2Explainer when you have a topic but no finished narration. It guides research, scripting, text-to-speech, and motion-graphics production in Remotion. Unlike Video Talkcraft, it can start before a voice track exists.

```text
Use Anything2Explainer to propose a 2-minute English explainer about [topic] for [audience]. Use [approved sources] and flag anything you can't verify. Draft the narration and a diagram-led storyboard. Wait for approval of the script and voice provider before generating speech, then show the pilot with captions before rendering the full piece.
```

## FFmpeg Skill

[Repository and setup](https://github.com/kajisho5/ffmpeg-skill) · [Skill file](https://github.com/kajisho5/ffmpeg-skill/blob/main/SKILL.md)

Use this community FFmpeg skill to edit existing footage locally: trim, reframe, add captions, normalize audio, or check exports. It requires a local FFmpeg setup. Several projects use this name; this entry refers to `kajisho5/ffmpeg-skill`.

```text
Use FFmpeg Skill to inspect [source.mp4] and make a 25-second vertical cut from [in and out timestamps]. Preserve the speaker in frame, add [approved captions.srt], and export to [output/short.mp4] without overwriting the source. Show me the crop and edit plan first. After approval, verify duration, resolution, audio, and caption placement.
```

## Remotion Skills

[Repository](https://github.com/remotion-dev/skills) · [Official setup](https://www.remotion.dev/docs/agents/skills) · [Upstream prompt showcase](https://www.remotion.dev/prompts)

Use Remotion's first-party skills when you want reusable React compositions, such as a product update driven by structured data. They guide authoring, preview, and rendering; they're not a video editor on their own.

```text
Use Remotion Skills to build a 20-second, 16:9 product update from [release-notes.json] and [approved screenshots folder]. Make the title, feature cards, and end card reusable. Show the scene timings and preview the composition before exporting an MP4. Do not invent features or metrics.
```

## Video Shotcraft

[Repository and setup](https://github.com/Vincentwei1021/video-shotcraft) · [Skill file](https://github.com/Vincentwei1021/video-shotcraft/blob/main/SKILL.md) · [Shot gallery](https://vincentwei1021.github.io/video-shotcraft/)

This is the upstream name for the requested “Video Shortcraft.” Use it for editable, Remotion-based product promos built from real screenshots and motion recipes.

```text
Use Video Shotcraft to plan a 25-second launch trailer for [feature] using [approved screenshots], [brand assets], and [approved copy]. Pick three shot recipes that make the workflow legible: the problem, the interaction, and the result. Show a timed storyboard and a draft first. Deliver an editable composition and a 16:9 MP4 after approval.
```

## OpenMontage

[Repository and setup](https://github.com/OpenMontageInc/OpenMontage) · [Upstream prompt gallery](https://github.com/OpenMontageInc/OpenMontage/blob/main/PROMPT_GALLERY.md)

Use this production workspace when you need to coordinate scripting, assets, editing, and rendering in one pipeline. It works with Claude Code from the project directory; it isn't a single drop-in skill. Check provider costs and approvals before starting.

```text
Use OpenMontage to propose a 45-second screen demo for [audience] about [workflow]. Start with [approved recordings, script, and logo]. Identify the pipeline, scene plan, any missing assets, and estimated cost. Don't call paid providers or add stock media without approval. Once approved, produce a captioned preview before the final render.
```

## HyperFrames

[HeyGen repository](https://github.com/heygen-com/hyperframes) · [Claude Code plugin setup](https://hyperframes.heygen.com/guides/plugins)

Use HyperFrames when you'd rather build motion graphics with HTML, CSS, and JavaScript than with React. The local rendering workflow turns timed compositions into MP4s; external media generation is a separate choice.

```text
Use HyperFrames to create a 12-second HTML-based intro for [product] using [local logo and brand tokens]. Animate a title, one real UI panel, and an end card on a seekable timeline. Use only supplied assets, lint the composition, and show a preview and contact sheet before rendering a 1080p MP4.
```

## rea-video

[Repository and setup](https://github.com/JuneYaooo/rea-video) · [Skill file](https://github.com/JuneYaooo/rea-video/blob/main/skills/rea-video/SKILL.md) · [VIDEO.md format](https://videomd.github.io/videomd/)

Use rea-video to break down a reference video before you remake it. It works out shot by shot whether footage was filmed, AI-generated, 3D, or code-driven, and covers cuts, captions, and audio. It writes a readable report plus a layered VIDEO.md file that other agents can reuse. It needs ffmpeg and Python 3.10+; a video-capable model endpoint is optional and makes the live, AI, and 3D calls more accurate.

```text
Use rea-video to break down [reference.mp4], a video we have the rights to study. List each shot with timestamps and say whether it is live footage, AI-generated, 3D, screen recording, or code-driven, with the evidence for each call. Note the cut rhythm, caption style, and audio. Then propose a remake plan for [our product] using [approved assets] and the Remotion skills. Flag shots we would need to film or record ourselves. Do not upload the video to an external model without my approval.
