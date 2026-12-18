---
title: Set up your first project
description: Sign in with SSO, create a project, make an API key, verify a domain, and upload your first video.
icon: "rocket"
---

This page sets up the account behind every project: sign-in, a project, an API
key and a verified domain. When it is done, go to the
[Quickstart](/quickstart) to upload a video, create a playback token, embed it
and see the `403` off your domain.

Allow about 10 minutes. On your first sign-in, the dashboard opens a guided
setup for the steps below. Use **Start setup** to follow it, or **Skip for now**
to work from the Projects page.

<Frame caption="The guided setup on a new account: a checklist on the left, the current step on the right.">
  <img src="/images/screenshots/dashboard-guided-setup.png" alt="The segmnt guided setup page. The Get set up checklist shows Create your account done, then Create your first project, Upload your first video and Put the video on your site. The plan summary is on the right with Start setup and Skip for now." />
</Frame>

Sign-in is **SSO only** (Google or GitHub). **We never store a password.**

> العربية: سجّل الدخول عبر SSO، وأنشئ مشروعاً، وأنشئ مفتاح API، ووثّق نطاقاً،
> وارفع أول فيديو لك.

## Before you start

- Dashboard: https://app.segmnt.cloud
- API: https://api.segmnt.cloud
- IDs: accounts `acc_`, users `usr_`, projects `prj_`, API keys `key_` (the
  secret is `sk_`), domains `dom_`, videos `vid_`.
- Your free account is created on the first sign-in.

## Step 1: Sign up with SSO

1. Open the dashboard: https://app.segmnt.cloud.
2. Pick **Google** or **GitHub**.
3. The provider signs you in. We create your free account on this first sign-in
   and start a 30-day session.

No password, no card. The full detail, including the session cookie, is in
[Accounts, projects, API keys and domains](/accounts-and-projects).

<Frame caption="The sign-in page. Continue with Google or Continue with GitHub; the first sign-in creates your free account.">
  <img src="/images/screenshots/dashboard-signin.png" alt="The segmnt sign-in page with Continue with Google and Continue with GitHub buttons." />
</Frame>

## Step 2: Create your first project

A project is one client, one site or one course. An agency can keep each client
separate. A free account has **1** project.

In the dashboard: **Projects** → **New project**, then give it a name.

<Frame caption="The Projects page on a new account. Click New project at the top right, or Start guided setup.">
  <img src="/images/screenshots/dashboard-projects-empty.png" alt="The Projects page on a new segmnt account with No projects yet, a New project button and a Start guided setup button." />
</Frame>

Or with the API (session cookie):

```bash
curl -X POST https://api.segmnt.cloud/v1/projects \
  -H "Cookie: segmnt_session=$SEGMNT_SESSION" \
  -H "Content-Type: application/json" \
  -d '{"name":"Client A courses"}'
```

The answer (`201`) carries the project `id` (`prj_...`). Keep it; the next steps
use it.

## Step 3: Create an API key

An API key is how your **server** calls the API. It belongs to one project.

1. Open the project → **API keys** → **Create key**.
2. Name it, and copy the secret (`sk_...`). We show it **once**.

Send it from your server, never from a browser:

```
Authorization: Bearer sk_...
```

You can make a **playback-only** key for a web server that only needs to create
playback tokens. It cannot upload, delete, read account data or spend money. See
[Create playback tokens on your server](/playback-tokens).

<Frame caption="The API keys tab. Enter a key name, click New API key, and copy the secret that starts with sk_ — it is shown once.">
  <img src="/images/screenshots/dashboard-project-keys.png" alt="The API keys tab of a segmnt project with a Key name field, a New API key button, and a table of two keys with their prefixes and last used dates." />
</Frame>

## Step 4: Verify a domain

Playback is locked to a domain, so add the host that will show the videos.

1. Open the project → **Domains** → **Add domain**.
2. Enter the exact host, for example `courses.example.com`. A subdomain is its
   own domain: add `www.courses.example.com` separately if you use it.
3. Copy the DNS record we show you, and add it at your DNS provider. It looks
   like this:

   ```text
   Type:  TXT
   Name:  _segmnt-verify.courses.example.com
   Value: segmnt-verify=b41c09e2f7a3d6c1
   ```

   Copy the name and the value — do not retype them. The name starts with an
   underscore (`_`), and in Arabic text it can be shown at the wrong end of the
   name. A copied record always verifies.

   العربية: انسخ اسم السجل وقيمته ولا تُعِد كتابتهما؛ يبدأ الاسم بشرطة سفلية `_`.

4. segmnt checks the record automatically for 3 days and marks the domain Verified when it finds it. To check at once, click **Check now**.

<Frame caption="The Domains tab. A verified host is green; a pending host shows the TXT record to copy and a Check now button.">
  <img src="/images/screenshots/dashboard-project-domains.png" alt="The Domains tab of a segmnt project. courses.example.com is Verified, and academy.example.com is Pending with a DNS record showing Type TXT, the _segmnt-verify name and the segmnt-verify value." />
</Frame>

Only a **verified** domain stops someone else from adding the same hostname. A
claim you do not verify is removed after **14 days**, and the hostname becomes
available again.

A free account can verify **1** domain. The full detail is in
[Accounts, projects, API keys and domains](/accounts-and-projects).

## Step 5: Upload your first video

Uploading needs the API key from Step 3 and the verified domain from Step 4.

- The fastest path is the [Quickstart](/quickstart).
- The full upload flow, with Node.js, Python and PHP/Laravel examples, is in
  [Direct upload](/direct-upload).

Encoding runs on our side after the upload ends, so the video is `ready` a
little later. Poll the video until `status` is `ready`:

```bash
curl "$BASE/v1/projects/$PROJECT_ID/videos/$VIDEO_ID" \
  -H "Authorization: Bearer $SEGMNT_KEY"
```

<Frame caption="The Upload page. Drag a video file onto the drop zone, or click Choose a video file. The panel on the right says what happens next.">
  <img src="/images/screenshots/dashboard-project-upload.png" alt="The Upload page in the segmnt dashboard: a drag and drop area with a Choose a video file button, and a What happens next panel on the right." />
</Frame>

The [Quickstart](/quickstart) then creates a playback token, embeds the video,
and shows the `403` off your domain.

## Free-plan limits

| Limit | Free |
| --- | --- |
| Stored hours | 2 h |
| New uploads | 2 h per month |
| Watched minutes | 2,000 per month |
| Projects | 1 |
| Verified domains | 1 |
| Highest quality | 720p |
| Our logo on the player | Shown |

- A free account is enough to build and test one site or product. It keeps our
  logo on the player and plays up to **720p**.
- Counters reset at the start of each UTC month. Stored hours do not reset; they
  fall when you delete a video.
- Hours count by the source quality, so a 4K file uses more of the limit than a
  720p file.

See [Usage and plan limits](/usage-and-limits) for the full rules.

## Where to go next

- [Quickstart](/quickstart) — upload, token, embed, `403`.
- [Direct upload](/direct-upload) — the four upload calls.
- [Manage videos](/manage-videos) — rename or delete a video, and free its stored
  hours.
- [Accounts, projects, API keys and domains](/accounts-and-projects) — the setup
  behind every project.
- [Errors](/errors) — the codes, including `403` and `409`.
- [Common questions](/faq) — short answers to the questions developers ask most.
- [Feature status](/status) — what is available, beta and coming soon.

## Tested against the current release

The routes on this page are the released API:

- `POST /v1/projects` and `GET /v1/projects/{projectId}/videos/{videoId}` are in
  the API contract and are covered by our API tests.
- The signed playback path (token issue → CDN check → playlist rewrite) and the
  iframe embed page are proved end to end by our playback tests.
