# Project Walkthrough Video

Turn a project into a clear, grounded explanation—then, if you choose, a narrated screen recording.

## What it does

- Shapes a script for your audience and preferred runtime, with a scene-by-scene shot list.
- Creates a question-and-answer variant explaining implementation decisions and tradeoffs.
- Guides narration, screen capture, captions, editing, and delivery around your choices.
- Checks that captured text is sharp, interactive features work, and captions and transitions follow the audio.

## Get started

Copy the `project-walkthrough-video` folder into your agent's skills directory, then start a new session or reload skills if your agent requires it. For Codex, the personal skills directory is `~/.codex/skills/`.

Ask your agent, for example:

> Use the project walkthrough video skill to explain this project to a nontechnical audience in about three minutes. First make a script and a Q&A; ask me before deciding how to record the narration.

The skill asks about details that are missing, such as audience, duration, voice, capture, captions, and output. A script-only request does not trigger recording or publication. Voice providers and recording tools are chosen for each project; no service or voice profile is bundled.

## Quality checks

The workflow calls for inspecting raw screen captures at native size, verifying real interactions, aligning scenes and captions to measured audio, and checking the finished file. It includes a small reproducible smoke-test procedure in the skill itself.

## Contents

[`project-walkthrough-video/SKILL.md`](project-walkthrough-video/SKILL.md) contains the reusable instructions. The skill produces guidance and media using tools available in your environment; it does not include a recording application or voice service.
