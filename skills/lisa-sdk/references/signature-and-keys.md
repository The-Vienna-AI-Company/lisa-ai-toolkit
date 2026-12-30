# Signature and keys

At the end your server accepts LISA's calls and refuses all others.

Before: [an Action](write-an-action.md).

## The values your server needs

| Value | Where you get it | Variable in the examples |
|---|---|---|
| Provider code | your app | in the config |
| Verification key and its id | the app page, or `GET /api/partner/signing-key` on the LISA host | `LISA_VERIFY_KEY`, `LISA_KEY_ID` |
| Environment of that key | `sandbox` for preview LISA, `production` for production LISA | `LISA_ENVIRONMENT` |
| App key, for calls to LISA | the app page, one per environment | `LISA_APP_KEY` |

The LISA addresses are `https://preview.app.lisa.aicompany.at` (sandbox) and
`https://app.lisa.aicompany.at` (production).

The SDK never fetches a key by itself. An empty key, provider code or app key throws where the
thing is created, and names the option.

## Set up the check

1. Give the handler your keys. It checks every message before anything else.

```ts
export const manifest = () =>
  buildManifest(app, { actions: [stockLookup, stockReport] });

export const handle = createRequestHandler({
  app,
  verificationKeys: [
    {
      keyId: env("LISA_KEY_ID"),
      publicKey: env("LISA_VERIFY_KEY"),
      environment: lisaEnvironment(),
    },
  ],
  actions: [stockLookup, stockReport],
  onEvent: (event) => {
    console.log("store the event", event.type, event.eventId);
  },
});
```

2. Check the server. Run `npx @vaic/lisa-cli publish`. You see `Your sandbox server passed.` LISA sends one
   request with a right signature and one with a wrong one.

The environment of a call is the environment of the key that verified it. The host name takes no
part. A message that names another environment is refused.

| Case | Status you answer |
|---|---|
| wrong, missing or old signature, unknown key id | `403` |
| the account token of the person is rejected | `401` |

Never answer a wrong signature with `401`: LISA then asks the person to sign in again.

## A message sent again

A signed message stays valid for 5 minutes, so somebody who recorded one can send it again. For a
change, apply each `executionId` once. For a read, refusing a repeat is your task: `webhookId` in
the context is unique for each message and signed. Remember it for 10 minutes in a store that all
your servers share, and answer `failure("conflict", { effect: "none" })` for one you know.

## Two environments on one server

Give one key for each environment, and both addresses in `app.environments`.

```js
verificationKeys: [
  { keyId: sandboxKeyId, publicKey: sandboxKey, environment: "sandbox" },
  { keyId: productionKeyId, publicKey: productionKey, environment: "production" },
],
```

## When LISA replaces its key

LISA tells your admins. Add the new key next to the old one. After a planned replacement, remove
the old key when its `validUntil` has passed. After an incident, your server refuses LISA until the
new key is configured. See
the contract, section 5.5.

## Your own request handling

`createSignatureVerifier` is the check alone. Give it the headers and the raw body bytes. Create one
verifier for each environment. See
[`createSignatureVerifier`](sdk.md#createsignatureverifier). Without the SDK, see
[without the SDK](without-the-sdk-server.md).

## Developer key

`LISA_DEVELOPER_KEY` (`lisa_dk_…`) is for the command `lisa` and the developer routes. It is not
for your server. The command reads it from the environment only and never writes or prints it. It
does not read `.env` files.

## Lifecycle events

`onEvent` gets events such as `installed`, `uninstalled` and `erasure_requested`. Return only after
you stored the event: LISA does not send it again. Ignore an `eventId` you have handled. Events come
in any order. On `uninstalled`, delete the account tokens of that installation. The types are in
[`TLisaEvent`](sdk.md#tlisaevent) and
the contract, section 5.3.
