# Errors and outcomes

The meaning of each code is in the contract, section 6.

## Error codes of an execution

| Code | Who reports it |
| --- | --- |
| `auth_expired` | your server, or LISA |
| `blocked` | LISA only |
| `conflict` | your server, or LISA |
| `forbidden` | your server, or LISA |
| `invalid_input` | your server, or LISA |
| `invalid_response` | LISA only |
| `not_found` | your server, or LISA |
| `partner_error` | LISA only |
| `permission_denied` | LISA only |
| `quota_exceeded` | your server, or LISA |
| `rate_limited` | your server, or LISA |
| `timeout` | LISA only |
| `transport_error` | LISA only |
| `unauthorized_config` | your server, or LISA |
| `unavailable` | your server, or LISA |

## Outcomes of an execution

LISA decides the outcome.

- `failed`
- `not_executed`
- `succeeded`
- `unknown`

## Attachments LISA refuses

LISA reports these.

- `attachment_host_not_allowed`
- `attachment_name_invalid`
- `attachment_too_many`
- `attachment_type_mismatch`
- `attachment_url_invalid`

## Refusals of a call your server makes to LISA

The `status` of `createLisaClient`. LISA reports these; the SDK adds `unreachable` and `unexpected_answer`.

- `bad_request`
- `forbidden`
- `installation_inactive`
- `installation_not_found`
- `kind_not_declared`
- `not_saved`
- `person_not_found`
- `rate_limited`
- `scope_missing`
- `scope_not_allowed`
- `too_large`
- `unauthorized`
- `unavailable`
- `unknown_job`
- `urgent_not_approved`

## Refusals of a chat file download

`downloadChatFile` reports these.

- `expired`
- `too_large`
- `unavailable`

## Refusals of the developer routes

LISA reports these to the command `lisa` and to your own requests with a developer key.

| Status | Meaning |
| --- | --- |
| `animated` | The picture is animated. |
| `app_not_found` | Your organization has no app with this code. A person of the team creates it in LISA. |
| `bad_request` | LISA cannot read the request. |
| `draft_changed` | The stored draft is not the one you started from: someone saved another one. |
| `draft_not_json` | The manifest of the draft is not JSON. |
| `draft_of_another_app` | The provider code of the manifest is not the code of this app. |
| `draft_unavailable` | LISA cannot read the stored draft. Save it again. |
| `forbidden` | The person who created the developer key does not have the team role this call needs. |
| `invalid_cursor` | The cursor does not belong to this list, app, period and filters. Start from the first page. |
| `invalid_period` | A day does not exist, or --to is before --from. |
| `invalid_provider_code` | The provider code is not valid. |
| `manifest_too_large` | The manifest, or the draft with its files, is too large. |
| `method_not_allowed` | LISA does not take this method on this address. |
| `no_draft` | The app has no saved draft. |
| `not_found` | LISA has no such address. |
| `not_that_type` | The file is not an image of the declared type. |
| `period_not_kept` | Single calls of that time are no longer kept. |
| `period_too_long` | The period is too long: 31 days, for failures 7. |
| `rate_limited` | LISA's limit for this call is reached. |
| `read_too_large` | The read takes too long. Narrow the period or add a filter. |
| `release_changed` | A stored file of the release is not the content that was recorded. LISA staff have to look. |
| `release_not_found` | The app has no release with this version. |
| `release_unavailable` | LISA cannot read a stored file of the release. |
| `request_installed` | The organization has installed the app, so its approval cannot be declined. |
| `request_not_found` | The app has no install request with this id. |
| `request_withdrawn` | The organization has withdrawn this install request. |
| `signature_check_unavailable` | LISA cannot sign or send at the moment. |
| `too_large` | The request is larger than LISA takes. |
| `unauthorized` | LISA does not accept the developer key: it is unknown, revoked or expired, or its creator is no developer of the team any more. |
| `unavailable` | LISA cannot serve the call at the moment. Try again. |
| `wrong_dimensions` | Wrong size in pixels: a logo is square, 256 to 2,048; a screenshot has a longer side of 640 to 2,560. |
