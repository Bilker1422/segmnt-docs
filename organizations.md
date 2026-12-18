---
title: Organizations, members and invites
description: Use the API to list and switch organizations, invite people by e-mail, change or remove members, and understand what each role may do.
icon: "users"
---

An organization is a shared workspace. A person can belong to more than one
organization. Each member has one role. The role decides what the member may
do in that organization.

This page covers the organization routes in the API. The dashboard does not
have an organization switcher yet. Use the API to switch.

## Before you start

- **Sign-in is required.** These routes use a dashboard session, the same
  session the dashboard uses after you sign in. An API key does not work on
  these routes.
- **One session, one organization.** Each browser session acts as one
  organization. Switching changes only that session. Other sessions of the
  same person keep their organization.

## Roles

Every member has one of these roles:

| Role | What the API lets this role do |
| --- | --- |
| **Owner** | Everything on this page. Invites an owner. Changes any role. Removes members. Cannot leave while they are the last owner. |
| **Admin** | Invites members (not owners). Changes roles, except the role of an owner. Cannot make anyone an owner. Removes members. Leaves the organization. |
| **Developer** | Lists organizations, switches, lists members and invitations, and leaves. The API does not give this role any organization-management action. |
| **Billing** | Lists organizations, switches, and leaves. Cannot list members or invitations. |
| **Viewer** | Lists organizations, switches, lists members and invitations, and leaves. The API does not give this role any organization-management action. |

This table covers organization actions only. It does not describe what each
role may do in other parts of segmnt, such as projects or API keys.

## List and switch organizations

- **List your organizations.** The list shows each organization, your role in
  it, and the organization this session acts as.
- **Switch.** Send the organization ID to make this session act as that
  organization. If you are not a member of it, you get `403` with the code
  `not_member`.

## Members

- **List members.** Every role except billing can read the list. The answer
  includes the member count.
- **Change a role.** Owners and admins can change roles. An admin cannot change
  an owner or make someone an owner. The organization always keeps at least one
  owner. A new role applies from the member's next request. If you send the
  role the member already has, nothing changes and you get `200`.
- **Remove a member.** Owners and admins can remove members. The member's
  account and the organization's API keys stay. To remove yourself, leave the
  organization instead.
- **Leave.** Every role can leave, except the last owner.

## Invite a person

1. **Send the invitation.** Owners and admins send the e-mail address and the
   role. Only an owner can invite someone as an owner.
2. **The person gets an e-mail.** The link is valid for 7 days.
3. **The person accepts.** The person must be signed in with the same e-mail
   address the invitation was sent to. They send the token from the e-mail to
   the accept route. This session then acts as the organization they joined.
   If they already belong to the organization, the answer says so with
   `alreadyMember: true`.

## Manage invitations

- **List invitations.** The list shows pending invitations, newest first. Send
  `status=all` to also see accepted, revoked and expired invitations. Every role
  except billing can read the list.
- **Resend.** Sends a new link and restarts the 7 days. The old link stops
  working. You can resend only a pending invitation that has not expired.
- **Revoke.** The link stops working at once. You can revoke only a pending
  invitation.

The API does not list which roles may resend or revoke. If your role cannot do
it, the answer is `403` with the code `forbidden`.

## Endpoints

| Method and path | What it does |
| --- | --- |
| `GET /v1/organizations` | List your organizations and the one this session acts as. |
| `POST /v1/session/organization` | Switch this session to another organization. |
| `GET /v1/organization/members` | List the members and the seat count. |
| `PATCH /v1/organization/members/{userId}` | Change a member's role. |
| `DELETE /v1/organization/members/{userId}` | Remove a member. |
| `POST /v1/organization/leave` | Leave the organization this session acts as. |
| `GET /v1/organization/invitations` | List invitations. Add `status=all` for all of them. |
| `POST /v1/organization/invitations` | Invite a person by e-mail with a role. |
| `POST /v1/organization/invitations/{invitationId}/revoke` | Revoke a pending invitation. |
| `POST /v1/organization/invitations/{invitationId}/resend` | Send a pending invitation again. |
| `POST /v1/invitations/accept` | Accept an invitation with the token from the e-mail. |

## Errors

| Status | Code | Meaning |
| --- | --- | --- |
| `400` | `invalid_request` | A required field is missing or not valid. |
| `400` | `invalid_role` | The role is not one of the five roles. |
| `403` | `forbidden` | Your role cannot do this action. |
| `403` | `owner_required` | Only an owner can do this action. |
| `403` | `owner_immutable` | An admin tried to change an owner. |
| `403` | `not_member` | You are not a member of that organization. |
| `403` | `banned_account` | Your account cannot do this action. |
| `403` | `invitee_unavailable` | The address cannot be invited. |
| `404` | `not_found` | The member or invitation does not exist in this organization. |
| `409` | `last_owner` | The organization must keep one owner. |
| `409` | `use_leave` | You tried to remove yourself. Use leave instead. |
| `409` | `already_member` | The person already belongs to the organization. |
| `409` | `invite_exists` | A pending invitation for this e-mail address already exists. |
| `409` | `conflict` | The member changed meanwhile. Reload and try again. |

For the error format, see [Errors](/errors).

## Where to go next

- [Accounts, projects, API keys and domains](/accounts-and-projects) — projects, keys and domains.
- [Plans and payment](/billing) — the plan for the account.
- [Errors](/errors) — every error code and what to do about it.
