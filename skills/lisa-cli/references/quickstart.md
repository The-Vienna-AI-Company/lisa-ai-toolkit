# Quickstart

At the end you have an app with one Action and one card, checked and saved as a draft in LISA.

You need Node 20.12 or later, and a person of your team who can create the app and its keys in LISA.

## Install and create the app

1. Make a folder for your app and go into it. You see nothing.

   ```sh
   mkdir my-app
   cd my-app
   ```

2. Install the SDK for your server and the command for your machine. You see npm add the two
   packages.

   ```sh
   npm install @vaic/lisa-sdk
   npm install --save-dev @vaic/lisa-cli
   ```

   `npm install -g @vaic/lisa-cli` gives `lisa` everywhere; rely on the copy of your project.

   npm may warn that `esbuild`, which the command uses, has an install script. You need not approve
   it: the command takes `esbuild`'s program from its platform package.

   To type-check your cards, install the compiler and the types, then run it:

   ```sh
   npm install --save-dev typescript @types/react @types/node
   npx tsc
   ```

3. Write the starting project. The command asks `App code` (for example `acme_parts`), `App name`,
   `Transport of your server` (choose `https`) and `Sandbox address of your server`. You see
   `Project written`, the list of files and the next steps.

   ```sh
   npx @vaic/lisa-cli init
   ```

## Your Action

`actions.mjs` holds what your app does. `run` gets the input, after the SDK checked it against
`inputSchema`, and the context of the call. It returns `ok(output)`, `failure(code, { effect })`,
or `accepted(jobId)` for work that takes longer.

```js
import { defineAction, failure, ok } from "@vaic/lisa-sdk";

const PARTS = {
  "A-100": {
    name: "Brake pads, front",
    price: 89.9,
    warehouses: [
      { name: "Wien", available: 4 },
      { name: "Graz", available: 0 },
      { name: "Linz", available: 12 },
    ],
  },
  "A-200": {
    name: "Oil filter",
    price: 14.5,
    warehouses: [
      { name: "Wien", available: 0 },
      { name: "Graz", available: 0 },
    ],
    nextDelivery: "2027-01-12",
  },
};

export const stockLookup = defineAction({
  code: "stock_lookup",
  name: { en: "Look up stock", de: "Bestand prüfen" },
  description:
    "Looks up the price of one spare part by its number, and its stock in every warehouse.",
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
      name: { type: "string", maxLength: 120 },
      price: { type: "number", description: "In euros" },
      warehouses: {
        type: "array",
        maxItems: 50,
        items: {
          type: "object",
          properties: {
            name: { type: "string", maxLength: 80 },
            available: { type: "integer" },
          },
          required: ["name", "available"],
        },
      },
      nextDelivery: { type: "string", format: "date", maxLength: 10 },
    },
    required: ["name", "price", "warehouses"],
  },
  card: "./cards/stock-lookup.card.tsx",
  run: ({ partNumber }) => {
    if (!Object.hasOwn(PARTS, partNumber)) {
      return failure("not_found", { effect: "none" });
    }
    return ok(PARTS[partNumber]);
  },
});

export const actions = [stockLookup];
```

## Your server

`init` wrote two more files. `server.mjs` turns your Actions into one function from a web `Request`
to a `Response`, and holds the client for your server's calls to LISA. Other files import `lisa`
from it. `handler` is for AWS Lambda.

```js
import {
  createLisaClient,
  createRequestHandler,
  toLambdaHandler,
} from "@vaic/lisa-sdk";
import project from "./lisa.config.mjs";

const env = (name) => {
  const configured = process.env[name];
  if (!configured) {
    console.error(
      `Set the environment variable ${name}. .env.example says where its value comes from.`,
    );
    process.exit(1);
  }
  return configured;
};

export const lisa = createLisaClient({
  lisaUrl: env("LISA_URL"),
  appKey: env("LISA_APP_KEY"),
});

export const handle = createRequestHandler({
  app: project.app,
  actions: project.actions,
  verificationKeys: [
    {
      keyId: env("LISA_KEY_ID"),
      publicKey: env("LISA_VERIFY_KEY"),
      environment: env("LISA_ENVIRONMENT"),
    },
  ],
  onEvent: (event) => {
    console.log("store the event", event.type, event.eventId);
  },
});

export const handler = toLambdaHandler(handle);
```

`start.mjs` serves it in plain Node on your machine. Fill `.env` as below, then run
`node --env-file=.env start.mjs`. You see `Your server listens on http://localhost:8787`. When a value
is missing, you see its name.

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

## Your keys

The SDK reads nothing from the environment by itself: `server.mjs` reads the variables and passes
the values in. The names are in `.env.example`.

For the command `lisa`, in your terminal:

| Variable | What it is |
|---|---|
| `LISA_URL` | the address of LISA: `https://preview.app.lisa.aicompany.at` is the sandbox, `https://app.lisa.aicompany.at` is production |
| `LISA_DEVELOPER_KEY` | the developer key, `lisa_dk_…`; a person of your team creates it in LISA |

For your server:

| Variable | What it is |
|---|---|
| `LISA_URL` | the same address of LISA |
| `LISA_VERIFY_KEY` | the verification key, `whpk_…`; from the app page, or `GET /api/partner/signing-key` on that address |
| `LISA_KEY_ID` | the id of that key, from the same place |
| `LISA_ENVIRONMENT` | `sandbox` or `production`, as the address the key comes from |
| `LISA_APP_KEY` | the app key, `lisa_ak_…`, for calls to LISA; a person of your team creates it on the app page, one per environment |

`npx @vaic/lisa-cli init` adds `.env` to `.gitignore`. Put no key into a file that you commit. The command
reads its two values from the environment of your terminal, not from `.env`.

## See the card

4. Start the local page. You see `Open http://localhost:4180/#…`. The part after `#` is new each
   time. The browser opens and shows the Action "Look up stock" with its card.

   ```sh
   npx @vaic/lisa-cli dev --open
   ```

5. In `cards/stock-lookup.card.tsx`, change `available: "Available"` to `available: "Free"` and
   save. The table heading in the page changes to "Free".

## Check and save

6. In `lisa.config.mjs`, replace each text that starts with `Replace:` or `Ersetzen:`. Set
   `dataKinds: ["orders_and_prices"]`. You see the page follow.
7. Put your logo at `logo.png`: square, 256 to 2,048 pixels, at most 1.5 MB.
8. A person of your team creates the app, with the code of step 3, and a developer key in LISA.
   A developer key cannot create an app.
9. Stop `npx @vaic/lisa-cli dev` with Ctrl+C. Set the address of LISA and your developer key. You see
   nothing.

   ```sh
   export LISA_URL=https://preview.app.lisa.aicompany.at
   export LISA_DEVELOPER_KEY=lisa_dk_…
   ```

10. Check the app. You see `LISA accepts it.`, with warnings when there are some.

    ```sh
    npx @vaic/lisa-cli check
    ```

11. Save the draft. You see each step, and `Saved draft …`.

    ```sh
    npx @vaic/lisa-cli publish
    ```

    The last step calls your server at the address of step 3. Without a server there, you see
    `Stopped at step "Check your server".` The draft is saved all the same.

12. A person of your team sends the draft to review in LISA. A developer key cannot send.

## Next

- Change what the app does: [write an Action](../../lisa-sdk/references/write-an-action.md).
- Let LISA call your server: [signature and keys](../../lisa-sdk/references/signature-and-keys.md).
- Get your app to customers: [send for review](send-for-review.md).
