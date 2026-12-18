---
title: "HLS hosting API quickstart"
description: "Upload one video, wait for encoding, create a signed playback token and embed an HLS player that returns 403 on any other domain. About 20 minutes."
icon: "rocket"
---

This tutorial takes one video from your app to a player on your own website. You
upload an MP4 file, wait for the HLS encode, create a signed playback token on
your server, and embed the player. The last step proves that a copied link fails
on another domain.

Allow about 20 minutes. Most of that time is the first encode and the DNS check.

You need:

- A segmnt account. Sign in with Google or GitHub.
- One project and one project API key.
- One short MP4 file. A file under 100 MiB has one part, which keeps the steps
  short.
- One domain or subdomain that you control, with access to its DNS records.
- A terminal with `curl` and `jq`.

Each section answers one question, then gives the steps. Replace every value
that starts with `YOUR_`, or ends with `...`, with your own value.

<Frame caption="The whole path: upload, encode, ready, token, embed.">
  <img src="/images/diagrams/upload-to-playback.svg" alt="Five steps: upload the file to a pre-signed URL, encode once to HLS 360p 720p 1080p, wait for ready, create a signed playback token, and embed the player on the verified domain." />
</Frame>

## Step 1: What do I need before I start?

You need a segmnt account, one project, its API key, one short test video, and
one domain you control with access to its DNS records. Install `curl` and `jq`
in a terminal. Allow about 20 minutes, and most of that is the first encode. The
next sections create each item as you need it.

### Create the project and the API key

1. Open [app.segmnt.cloud](https://app.segmnt.cloud) and sign in with Google or
   GitHub. We create your account on the first sign-in.
2. Click **New project**. Enter a name, for example `Course site`.
3. Open the project. Click **API keys**, then **Create key**. The dashboard
   creates a `full` key. It can call every route of this project.
4. Copy the key. It starts with `sk_`. We show it only once.

<Frame caption="The API keys tab. Enter a key name, click New API key, and copy the secret that starts with sk_ — it is shown once.">
  <img src="/images/screenshots/dashboard-project-keys.png" alt="The API keys tab of a segmnt project with a Key name field, a New API key button, and a table of two keys with their prefixes and last used dates." />
</Frame>

Set the values in your terminal:

```bash
export SEGMNT_BASE="https://api.segmnt.cloud"
export SEGMNT_KEY="sk_..."     # your API key. Keep it on your server.
export PROJECT_ID="prj_..."    # the project id, shown on the project page
```

Check the key. This call lists the videos in the project:

```bash
curl -sS "$SEGMNT_BASE/v1/projects/$PROJECT_ID/videos" \
  -H "Authorization: Bearer $SEGMNT_KEY" | jq '.data | length'
```

Expected output for a new project:

```text
0
```

If you get `401`, the key is wrong. Copy it again. See
[Authentication](/authentication).

### Verify the domain

Playback works only on a domain that you verify. Add the exact host that will
show the player.

1. Open the project. Click **Domains**, then **Add domain**.
2. Enter the exact host, for example `courses.example.com`. A subdomain counts
   as its own domain.
3. Add the TXT record that the dashboard shows to your DNS provider. The name
   starts with `_segmnt-verify.`:

   ```text
   Type:   TXT
   Name:   _segmnt-verify.courses.example.com
   Value:  segmnt-verify=YOUR_TOKEN_FROM_THE_DASHBOARD
   ```

   Copy the name and the value from the dashboard. Do not retype them. The name
   starts with an underscore (`_`), and in Arabic text it can be shown at the
   wrong end of the name. A copied record always verifies.

   العربية: انسخ اسم السجل وقيمته ولا تُعِد كتابتهما؛ يبدأ الاسم بشرطة سفلية `_`.

4. segmnt checks the record automatically for 3 days and marks the domain
   **Verified** when it finds it. To check at once, click **Check now**.

DNS changes can take time to spread. If the domain is not verified yet, wait and
click **Check now** again.

Expected result: the domain shows the status **Verified** in the dashboard.

<Frame caption="The Domains tab. A verified host is green; a pending host shows the TXT record to copy and a Check now button.">
  <img src="/images/screenshots/dashboard-project-domains.png" alt="The Domains tab of a segmnt project. courses.example.com is Verified, and academy.example.com is Pending with a DNS record showing Type TXT, the _segmnt-verify name and the segmnt-verify value." />
</Frame>

## Step 2: How do I upload a video?

Create an upload with `POST /v1/projects/{projectId}/uploads`. Send the file to
the pre-signed part URL with `PUT`, read the `ETag` response header, then call
`.../complete` with that ETag. Keep `video.id`. The complete call answers `202`
and the video moves to `processing`.

Run these commands in the folder that holds your MP4 file. Change `FILE` to your
file name.

```bash
export FILE="lesson-01.mp4"
export SIZE=$(wc -c < "$FILE")
```

Create the upload:

```bash
curl -sS -X POST "$SEGMNT_BASE/v1/projects/$PROJECT_ID/uploads" \
  -H "Authorization: Bearer $SEGMNT_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"First lesson\",\"fileName\":\"$FILE\",\"sizeBytes\":$SIZE,\"contentType\":\"video/mp4\"}" \
  > upload.json
```

Expected result: no output. The new file `upload.json` holds the `201` answer. Read the two IDs:

```bash
jq -r '.id, .video.id' upload.json
```

Expected output: an upload ID that starts with `upl_`, then a video ID that
starts with `vid_`. Keep the video ID. You need it in the next steps.

Send the file to the part URL, then complete the upload. The part URL needs no
API key, and it is for upload only:

```bash
export UPLOAD_ID=$(jq -r '.id' upload.json)
export VIDEO_ID=$(jq -r '.video.id' upload.json)
export PART_URL=$(jq -r '.parts[0].url' upload.json)

curl -sS -X PUT "$PART_URL" --upload-file "$FILE" -D part.headers -o /dev/null
export ETAG=$(grep -i '^etag:' part.headers | cut -d' ' -f2- | tr -d '"\r\n')

curl -sS -X POST "$SEGMNT_BASE/v1/projects/$PROJECT_ID/uploads/$UPLOAD_ID/complete" \
  -H "Authorization: Bearer $SEGMNT_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"parts\":[{\"partNumber\":1,\"etag\":\"$ETAG\"}]}"
```

Expected output: the video as JSON, with `"status":"processing"`. The encode
starts now.

A larger file returns more than one entry in `parts`. Send every part, keep
each `partNumber` and `etag`, then send them all in `parts`. See
[Direct upload](/direct-upload).

You can also upload in the dashboard. Open the project, click **Upload**, and
choose the file. Then open the video, copy its ID, and set `VIDEO_ID` to that ID.

<Frame caption="The Upload page. Drag a video file onto the drop zone, or click Choose a video file. The panel on the right says what happens next.">
  <img src="/images/screenshots/dashboard-project-upload.png" alt="The Upload page in the segmnt dashboard: a drag and drop area with a Choose a video file button, and a What happens next panel on the right." />
</Frame>

## Step 3: How do I know encoding is finished?

Subscribe to the `video.ready` webhook, and read the delivery log in the
dashboard under **Project settings → Webhooks**. `video.failed` means the encode
failed: read `data.video.failure.code` and `retryable`. For a first test, the
video page in the dashboard shows the same status without a webhook.

### Watch the status

Open the video in the dashboard. The status changes from **Processing** to
**Ready**. This is the fastest check for one test video.

<Frame caption="The video page while the encode runs. The steps are Uploaded, Preparing qualities, Thumbnail, and Ready to play. You can leave the page.">
  <img src="/images/screenshots/dashboard-video-processing.png" alt="A segmnt video page for a Processing video: the stage shows Preparing your video with an Uploaded, Preparing qualities, Thumbnail and Ready to play progress line." />
</Frame>

You can also poll the API. This loop stops when the video leaves `processing`:

```bash
while true; do
  STATUS=$(curl -sS "$SEGMNT_BASE/v1/projects/$PROJECT_ID/videos/$VIDEO_ID" \
    -H "Authorization: Bearer $SEGMNT_KEY" | jq -r '.status')
  echo "$STATUS"
  case "$STATUS" in ready|failed|held|uploading) break ;; esac
  sleep 10
done
```

Expected output: `processing` on each line, then `ready`. The time depends on
the length of the video.

| `status` | Meaning | What to do |
| --- | --- | --- |
| `processing` | We are encoding the video. | Wait. |
| `ready` | The video can play. | Go to step 4. |
| `held` | Our team moved the video to `held`. It does not play. | Wait until the hold ends. |
| `uploading` | The upload is not complete. The loop stops here. | Run the complete call in step 2 again. |
| `failed` | The encode failed. | Read the `failure` field of the video. |

### Get a `video.ready` event

1. Open the project. Click **Project settings**, then **Webhooks**.
2. Click **Add endpoint**. Enter an HTTPS URL on a server that you control.
3. Select `video.ready` and `video.failed`.
4. Copy the signing secret. We show it only once.

A `video.ready` event looks like this:

```json
{
  "id": "evt_1qA7zP",
  "type": "video.ready",
  "createdAt": "2026-10-12T09:12:00Z",
  "projectId": "prj_2bN6rD",
  "data": {
    "video": {
      "id": "vid_9xR4tL",
      "projectId": "prj_2bN6rD",
      "title": "Lesson 1",
      "status": "ready",
      "durationSeconds": 612.5,
      "qualities": ["360p", "720p", "1080p"],
      "sizeBytes": 734003200,
      "failure": null,
      "createdAt": "2026-10-12T09:00:00Z",
      "updatedAt": "2026-10-12T09:12:00Z",
      "readyAt": "2026-10-12T09:12:00Z",
      "accessMode": "protected"
    }
  }
}
```

The delivery log for the endpoint shows each attempt with its status
(`pending`, `delivered` or `failed`) and the last HTTP status that your endpoint
returned. If your server did not answer, the log shows it.

If the event is `video.failed`, read `data.video.failure`. A `retryable` value
of `true` means the same file may work if you upload it again. A value of
`false` means the file itself is the problem. See [Webhooks](/webhooks).

## Step 4: How do I create a signed playback token?

On your server, call `POST /v1/projects/{projectId}/videos/{videoId}/playback-tokens`
with the verified domain. The token works for that one video and that one
domain, and expires after 4 hours by default. Keep the API key on the server;
send only the token to the browser.

Run this command on your server, not in a browser:

```bash
curl -sS -X POST "$SEGMNT_BASE/v1/projects/$PROJECT_ID/videos/$VIDEO_ID/playback-tokens" \
  -H "Authorization: Bearer $SEGMNT_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"courses.example.com"}' \
  > token.json

export TOKEN=$(jq -r '.token' token.json)
```

Expected result: no output. The new file `token.json` holds the `201` answer.
It looks like this, with the values shortened:

```json
{
  "token": "v1.eyJ...",
  "expiresAt": "2026-11-01T06:00:00.000Z",
  "embedUrl": "https://cdn.segmnt.cloud/e/vid_9xR4tL?token=v1.eyJ...",
  "thumbnailUrl": "https://cdn.segmnt.cloud/v/vid_9xR4tL/thumb.jpg?token=v1.eyJ..."
}
```

The `domain` must be a verified domain of the project. Send the host only, with
no scheme and no path. A token call before the video is ready answers
`409 video_not_ready`.

A token lasts 4 hours by default. For a longer video, add `expiresInSeconds` to
the body. The value must be between 60 and 86400 seconds. Create a new token
each time you show the video, and do not cache one token for every viewer. For
cURL, Node.js and PHP examples, see
[Create playback tokens on your server](/playback-tokens).

<Frame caption="The Add to your website card on the video page: 1 get a token for this video, 2 put the token in the embed code.">
  <img src="/images/screenshots/dashboard-video-embed.png" alt="The Add to your website panel on a segmnt video page. Step 1 shows a cURL call to the playback-tokens endpoint for courses.example.com; step 2 shows the iframe embed code with the YOUR_PLAYBACK_TOKEN placeholder." />
</Frame>

## Step 5: How do I embed the player?

Paste the iframe embed, or use the JavaScript embed with the video id and
token. The player streams HLS and switches quality automatically to fit the
screen and connection. It is Arabic and reads right to left by default; add
`&lang=en` to the iframe URL for English. Get the embed code from the dashboard
or from the token answer.

### The iframe embed

Paste this code into the page on your verified domain. Replace
`YOUR_PLAYBACK_TOKEN` with the value of `$TOKEN` from step 4. Use the `vid_` ID
from step 2.

```html
<div style="position:relative;width:100%;aspect-ratio:16 / 9;">
  <iframe src="https://cdn.segmnt.cloud/e/vid_9xR4tL?token=YOUR_PLAYBACK_TOKEN"
    title="segmnt video" loading="lazy"
    style="position:absolute;inset:0;width:100%;height:100%;border:0;"
    allow="autoplay; fullscreen; picture-in-picture; encrypted-media"
    allowfullscreen referrerpolicy="origin"></iframe>
</div>
```

Open the page. The video appears with its thumbnail. Press play.

Expected result: the video plays on your page.

### The JavaScript embed

Put the script in your page's `<head>`, and put the video element where the
player should appear:

```html
<!doctype html>
<html lang="en">
  <head>
    <script src="https://cdn.segmnt.cloud/segmnt-player.js" defer></script>
  </head>
  <body>
    <div id="segmnt-vid_9xR4tL"
      data-segmnt-player
      data-video-id="vid_9xR4tL"
      data-base-url="https://cdn.segmnt.cloud"
      data-token="YOUR_PLAYBACK_TOKEN"></div>
  </body>
</html>
```

When the page is ready, the script fills each `data-segmnt-player` element with
the player. Replace `vid_9xR4tL` with your video id, and
`YOUR_PLAYBACK_TOKEN` with the value of `$TOKEN` from step 4.

The player uses HLS and picks the quality that fits the screen and the
connection. The viewer can also pick a quality in the player menu.

The player is Arabic and reads right to left by default. For an English player,
add `&lang=en` to the iframe URL. To set Arabic explicitly, add `&lang=ar`. The
JavaScript embed loads the default Arabic player.

The dashboard also builds the embed code. In the guided setup, click **Copy
code**. It leaves `YOUR_PLAYBACK_TOKEN` in the code on purpose, so a real token
does not land in your clipboard history.

## Step 6: How do I prove a copied link fails?

Request the video's HLS playlist with the token and an `Origin` from a domain
that you did not verify. The CDN answers `403` with `X-Segmnt-Error:
domain_mismatch`. The token names one verified domain, so a copied link or embed
fails everywhere else. Do not paste a token into issue trackers or logs.

```bash
curl -i "https://cdn.segmnt.cloud/v/$VIDEO_ID/master.m3u8?token=$TOKEN" \
  -H "Origin: https://someone-else.example"
```

Expected output:

```text
HTTP/2 403
x-segmnt-error: domain_mismatch
```

A request with no `Origin` and no `Referer` answers `403 origin_missing`. A
request from the verified domain is the only one that the token allows.

Do not paste a token into a chat, an issue tracker, or a log. It is short-lived,
but anyone who has it and a matching `Origin` can use it until it expires.

## Step 7: What are the limits?

There is no DRM. A viewer who can play the video can record the screen, and we
do not stop that. There is no bulk importer: start one upload per file. 1440p,
4K and original-file download are **Coming soon**. Signed links and the domain
lock stop casual sharing, not a determined viewer.

- **No DRM.** We use signed playback links and a domain lock. We do not stop
  screen recording, and we do not call these controls DRM.
- **No bulk importer.** Start one upload per file. There is no bulk import tool
  today.
- **No 1440p or 4K playback yet.** We encode each upload into 360p, 720p and
  1080p HLS renditions. 1440p, 4K and original-file download are
  **Coming soon**.
- **One domain per token.** A playback token is bound to one verified host. To
  play on two hosts, create one token for each host.

## If a step fails

| What you see | Cause | Fix |
| --- | --- | --- |
| `401 unauthorized` | The API key is wrong or revoked. | Copy the key again. Create a new key if needed. |
| `403 insufficient_scope` | A playback-only key called an upload or video route. | Use a `full` key for steps 1 to 4. |
| `400 invalid_request` on the token call | The domain is not verified, or it has a scheme or path. | Finish step 1. Send the host only. |
| `409 video_not_ready` on the token call | The video is not `ready` yet, or it is `held`. | Wait for `ready` in step 3. |
| `403 domain_mismatch` on the player | The page is not on the token's domain. | Play from the verified domain. |
| `403 origin_missing` in the test | The request has no `Origin` or `Referer` header. | Send `Origin` as in step 6. |
| `403 token_expired` | The token is older than its expiry time. | Create a new token. |
| `403 plan_limit_reached` on the CDN | The plan does not allow this playback path. | Use the embed code in step 5. |
| `409 upload_closed` | The upload expired or was cancelled. | Start a new upload. |

For every error code, see [Errors](/errors).

## Next steps

- [Authentication](/authentication): base URL, key scopes, and how playback
  tokens differ from API keys.
- [Direct upload](/direct-upload): files larger than 100 MiB, and parallel parts.
- [Create playback tokens on your server](/playback-tokens): cURL, Node.js and
  PHP examples.
- [Webhooks](/webhooks): signature checks, retries and the delivery log.
