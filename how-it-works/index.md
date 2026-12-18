---
title: How it works and why
description: The main choices behind segmnt, what each one means for you, and why we made it.
icon: "lightbulb"
---

This section explains how segmnt works and why it works that way. Each page
covers one choice. It says what we decided, why, and what it means for you.

<Frame caption="A video goes from upload to playback in five steps.">
  <img src="/images/diagrams/upload-to-playback.svg" alt="Five steps: upload the file to a pre-signed URL, encode once to HLS 360p 720p 1080p, wait for ready, create a signed playback token, and embed the player on the verified domain." />
</Frame>

## The path in five steps

1. **Upload.** Your server or the dashboard sends the file to a pre-signed URL.
2. **Encode once.** We make HLS renditions in 360p, 720p and 1080p, one thumbnail and review frames.
3. **Ready.** The video can play. Your server gets a signed `video.ready` webhook.
4. **Token.** Your server creates a signed playback token for one video and one verified domain.
5. **Embed.** The player loads the HLS playlist on your verified domain. A link copied to another domain gets `403`.

Read these pages if you need to know what a limit means, why a video plays or
stops, or why we do not offer something you expected.

| Page | The question it answers |
| --- | --- |
| [Video quality](/how-it-works/video-quality) | Why we make each video in a few fixed qualities, once, at upload. |
| [Playback links](/how-it-works/playback-links) | Why a link stops working on another website, and what it cannot stop. |
| [Keeping and deleting videos](/how-it-works/keeping-and-deleting-videos) | When your files are deleted, and how long we keep them. |
| [Free plan limits](/how-it-works/free-plan-limits) | Why the Free plan has the limits it has. |
| [Pilot](/how-it-works/pilot) | What a pilot account is, and how one starts. |
| [No phone check](/how-it-works/no-phone-check) | Why you do not need a phone number to sign up. |
| [No DRM](/how-it-works/no-drm) | What we do not protect against, and why. |

For the full list of what works today, see [Feature status](/status).

## Where to go next

- [Quickstart](/quickstart) — the five steps as a tutorial you can run.
- [Playback protection](/playback-protection) — the full CDN checks.
- [Glossary](/glossary) — the words used on these pages.
