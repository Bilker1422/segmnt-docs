---
title: Integrations overview
description: "Pick the path that fits your product: embed a video, use WordPress, Moodle or React, upload from your server, or receive webhooks."
icon: "blocks"
---

These pages connect segmnt to your product or your site. Pick the path that
matches what you build. Every path starts from a project. Playback also needs a
verified domain.

<Frame caption="Every integration follows the same path: upload, encode, ready, token, embed.">
  <img src="/images/diagrams/upload-to-playback.svg" alt="Five steps: upload the file to a pre-signed URL, encode once to HLS 360p 720p 1080p, wait for ready, create a signed playback token, and embed the player on the verified domain." />
</Frame>

## Pick your path

| What you build | Start with |
| --- | --- |
| A website or page builder — no code | [Embed a video on any website](/embed-a-video) |
| A WordPress site | [Add segmnt to WordPress](/wordpress) |
| A Moodle course | [Add segmnt to Moodle](/moodle) |
| A React app | [Use segmnt in a React app](/react) |
| A backend that sends files | [Direct upload](/direct-upload) |
| A server that shows videos | [Create playback tokens on your server](/playback-tokens) |
| A system that reacts to video status | [Webhooks](/webhooks) |
| Copy-ready code for upload, tokens and webhooks | [Code samples](/code-samples) |
| All of it in one walkthrough | [From zero to a live video](/integration-guide) |

## Before you start

1. Create an account and a project. See [Set up your first project](/getting-started).
2. Verify the domain that will show the videos. See [Accounts, projects, API keys and domains](/accounts-and-projects#5-domains).
3. Create a project API key and keep it on your server. A **playback-only** key can create tokens and nothing else.
4. Upload one short video and wait until it is `ready`. See [Direct upload](/direct-upload) or the [Quickstart](/quickstart).

## The two credentials

| | API key | Playback token |
| --- | --- | --- |
| Starts with | `sk_` | `v1.` |
| Lives on | your server | the page |
| Does | calls the API for its project | plays one video on one verified domain |
| Lasts | until you revoke it | 4 hours by default |

See [Authentication](/authentication) for the full comparison.

## If an integration does not work

- A `401 unauthorized` means the API key is missing, wrong or revoked. See [Authentication](/authentication).
- A `403 domain_mismatch` on the player means the page is not on the token's domain. Verify the domain and create the token for it.
- A `409 video_not_ready` on the token call means the video is still `processing`, or it is held. Wait for `video.ready`.
- Every code and its fix is on [Errors](/errors).

## Where to go next

- [Quickstart](/quickstart) — the whole path in one sitting.
- [Playback protection](/playback-protection) — how tokens and the domain lock work.
- [Glossary](/glossary) — the words segmnt uses.
- [Feature status](/status) — what is available, beta and coming soon.
