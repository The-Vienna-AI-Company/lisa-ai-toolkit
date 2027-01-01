# Write an Action

At the end you have an Action that LISA can call, served by your own server.

Before: [the quickstart](../../lisa-cli/references/quickstart.md).

## Describe the Action

1. Write it with `defineAction`. Your editor types `input` from `inputSchema`.

```ts
export const stockLookup = defineAction({
  code: "stock_lookup",
  name: { en: "Look up stock", de: "Bestand prüfen" },
  description: "Looks up the stock and price of one spare part by its number.",
  type: "read",
  dataLeavesEu: false,
  inputSchema: {
    type: "object",
    properties: { partNumber: { type: "string", maxLength: 40 } },
    required: ["partNumber"],
    additionalProperties: false,
  },
  outputSchema: {
    type: "object",
    properties: {
      partNumber: { type: "string", maxLength: 40 },
      available: { type: "integer" },
    },
    required: ["partNumber", "available"],
  },
  run: ({ partNumber }) => {
    if (partNumber !== "A-100") {
      return failure("not_found", { effect: "none" });
    }
    return ok({ partNumber, available: 4 });
  },
});
```

2. Choose the `type`. It decides whether LISA asks a person first.

| `type` | Use it for | Person confirms |
|---|---|---|
| `read` | reading | no |
| `change` | altering data | yes |
| `critical` | money, a step you cannot undo, a message to a customer | yes |

3. Declare only what the model and the screen need. `output` is for the model, `display` for the
   screen. LISA drops fields that no schema declares. Every string in an answer schema needs
   `maxLength`, every list `maxItems`.

All fields of an Action are in [the SDK reference](sdk.md#iactiondefinition). The rules
of the schemas are in the contract, section 4.1.

## Make a change safe

`executionId` in the context is the same for every attempt of one call. **Apply a change once per
`executionId`.** The SDK does not do this for you.

A read can also be sent again: a signed message stays valid for 5 minutes. To refuse a repeat,
remember `webhookId` for 10 minutes in a store that all your servers share.

## Answers

`run` returns `ok`, `accepted` or `failure`.

| Function | LISA gets | Use it when |
|---|---|---|
| `ok(output, extras)` | `status: "ok"` | it worked |
| `accepted(jobId)` | `status: "accepted"` | the work takes longer: [long-running Actions](long-running-actions.md) |
| `failure(code, details)` | `status: "error"` | it did not work |

Say `effect: "none"` only when you are sure that nothing was applied. Without it a change ends
`unknown`. Who reports which code is in [errors](errors.md). Your server uses these:

| Code | Meaning |
|---|---|
| `invalid_input` | your own check refuses the input |
| `auth_expired` | the account token is expired or revoked; the person signs in again |
| `unauthorized_config` | a setting is missing or wrong |
| `not_found` | the object does not exist |
| `conflict` | already done, or a version mismatch |
| `forbidden` | your rights refuse this person |
| `quota_exceeded` | a limit on your side is used up |
| `rate_limited` | try again later |
| `unavailable` | you or a system you depend on is down |

The SDK checks your answer before it sends it. When LISA would refuse it, `onError` gets the place
of the fault, and LISA gets `unavailable`.

## An account at your service

When the person signed in at your service, `context.accessToken` holds their token. Check it before
you do any work.

| Transport | When the token is not valid |
|---|---|
| HTTPS | `acceptsAccessToken` returns `false`, or `run` returns `failure("auth_expired", { effect: "none" })`. LISA refreshes the token and calls again |
| MCP | `acceptsAccessToken` returns `false`. An answer of a tool call does not refresh the token |

For the sign-in server itself, use `checkAuthorizationRequest`, `readTokenRequest`,
`verifyPkce` and `tokenResponse` from [the SDK reference](sdk.md). The rules are in
sign-in to a person's account.

## Serve it

4. Describe the app and create the handler. `handle` is a function from a web `Request` to a
   `Response`.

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

The handler takes its paths from `app.environments`. A path your gateway adds in front must be part
of the address. On AWS Lambda, export `toLambdaHandler(handle)`.

5. To run your server with Node, use the `start.mjs` that `npx @vaic/lisa-cli init` wrote. It imports `handle`
   from `server.mjs`.

```js
import { createServer } from "node:http";
import { handle } from "./server.mjs";

const port = Number(process.env.PORT || 8787);

export const server = createServer(async (request, response) => {
  const chunks = [];
  for await (const chunk of request) {
    chunks.push(chunk);
  }
  const answer = await handle(
    new Request(`http://${request.headers.host}${request.url}`, {
      method: request.method,
      headers: request.headers,
      body: chunks.length > 0 ? Buffer.concat(chunks) : undefined,
    }),
  );
  response.writeHead(answer.status, Object.fromEntries(answer.headers));
  response.end(Buffer.from(await answer.arrayBuffer()));
});

server.listen(port, "127.0.0.1", () => {
  console.log(`Your server listens on http://localhost:${port}`);
});
```

6. Run `npx @vaic/lisa-cli dev --server http://localhost:8787/lisa/v1`, with the path of your sandbox address.
   You see the local keys. Set them in another terminal and run `node start.mjs` there. Press "Call
   your server with this input" in the page. You see your answer in the card.

## The config file

The command `lisa` reads `lisa.config.mjs`, `.js` or `.ts` in the current folder. Paths are relative
to it. Its type is [`ILisaProject`](sdk.md#ilisaproject).

```js
import { actions } from "./actions.mjs";

/** @type {import("@vaic/lisa-sdk").ILisaProject} */
export default {
  app: {
    provider: {
      code: "acme_parts",
      name: { en: "Acme Parts", de: "Acme Teile" },
      description: {
        en: "A dealership looks up spare parts and their stock.",
        de: "Das Autohaus sucht Ersatzteile und ihren Bestand.",
      },
      modelDescription: {
        en: "Looks up spare parts and stock.",
        de: "Sucht Ersatzteile und Bestand.",
      },
      dataKinds: ["orders_and_prices"],
      subprocessors: [],
    },
    release: { version: "1.0.0" },
    environments: {
      sandbox: {
        transport: "https",
        url: "https://sandbox.api.acme.example/lisa/v1",
        events: "https://sandbox.api.acme.example/lisa/v1/events",
      },
    },
  },
  actions,
  logo: "./logo.png",
  screenshots: [],
};
```

A `.ts` config needs Node 22.18, or 23.6 or later.

## Category and summary

Give your app a `category` in `app.provider` and each Action a `summary`. Customers filter the
catalogue by category. They read the summary on your app's page; `description` stays the text for
the model.

```js
defineAction({
  code: "stock_lookup",
  summary: { en: "Looks up a part in stock.", de: "Sucht ein Teil im Lager." },
});
```

The fragment shows only the new property. A summary has at most 240 characters per language.

| Category | Apps that belong there |
|---|---|
| `sales_crm` | Sales and customer relationship management |
| `marketing_content` | Marketing and content |
| `customer_service` | Customer service and support |
| `workshop_service` | Workshop and service |
| `vehicles_inventory` | Vehicles, stock and inventory |
| `finance_accounting` | Finance and accounting |
| `hr_team` | People and team |
| `documents_data` | Documents and data |
| `other` | Everything else; also the meaning of a manifest without the field |
