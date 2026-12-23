---
name: xrift-public-api
description: Guide for using the XRift Public API v1 (REST) with an API key. Covers authentication, scopes, pagination and validation rules, rate limits, reading data (worlds, users, instances, marketplace items, events, your online friends, your avatars, platform stats), creating instances, and switching your avatar. Use when building bots, dashboards, or external tools that fetch XRift data, open XRift instances (rooms), or change the user's avatar.
---

# XRift Public API Guide

A guide for reading XRift data, creating instances, and switching avatars from external tools (bots, dashboards, scripts, websites) through the Public API v1.

## References

- [API Reference](references/api-reference.md) - Every endpoint with parameters, response shapes, and errors
- [Code Templates](references/code-templates.md) - Ready-to-use `fetch` examples: a small client, pagination, recurring events, creating an instance, switching avatars, error handling

## Critical Rules

1. **Never hardcode API keys** — Read the key from an environment variable or a secret store. Never commit it, never ship it in browser code (anyone can read it there), and never paste it into logs or chat.
2. **Request only the scopes you need** — Each endpoint requires one scope. A missing scope returns `403`. `write:` scopes let the key change things as its owner, so add them only when the tool needs them.
3. **Respect the rate limit** — 1,000 requests per hour per API key by default. On `429`, wait for `Retry-After` seconds if that header is present (per-user write limits), otherwise until `X-RateLimit-Reset`. Don't poll in tight loops.
4. **URL-encode event IDs** — Occurrences of recurring events have IDs like `{seriesId}::{ISO time}`, which contain `:`. Always pass IDs through `encodeURIComponent`.
5. **Send only valid integers for `limit` / `offset` on marketplace and event endpoints** — `1.5`, `1e2`, `0x10`, or `limit=0` return `400`. `limit` above 50 is treated as 50.
6. **Set the visibility explicitly when creating an instance** — `POST /instances` with only a `worldId` creates a **public** instance that is listed to everyone on XRift. If the user didn't say who should be able to join, ask before creating it.
7. **Write only when the user asked for it** — `POST /instances` and `PATCH /avatars/...` are the only write operations covered here, and both are visible to other people. Don't call them to "test" a key; use a `GET` endpoint for that. Don't blindly retry `POST /instances` after a timeout: it isn't idempotent, and each success creates another instance.
8. **Always send the `Authorization` header to `GET /worlds/popular`** — Without it the request still succeeds, but `period` is ignored and only 4 fields per world come back.
9. **Upload worlds and items with `@xrift/sdk`** — See the `xrift-sdk` skill. Uploads are not covered by this guide.

## Overview

**Base URL**: `https://api.xrift.net/api/public/v1`

All responses are JSON. Lists are wrapped as:

```json
{
  "data": [ ... ],
  "pagination": { "total": 99, "limit": 20, "offset": 0 }
}
```

Single resources are wrapped as `{ "data": { ... } }`. Errors are `{ "error": "message" }`.

## Authentication

Send the token in the `Authorization` header.

| Method | Header | Use case |
|---|---|---|
| API key | `Authorization: Bearer xrift_sk_xxx` | Third-party tools (scoped + rate limited) |
| CLI token | `Authorization: Bearer xrf_xxx` | XRift CLI / internal tools (all scopes, no rate limit) |

API keys are created on the [XRift settings page](https://app.xrift.net/settings). Choose scopes and an optional expiry when creating the key. The raw key is shown only once.

## Scopes

| Scope | Endpoints |
|---|---|
| `read:worlds` | `GET /worlds`, `/worlds/search`, `/worlds/popular`, `/worlds/:id`, `/worlds/:id/stats`, `/users/:id/worlds` |
| `read:users` | `GET /users/search`, `/users/:id` |
| `read:instances` | `GET /instances`, `/instances/:id`, `/worlds/:id/instances` |
| `read:marketplace` | `GET /marketplace/items`, `/marketplace/items/search`, `/marketplace/items/:id` |
| `read:events` | `GET /events`, `/events/:id` |
| `read:friends` | `GET /friends/online` |
| `read:avatars` | `GET /avatars`, `/avatars/active`, `/avatars/:id` |
| `write:instances` | `POST /instances` |
| `write:avatars` | `PATCH /avatars/:id/activate`, `/avatars/activate-default` |
| (none) | `GET /stats` — any valid key works |

## Endpoint Summary

| Endpoint | What it returns or does |
|---|---|
| `GET /worlds` | Public worlds |
| `GET /worlds/search?q=` | Worlds matching a keyword |
| `GET /worlds/popular?period=` | Popularity ranking (`all` / `week` / `month`) |
| `GET /worlds/:id` | World details |
| `GET /worlds/:id/stats` | Visit counts |
| `GET /worlds/:id/instances` | Public instances of a world |
| `GET /users/search?q=` | Users by display name |
| `GET /users/:id` | Public profile |
| `GET /users/:id/worlds` | A user's public worlds |
| `GET /instances` | Public instances (optionally `?worldId=`) |
| `GET /instances/:id` | Instance details |
| `POST /instances` | Creates an instance owned by the key owner (`201`) |
| `GET /marketplace/items` | Items on the marketplace (`sort`, `ownerId`) |
| `GET /marketplace/items/search?q=` | Marketplace search |
| `GET /marketplace/items/:id` | Item details |
| `GET /events?from=&to=` | Events in a period (recurring events expanded) |
| `GET /events/:id` | Event or a single occurrence |
| `GET /friends/online` | The key owner's friends who are online, and where they are |
| `GET /avatars` | The key owner's avatars |
| `GET /avatars/active` | The avatar in use (`data: null` = default avatar) |
| `GET /avatars/:id` | One of the key owner's avatars |
| `PATCH /avatars/:id/activate` | Switches to that avatar |
| `PATCH /avatars/activate-default` | Switches back to the default avatar |
| `GET /stats` | Platform totals |

See [API Reference](references/api-reference.md) for full details.

## Pagination

- `limit` defaults to 20, maximum 50. `offset` defaults to 0.
- `GET /friends/online` and `GET /avatars` are not paginated.
- Use `pagination.total` to know when to stop. Stop when `offset + data.length >= total` or when a page comes back empty.
- Marketplace and event endpoints reject malformed `limit` / `offset` with `400`. World, user, and instance endpoints silently fall back to defaults instead — still send valid integers everywhere.

## Concepts Worth Knowing

### Marketplace

- Only public items that passed review are returned. Private items and items under review are `404` even with the owner's key.
- "Items by this creator" is `GET /marketplace/items?ownerId={userId}`. There is no `/users/:id/items`.
- An `ownerId` that doesn't exist returns an empty list, not `404`.
- The marketplace is organized by listing type (`/marketplace/items`). Other listing types may be added later under `/marketplace/...`.

### Events

- `from` and `to` (ISO 8601, at most 366 days apart) are required for `GET /events`.
- Recurring events are expanded into occurrences within the period. Each occurrence has `id = "{seriesId}::{original start ISO}"` and a `seriesId` field. One-off events have a plain `id` and no `seriesId`.
- `GET /events/{occurrenceId}` returns that occurrence (its own time, plus "this occurrence only" edits). `GET /events/{seriesId}` returns the series with the first occurrence's time. Cancelled occurrences and times not in the series return `404`.
- `status` (`upcoming` / `live` / `ended` / `cancelled`) is computed at request time.

### Friends

- `GET /friends/online` returns the **API key owner's** friends who are online right now. Offline friends, pending requests, and banned users are not included. There is no pagination (`{ "data": [...] }` only).
- Location (`instanceId`, `instanceName`, `worldId`, `worldName`) is shown only when the friend is in a public instance of a public world. A friend in a private instance or a private world is included only if they opted in to "show me as online in private", and then with the location set to `null`. A friend who is online but not in any instance is also included with `null` location. Always handle `null` location.
- Friends' whereabouts are shared with the key owner only. Don't post them anywhere public (a public channel, a website) without the friends' consent.
- To follow friends over time, poll every few minutes at most, not every few seconds — the rate limit is shared with every other request made with the key.

### Instances

- Instances are deleted automatically 5 minutes after everyone leaves, so a saved instance ID can later return `404`. Only XRift Plus permanent instances stay.
- The URL people open to join is `https://app.xrift.net/instance/{id}`.

### Creating Instances

- The key owner becomes the instance owner. Only `worldId` is required; the world must have a version that passed review (`409` otherwise).
- Pick who can join with these combinations:

| Goal | Send |
|---|---|
| Public (listed, anyone can join) | `isPublic: true` |
| Unlisted (anyone with the URL can join, guests included) | `isPublic: false` |
| Unlisted, registered users only | `isPublic: false, allowGuests: false` |
| The owner's friends only | `joinPolicy: "friends"` |
| Members of a group only | `joinPolicy: "group", groupId` (the key owner must be an owner or admin of the group) |

- With `joinPolicy: "friends"` or `"group"`, `isPublic` and `allowGuests` are always `false`, whatever you send.
- An instance nobody joins is deleted after about 5 minutes, just like one that everyone left. Create it right before it's needed and share the URL immediately.
- Limit: 10 creations per 10 minutes **per user**, separate from the hourly limit. More API keys don't raise it, and CLI tokens are limited too.

### Avatars

- Only the key owner's own avatars are visible. Someone else's avatar ID returns `404`.
- `GET /avatars/active` returning `data: null` is a normal state (the default avatar is in use), not an error.
- Switching while the owner is in an instance changes the avatar for everyone there immediately.
- An avatar whose `versionStatus` is `unsupported` can't be activated (`400`), and its `vrmUrl` is `null`.
- Limit: 5 switches per minute **per user**, `activate` and `activate-default` combined, CLI tokens included.

## Common Errors

| Status | Meaning |
|---|---|
| 400 | Invalid query parameter or request body (message says which one) |
| 401 | Missing, malformed, invalid, deactivated, or expired token |
| 403 | Missing scope — `Insufficient scope. Required: read:xxx`. Also a banned account (`Account is banned`), or no free permanent instance slot (`code: "PERSISTENT_LIMIT_EXCEEDED"`) |
| 404 | Resource doesn't exist or isn't visible |
| 409 | Not ready yet: the world hasn't passed review, or the avatar hasn't finished uploading |
| 429 | Rate limit exceeded (hourly limit, or a per-user write limit) |

Validation messages on marketplace and event endpoints are in Japanese (for example `limit は 1 以上の整数を指定してください`). Branch on the status code, not the message text.

## Rate Limiting

- 1,000 requests per hour per API key by default (fixed one-hour window). CLI tokens are not limited.
- Read the actual limit from `X-RateLimit-Limit` rather than assuming 1,000.
- Headers on API key requests: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (Unix timestamp, seconds).
- Write operations have extra per-user limits that also apply to CLI tokens: creating instances (10 per 10 minutes) and switching avatars (5 per minute). Their `429` carries `Retry-After` (seconds). `X-RateLimit-Reset` is present on the same response but refers to the hourly limit, so check `Retry-After` first.

## Related Resources

- [XRift Documentation: Public API v1](https://xrift-docs.vercel.app/public-api/v1)
- `xrift-sdk` skill — uploading worlds and items
