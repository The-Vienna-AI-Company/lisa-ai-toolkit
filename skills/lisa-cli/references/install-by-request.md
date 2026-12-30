# Install by request

At the end your app can be installed only by the organizations you approved, and your server
answers their requests.

Before: your app has a published version, and you have `LISA_URL` and `LISA_DEVELOPER_KEY`
([publishing without the SDK](without-the-sdk-publishing.md)).

## What the mode is

An app is `open` or `by_request`. An open app is the default: every organization can install it. An
app by request is seen by every organization in the catalogue, but its admin must ask you first.

A person of your team (admin or owner) sets the mode in LISA; a developer key cannot. When you
switch to `by_request`, organizations that already installed the app keep it. When you switch to
`open`, every organization can install it, and the requests are kept as history.

| Step | Who | What happens |
|---|---|---|
| 1 | your team | sets `by_request`. The list of organizations is empty |
| 2 | admin of an organization | sees the app and asks, with a note of 10 to 300 characters |
| 3 | your team or your server | approves or declines |
| 4 | admin of the organization | after an approval, installs the app as usual |

You learn of an organization only when it asks, or when it has installed your app. You see its
identifier (the `organizationId` your app is given in calls and events), its name and its note. You
see no person. A request, the later installation, its calls and its events all carry the same
`organization.id`, so you can match them.

An approval stays: an update, a rollback and a new install after an uninstall need no new request.
After a decline the organization can ask again after 7 days. You can turn a decline into an
approval at any time. You can decline an approved request only while the organization has not
installed the app.

A person of your team does the same in LISA. Members read the requests; admins and owners decide.
They are told about a new request by a LISA notification.

## List the requests

```sh
curl -X POST "$LISA_URL/api/partner/developer/install-requests" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  -d '{"providerCode":"acme_parts","state":"pending","limit":50}'
```

| Field of the request | Holds |
|---|---|
| `providerCode` | your app |
| `state` | optional: `pending`, `approved`, `declined` or `withdrawn`; without it, all |
| `limit` | optional, 1 to 100, default 50 |
| `cursor` | optional: `nextCursor` of the page before, with the same `state` |

The answer is `200` with `items`, newest first, and `nextCursor` (`null` on the last page):

```json
{
  "items": [
    {
      "requestId": "0b0e5e7a-8a4f-4a55-9c55-2d6f4f0c9a11",
      "organization": { "id": "q3T…", "name": "North Motors" },
      "state": "pending",
      "note": "Our customer number is 4711.",
      "requestedAt": "2026-12-30T09:12:44.120Z",
      "decidedAt": null,
      "declineReason": null
    }
  ],
  "nextCursor": null
}
```

| HTTP | `status` | When | What you do |
|---|---|---|---|
| 400 | `invalid_cursor` | the cursor is not of this list | start without a cursor |
| 404 | `app_not_found` | the app is not one of your organization | check the code and the key |
| 429 | `rate_limited` | over 60 reads a minute (per key, and per app) | wait for `retry-after` |
| 503 | `unavailable` | LISA cannot serve the call | try again |

## Answer a request

Only the key of an admin or owner of your team decides. LISA checks the role of the person who
created the key at the time of the call.

```sh
curl -X POST "$LISA_URL/api/partner/developer/install-request-decide" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  -d '{"providerCode":"acme_parts","requestId":"0b0e5e7a-8a4f-4a55-9c55-2d6f4f0c9a11","decision":"declined","reason":"We have no customer number 4711."}'
```

| Field of the request | Holds |
|---|---|
| `providerCode` | your app |
| `requestId` | from the list |
| `decision` | `approved` or `declined` |
| `reason` | optional, up to 300 characters, only for `declined`; the admins of the organization see it |

The answer is `200` with `request`, in the form of an item of the list. Sending the same decision
again answers `200` and changes nothing. The admins of the organization are told of a new decision
by a LISA notification.

| HTTP | `status` | When | What you do |
|---|---|---|---|
| 403 | `forbidden` | the person who created the key is no admin of the team | use the key of an admin |
| 404 | `app_not_found` | the app is not one of your organization | check the code and the key |
| 404 | `request_not_found` | no such request of this app | read the list again |
| 409 | `request_withdrawn` | the organization took the request back | nothing |
| 409 | `request_installed` | you declined, and the organization has the app installed | nothing |
| 429 | `rate_limited` | over 1,000 decisions of the app in an hour | wait for `retry-after` |
| 503 | `unavailable` | LISA cannot serve the call | try again |

Both routes also answer the refusals that every route answers
([publishing without the SDK](without-the-sdk-publishing.md#refusals-of-every-route)). The body
limit is 1,000 bytes for the list and 4 KiB for a decision.
