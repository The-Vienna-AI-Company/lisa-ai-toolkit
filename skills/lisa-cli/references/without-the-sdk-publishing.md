# Publishing without the SDK

At the end you have a draft of your app saved in LISA, sent with `curl`.

Before: a person of your team creates the app and a developer key in LISA. Set `LISA_URL` and
`LISA_DEVELOPER_KEY`. The rules are in the contract.

## Refusals of every route

The body is `{"status":"…"}`. The meaning of each value is also in
[errors](../../lisa-sdk/references/errors.md#refusals-of-the-developer-routes).

| HTTP | `status` | When | What you do |
|---|---|---|---|
| 401 | `unauthorized` | no key, or a key that is wrong, revoked or expired, or whose creator is no developer of the team any more | use a valid developer key |
| 404 | `app_not_found` | the app is not one of the key's organization (not on `manifest-check` and `apps`) | check the code and the key |
| 429 | `rate_limited` | a limit is reached | wait for the seconds in `retry-after` |
| 503 | `unavailable` | LISA cannot serve the call | try again |
| 413 | `too_large` | the body is over 1 MiB on `manifest-check`, 5,000,000 bytes on `draft-save`, about 5,000,000 on `picture`, 1,000 bytes elsewhere | send less |
| 400 | `bad_request` | the body is not JSON, or a field is missing or wrong | fix the request |
| 405 | `method_not_allowed` | another method | use the method of the call |

## Save a draft with curl

You need a `manifest.json` ([all fields](manifest.md)), a `logo.png` and `jq`. Put the SHA-256 of the logo in
`provider.logo.sha256`. All calls are in developer-routes.sh.

1. Check the manifest. You get `valid`, with `warnings` or `issues`.

```sh
curl -X POST "$LISA_URL/api/partner/developer/manifest-check" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  --data-binary @manifest.json
```

| HTTP | Body | When | What you do |
|---|---|---|---|
| 200 | `valid: true`, `warnings` | LISA accepts the manifest | go on |
| 200 | `valid: false`, `issues` | the manifest breaks a rule | fix each issue |
| 200 | `refusal: "release_exists"` | this version is already a release | raise `release.version` |
| 200 | `refusal: "version_not_higher"`, `highestVersion` | a release has this version or a higher one | use a higher version |
| 200 | `refusal: "provider_owner_mismatch"` | the code belongs to another organization | use your app's code |
| 200 | `refusal: "provider_code_reserved"` | the code is reserved | use another code |
| 200 | `refusal: "setup_url_host_not_verified"` or `"screen_url_host_not_verified"`, `hosts` | a page is on a domain you did not verify | verify the domain in LISA |
| 200 | `refusal: "permission_code_taken"` or `"permission_code_invalid"`, `codes` | a permission code cannot be used | change the code |
| 200 | `refusal: "unavailable_platform"`, `codes` | an Action names a platform that LISA does not offer | remove it |
| 200 | `refusal: "picture_unusable"` or `"picture_expired"` | a picture cannot be used, or its upload is no longer kept | upload it again |

A refusal of a `200` answer also has `valid: false`.

2. Upload the logo. You get `sha256`, `mediaType`, `width` and `height`.

```sh
jq -n --arg data "$(base64 < logo.png | tr -d '\n')" \
  '{providerCode: "acme_parts", mediaType: "image/png", bytesBase64: $data}' |
  curl -X POST "$LISA_URL/api/partner/developer/picture" \
    -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
    -H "content-type: application/json" \
    --data-binary @-
```

| HTTP | `status` | When | What you do |
|---|---|---|---|
| 400 | `invalid_provider_code` | the code is not valid | fix `providerCode` |
| 400 | `not_that_type`, `animated` | the file is not a still image of `mediaType` | send another file |
| 400 | `wrong_dimensions`, `width`, `height` | wrong size in pixels | resize it |
| 413 | `too_large` | the picture is too large | make it smaller |

3. Save the draft. You get `saved` and `replaced`. `overwrite` replaces any stored draft.

```sh
jq -n --rawfile manifest manifest.json \
  '{providerCode: "acme_parts", manifest: $manifest, cards: [], overwrite: true}' |
  curl -X POST "$LISA_URL/api/partner/developer/draft-save" \
    -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
    -H "content-type: application/json" \
    --data-binary @-
```

The answer of a saved draft:

| Field | Holds |
|---|---|
| `saved` | `sha256`, `savedAt`, `savedBy` (`profileId`, `name`) of the stored draft |
| `replaced` | the same three fields of the draft it replaced, or `null` |

A draft may also carry `samples`: a list of `{ "actionCode": "stock_lookup", "content": "..." }`,
where `content` is the text of the samples file. Leave the field out when you have none.
`draft-read` and `release-read` answer them as `samples`. Made-up data only: LISA staff read them.
A sample that does not fit its Action is refused when the version is sent or checked, with
`invalid_samples`.

Without `overwrite`, send `expectedSha256`: the `sha256` you started from, or `null` for none.

| HTTP | `status` | When | What you do |
|---|---|---|---|
| 409 | `draft_changed`, `savedAt`, `savedBy` | another draft is stored | read it, then save with its `sha256` |
| 404 | `no_draft` | you sent a `sha256` and no draft is stored | send `expectedSha256: null` |
| 400 | `draft_not_json`, `draft_of_another_app` | the manifest is not JSON, or has another code | fix the manifest |
| 413 | `manifest_too_large` | the manifest, or the draft with its cards, is too large | make it smaller |

4. Check the draft, then your server. You get `valid`; then `passed` and `environment`.

```sh
curl -X POST "$LISA_URL/api/partner/developer/draft-check" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  -d '{"providerCode":"acme_parts"}'
```

| HTTP | Body | When | What you do |
|---|---|---|---|
| 200 | `valid: true`, `warnings` | the draft passes | go on |
| 200 | `valid: false`, with `issues` or `refusal` | as for `manifest-check`; also `refusal: "quota_exceeded"` or a `card_…` value | fix what it names |
| 404 | `status: "no_draft"` | the app has no saved draft | save one |
| 503 | `status: "draft_unavailable"` or `"draft_changed"` | LISA cannot read the stored draft | save it again |

```sh
curl -X POST "$LISA_URL/api/partner/developer/signature-check" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  -d '{"providerCode":"acme_parts"}'
```

| HTTP | Body of `signature-check` | When | What you do |
|---|---|---|---|
| 200 | `passed: true`, `environment` | your server accepts a right signature and refuses a wrong one | go on |
| 200 | `passed: false`, `ending`, `environment`, `message`, sometimes `httpStatus` | the check failed | read `message`, fix your server |
| 200 | `valid: false`, `issues` | the stored manifest breaks a rule | fix and save again |
| 404 | `status: "no_draft"` | the app has no saved draft | save one |
| 503 | `status: "draft_unavailable"` or `"draft_changed"` | LISA cannot read the stored draft | save it again |
| 503 | `status: "signature_check_unavailable"` | LISA cannot sign or send now | try again |

5. See your apps, and read the draft back.

```sh
curl "$LISA_URL/api/partner/developer/apps" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY"
```

```sh
curl -X POST "$LISA_URL/api/partner/developer/draft-read" \
  -H "authorization: Bearer $LISA_DEVELOPER_KEY" \
  -H "content-type: application/json" \
  -d '{"providerCode":"acme_parts"}'
```

`GET apps` answers `200` with:

| Field | Holds |
|---|---|
| `apps[]` | `providerCode`, `name`, `suspended`, `draft`, `draftVersion`, `installedOrganizations`, `newestRelease`, `nextVersion`, `send` |
| `apps[].draft` | `null`, or `sha256`, `savedAt`, `savedBy` |
| `apps[].draftVersion` | the version written in the saved draft, or `null` |
| `apps[].installedOrganizations` | how many organizations have the app installed now, for example `2` |
| `apps[].newestRelease` | `null`, or `releaseId`, `version`, `statusCode` |
| `apps[].send` | `allowed`, `reasons`: what stops a send |
| `releases` | `total`, `items[]` |
| `releases.items[]` | `releaseId`, `providerCode`, `providerName`, `version`, `statusCode`, `registeredAt`, `failedBlockingChecks`, `warnings`, `remarks`, `mayPublish`, `mayWithdraw` |

For example, an app with a saved draft of `1.1.0` that two organizations have installed answers
`"draftVersion": "1.1.0", "installedOrganizations": 2`.

`?limit=` (1 to 50, default 20) and `?offset=` page the releases. Another value is `400 bad_request`.

`draft-read` answers `200` with `manifest`, `cards`, `sha256`, `savedAt` and `savedBy`. It refuses
with `404 no_draft`, and with `503 draft_unavailable` or `503 draft_changed` when LISA cannot read
the stored draft.

A person of your team then sends the draft to review in LISA.
