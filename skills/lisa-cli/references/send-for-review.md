# Send for review

At the end your draft is saved in LISA and waits for a person of your team to send it.

Before: [the quickstart](quickstart.md). Your server runs at the sandbox address of the config,
with the [keys](../../lisa-sdk/references/signature-and-keys.md).

## Save the draft

1. Check the app. You see `LISA accepts it.` or each problem with its path.

   ```sh
   npx @vaic/lisa-cli check
   ```

2. Save the draft. You see these steps, each only when the one before passed.

   ```sh
   npx @vaic/lisa-cli publish
   ```

| Step | What happens |
|---|---|
| Check the manifest | a local check, then LISA's check; nothing is kept |
| Upload pictures | only when LISA does not have the logo or a screenshot |
| Save the draft | one draft per app |
| Check the saved draft | every check of registration |
| Check your server | LISA sends a signed request to your sandbox server |

3. A person of your team with the admin role sends the draft to review in LISA. A developer key
   cannot send.

## A draft somebody else saved

The command replaces only the draft it saved last. When a colleague saved another, you see
`draft_changed` with who and when. Run with `--overwrite` to replace it.

When LISA's answer is lost, the command reads the draft back and compares it. When it cannot say,
run the command again.

## What the local check refuses

| Code | Meaning |
|---|---|
| `action_type_not_set`, `action_data_leaves_eu_not_set` | an imported Action without `type` or `dataLeavesEu` |
| `placeholder_text` | a text still starts with `Replace:` or `Ersetzen:` |
| `picture_file_missing` | a logo or screenshot file is not there |
| `picture_wrong_format` | not PNG, JPEG or WebP, or the extension does not match |
| `picture_too_large` | more than 1,500,000 bytes |
| `too_many_screenshots` | more than five |
| `view_file_missing`, `view_file_unused` | the views folder and the Actions do not match |
| `view_file_too_large`, `too_many_view_files` | more than 100,000 bytes, or more than 50 files |

LISA also checks what only it knows: verified domains, quotas and the version number.
`release.version` must be higher than every version sent before.

## Look at what LISA holds

| Command | Shows |
|---|---|
| `npx @vaic/lisa-cli apps` | your team's apps and their releases |
| `npx @vaic/lisa-cli draft` | the saved draft |
| `npx @vaic/lisa-cli pull <version>` | a sent release as a project, without the code of your server |
| `npx @vaic/lisa-cli manifest` | the manifest that would be sent |
| `npx @vaic/lisa-cli pictures` | uploads the logo and screenshots; 20 uploads per app in 24 hours |

All options are in [commands](commands.md). The answers of LISA are in
[errors](../../lisa-sdk/references/errors.md).

## Without the command

`buildManifest` builds and checks the manifest in your own code. You then write `provider.logo` and
the `sha256` of every view yourself. See [`buildManifest`](../../lisa-sdk/references/sdk.md#buildmanifest). To
send it with `curl`, see [without the SDK](without-the-sdk-publishing.md).

The states of a release are in
the registry page.
