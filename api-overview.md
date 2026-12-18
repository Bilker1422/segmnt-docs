---
title: API overview
description: Base URL, authentication, conventions, and every public endpoint in one list.
icon: "square-terminal"
---

The segmnt API is a REST API. Every request and answer is JSON.

**Base URL:** `https://api.segmnt.cloud`

This reference covers **54 public endpoints across 43 paths**, plus 4 webhook
events. Every endpoint below links to its reference page, with its request and
response shapes.

## Authentication

There are two ways to authenticate.

| Method | Header or cookie | Use it for |
| --- | --- | --- |
| **API key** | `Authorization: Bearer sk_...` | Server-to-server calls for one project: uploads, videos, playback tokens, webhooks, usage. |
| **Session** | `segmnt_session` cookie | Account and dashboard calls: organizations, projects, API keys, domains, billing. It comes from SSO sign-in. |

Rules:

- Keep the **API key on your server**. It can create playback tokens, so anyone
  with it can play your videos anywhere. Never put a key in a page, a browser or
  a mobile app.
- A key works only for its own project's routes. A key from another project
  answers `404`.
- A revoked key answers `401` immediately.
- Account routes (organizations, projects, API keys, domains, billing) accept
  only the session. An API key cannot manage organizations, keys, projects or
  domains.
- A key has a **scope**: `full` (every route of its project) or `playback` (only
  the playback-token route). See
  [Accounts, projects, API keys and domains](/accounts-and-projects).
- Sign-in is SSO only: Google and GitHub. We never store a password.

Full detail: [Authentication](/authentication) and
[Accounts, projects, API keys and domains](/accounts-and-projects).

## Conventions

- **IDs** are strings with a type prefix: `acc_`, `usr_`, `prj_`, `vid_`,
  `upl_`, `utk_`, `key_`, `dom_`, `whe_`, `evt_`, `rep_`.
- **Times** are RFC 3339 in UTC.
- **Pagination** is by cursor. Pass the `nextCursor` from an answer back as
  `cursor` to get the next page.
- **Errors** are `application/problem+json` with a stable `code`. See
  [Errors](/errors).
- **`Idempotency-Key`** is scoped to the project. Only upload create and video
  reports read it. The same key returns the first result. We do not compare the
  body, so use a new key for a new request.
- **Money** is an integer in the smallest currency unit (halalas for SAR;
  1 SAR = 100 halalas).
- Send bodies as `application/json`. A body that is not valid JSON gets `400`.

## Rate limits

| Area | Limit |
| --- | --- |
| `/v1/**` | 1,200 requests per minute, per client IP |
| `/auth/**` | 60 requests per minute, per client IP |

Over a limit you get `429` with `Retry-After`. See [Errors](/errors).

## The public endpoints

### System and auth

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | [`/health`](/api-reference/system/health-check) | Health check |
| `GET` | [`/auth/providers`](/api-reference/auth/list-the-enabled-sign-in-providers) | List the enabled sign-in providers |
| `GET` | [`/auth/{provider}/start`](/api-reference/auth/start-an-sso-sign-in-browser-only) | Start an SSO sign-in (browser only) |
| `GET` | [`/auth/{provider}/callback`](/api-reference/auth/complete-an-sso-sign-in-the-provider-redirects-here) | Complete an SSO sign-in (the provider redirects here) |
| `POST` | [`/auth/logout`](/api-reference/auth/end-the-dashboard-session) | End the dashboard session |
| `GET` | [`/v1/me`](/api-reference/auth/the-signed-in-user-and-its-account) | The signed-in user and its account |

### Organizations

See [Organizations](/organizations) for members, roles and invitations. All organization routes use the dashboard session, not an API key.

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | [`/v1/organizations`](/api-reference/organizations/list-my-organizations) | List my organizations |
| `POST` | [`/v1/session/organization`](/api-reference/organizations/switch-organization) | Switch organization |
| `GET` | [`/v1/organization/members`](/api-reference/organizations/list-members) | List members |
| `PATCH` | [`/v1/organization/members/{userId}`](/api-reference/organizations/change-a-members-role) | Change a member's role |
| `DELETE` | [`/v1/organization/members/{userId}`](/api-reference/organizations/remove-a-member) | Remove a member |
| `POST` | [`/v1/organization/leave`](/api-reference/organizations/leave-the-organization) | Leave the organization |
| `GET` | [`/v1/organization/invitations`](/api-reference/organizations/list-invitations) | List invitations |
| `POST` | [`/v1/organization/invitations`](/api-reference/organizations/invite-a-member) | Invite a member |
| `POST` | [`/v1/organization/invitations/{invitationId}/revoke`](/api-reference/organizations/revoke-an-invitation) | Revoke an invitation |
| `POST` | [`/v1/organization/invitations/{invitationId}/resend`](/api-reference/organizations/resend-an-invitation) | Resend an invitation |
| `POST` | [`/v1/invitations/accept`](/api-reference/organizations/accept-an-invitation) | Accept an invitation |

### Projects, keys and domains

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | [`/v1/projects`](/api-reference/projects/list-projects) | List projects |
| `POST` | [`/v1/projects`](/api-reference/projects/create-a-project) | Create a project |
| `GET` | [`/v1/projects/{projectId}`](/api-reference/projects/get-a-project) | Get a project |
| `PATCH` | [`/v1/projects/{projectId}`](/api-reference/projects/rename-a-project-andor-update-its-white-label-branding) | Rename a project and/or update its white-label branding |
| `DELETE` | [`/v1/projects/{projectId}`](/api-reference/projects/delete-a-project) | Delete a project |
| `GET` | [`/v1/projects/{projectId}/api-keys`](/api-reference/api-keys/list-api-keys) | List API keys |
| `POST` | [`/v1/projects/{projectId}/api-keys`](/api-reference/api-keys/create-an-api-key) | Create an API key |
| `DELETE` | [`/v1/projects/{projectId}/api-keys/{keyId}`](/api-reference/api-keys/revoke-an-api-key) | Revoke an API key |
| `GET` | [`/v1/projects/{projectId}/domains`](/api-reference/domains/list-domains) | List domains |
| `POST` | [`/v1/projects/{projectId}/domains`](/api-reference/domains/add-a-domain) | Add a domain |
| `DELETE` | [`/v1/projects/{projectId}/domains/{domainId}`](/api-reference/domains/remove-a-domain) | Remove a domain |
| `POST` | [`/v1/projects/{projectId}/domains/{domainId}/verify`](/api-reference/domains/check-the-dns-record-and-verify-a-domain) | Check the DNS record and verify a domain |

### Uploads and videos

| Method | Endpoint | What it does |
| --- | --- | --- |
| `POST` | [`/v1/projects/{projectId}/upload-tokens`](/api-reference/upload-tokens/create-a-browser-upload-token) | Create a browser upload token |
| `POST` | [`/v1/projects/{projectId}/uploads`](/api-reference/uploads/start-an-upload) | Start an upload |
| `DELETE` | [`/v1/projects/{projectId}/uploads/{uploadId}`](/api-reference/uploads/cancel-an-upload) | Cancel an upload |
| `POST` | [`/v1/projects/{projectId}/uploads/{uploadId}/complete`](/api-reference/uploads/finish-an-upload) | Finish an upload |
| `GET` | [`/v1/projects/{projectId}/videos`](/api-reference/videos/list-videos) | List videos |
| `GET` | [`/v1/projects/{projectId}/videos/{videoId}`](/api-reference/videos/get-a-video-and-its-status) | Get a video and its status |
| `PATCH` | [`/v1/projects/{projectId}/videos/{videoId}`](/api-reference/videos/update-a-video) | Update a video |
| `DELETE` | [`/v1/projects/{projectId}/videos/{videoId}`](/api-reference/videos/delete-a-video) | Delete a video |
| `POST` | [`/v1/projects/{projectId}/videos/{videoId}/reports`](/api-reference/videos/file-a-viewer-report-on-a-video) | File a viewer report on a video |
| `POST` | [`/v1/projects/{projectId}/videos/{videoId}/playback-tokens`](/api-reference/playback/create-a-playback-token) | Create a playback token |
| `POST` | [`/v1/projects/{projectId}/videos/{videoId}/preview-token`](/api-reference/playback/create-a-dashboard-preview-token) | Create a dashboard preview token |
| `GET` | [`/v1/demo/playback`](/api-reference/demo/create-a-demo-playback-token) | Create a demo playback token |

To upload a video, see [Direct upload](/direct-upload). To rename it or **delete**
it, see [Manage videos](/manage-videos). To let a browser upload on your own
domain, see the browser upload token in [Direct upload](/direct-upload#browser).

### Webhooks, usage and billing

For the events we send, the payload, and how to check `Segmnt-Signature`, see
[Webhooks](/webhooks).

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | [`/v1/projects/{projectId}/webhook-endpoints`](/api-reference/webhooks/list-webhook-endpoints) | List webhook endpoints |
| `POST` | [`/v1/projects/{projectId}/webhook-endpoints`](/api-reference/webhooks/add-a-webhook-endpoint) | Add a webhook endpoint |
| `DELETE` | [`/v1/projects/{projectId}/webhook-endpoints/{endpointId}`](/api-reference/webhooks/remove-a-webhook-endpoint) | Remove a webhook endpoint |
| `POST` | [`/v1/projects/{projectId}/webhook-endpoints/{endpointId}/rotate-secret`](/api-reference/webhooks/rotate-the-signing-secret-of-an-endpoint) | Rotate the signing secret of an endpoint |
| `GET` | [`/v1/projects/{projectId}/webhook-endpoints/{endpointId}/deliveries`](/api-reference/webhooks/list-delivery-attempts-for-an-endpoint) | List delivery attempts for an endpoint |
| `POST` | [`/v1/projects/{projectId}/webhook-endpoints/{endpointId}/test`](/api-reference/webhooks/send-a-test-event-to-an-endpoint) | Send a test event to an endpoint |
| `GET` | [`/v1/projects/{projectId}/usage`](/api-reference/usage/get-project-usage) | Get project usage |
| `GET` | [`/v1/billing/plan`](/api-reference/billing/get-the-accounts-plan-limits-and-usage) | Get the account's plan, limits and usage |
| `GET` | [`/v1/usage/summary`](/api-reference/billing/get-the-accounts-plan-limits-and-usage-plus-the-last-three-closed-months) | Get the account's plan limits and usage, plus the last three closed months |
| `GET` | [`/v1/billing/plans`](/api-reference/billing/list-plans-you-can-buy) | List plans you can buy |
| `POST` | [`/v1/billing/checkout`](/api-reference/billing/start-a-checkout) | Start a checkout |
| `GET` | [`/v1/billing/whitelist`](/api-reference/billing/list-the-accounts-paid-plan-whitelist-entries) | List the account's paid-plan whitelist entries |
| `POST` | [`/v1/billing/whitelist`](/api-reference/billing/join-the-paid-plan-whitelist) | Join the paid-plan whitelist |

### Webhook events

We send these events to your webhook endpoints. See [Webhooks](/webhooks) for the payload and signature check.

| Event | What it means |
| --- | --- |
| [`video.ready`](/api-reference/webhooks/all-qualities-are-ready-and-the-video-can-play) | All qualities are ready and the video can play |
| [`video.failed`](/api-reference/webhooks/encoding-failed) | Encoding failed |
| [`video.held`](/api-reference/webhooks/our-team-held-the-video-and-it-does-not-play) | Our team held the video and it does not play |
| [`video.removed`](/api-reference/webhooks/the-video-was-removed-and-it-no-longer-plays) | The video was removed and it no longer plays |

## Where to go next

- [Quickstart](/quickstart) — the end-to-end path, from upload to a `403` off-domain.
- [Manage videos](/manage-videos) — rename or delete a video.
- [Webhooks](/webhooks) — get a signed event when a video changes.
- [Errors](/errors) — every code, with the `403` and `409` causes.
- [Changelog](/changelog) — what changed and when.
- [Glossary](/glossary) — the words used here.
