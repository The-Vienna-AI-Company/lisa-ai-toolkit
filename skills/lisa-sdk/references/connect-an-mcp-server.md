# Connect an MCP server

At the end LISA's Actions point at your MCP server, and you have a saved project.

Before: [the quickstart](../../lisa-cli/references/quickstart.md). LISA speaks MCP Streamable HTTP. A server that speaks
only stdio or HTTP+SSE does not work.

## You have a server already

1. If the server wants a token, set `LISA_MCP_TOKEN`. It is sent as bearer and never written.
2. Create a project from your server. You choose the tools and see the project written.

   ```sh
   npx @vaic/lisa-cli init my-app --from-mcp https://mcp.acme.example/mcp
   ```

3. In `actions.mjs`, set `type` and `dataLeavesEu` of each Action, and write `name` in both
   languages. LISA never guesses the type. Read the `// Needs work:` lines.
4. Add signature checking to your server: [signature and keys](signature-and-keys.md). Answer a
   wrong signature with `403`, never `401`.
5. Make each tool answer with `structuredContent`, or one text block that is JSON. Send an error
   as `isError: true` with `structuredContent: { code, effect }`.

The full list of what your server must do is in
the contract, section 5.1.

## Read the tools again

`npx @vaic/lisa-cli import-mcp <url>` writes the Actions of your tools into `imported-actions.mjs`. It sends
`initialize` and `tools/list` only. When the file exists, the command shows what changed and writes
nothing. With `--overwrite` it writes, and keeps the old file as `.bak`. It refuses to write over
code of yours unless you add `--discard-code`.

| Refusal | Meaning |
|---|---|
| `invalid_endpoint` | not `https` or `localhost`, or the address holds a user name |
| `endpoint_unreachable` | no connection, or a redirect |
| `endpoint_timeout` | the read took more than 10 seconds |
| `endpoint_unauthorized` | `401` or `403` |
| `endpoint_not_mcp` | `initialize` failed, or there is no tools capability |
| `tool_list_invalid` | a `tools/list` answer that cannot be read |
| `answer_too_large` | more than 1,000,000 bytes, more than 200 tools or a sixth page |

## You build a server with the SDK

The same Actions and `run` as over HTTPS. `url` is the MCP endpoint itself. `events` is another
path.

```ts
import {
  buildManifest,
  createMcpHandler,
  defineAction,
  type IAppDescription,
  ok,
  type TEnvironment,
  toLambdaHandler,
} from "@vaic/lisa-sdk";

const env = (name: string): string => {
  const configured = process.env[name];
  if (!configured) {
    throw new Error(`Set the environment variable ${name}`);
  }
  return configured;
};

const lisaEnvironment = (): TEnvironment => {
  const configured = env("LISA_ENVIRONMENT");
  if (configured !== "sandbox" && configured !== "production") {
    throw new Error('LISA_ENVIRONMENT is "sandbox" or "production"');
  }
  return configured;
};

export const searchCustomer = defineAction({
  code: "search_customer",
  mcp: { tool: "crm.searchCustomer" },
  name: { en: "Find a customer", de: "Kunde finden" },
  description: "Finds a customer of the dealership by name.",
  type: "read",
  dataLeavesEu: false,
  inputSchema: {
    type: "object",
    properties: { query: { type: "string", maxLength: 80 } },
    required: ["query"],
    additionalProperties: false,
  },
  outputSchema: {
    type: "object",
    properties: { name: { type: "string", maxLength: 120 } },
    required: ["name"],
  },
  run: ({ query }) => ok({ name: `${query} GmbH` }),
});

export const app: IAppDescription = {
  provider: {
    code: "acme_crm",
    name: { en: "Acme CRM", de: "Acme CRM" },
    description: {
      en: "Acme CRM lets a dealership find its customers.",
      de: "Acme CRM findet die Kunden des Autohauses.",
    },
    modelDescription: {
      en: "Acme CRM finds customers of the dealership.",
      de: "Acme CRM findet Kunden des Autohauses.",
    },
    logo: {
      sha256:
        "14604259c7d92f621d3e62ad85cbbeeabf0a756049616abe2407e30adb5100d8",
      mediaType: "image/png",
    },
    dataKinds: ["customer_contact"],
    subprocessors: [],
  },
  release: { version: "1.0.0" },
  environments: {
    sandbox: {
      transport: "mcp",
      url: "https://sandbox.api.acme.example/mcp",
      events: "https://sandbox.api.acme.example/lisa/events",
    },
  },
};
export const manifest = () => buildManifest(app, { actions: [searchCustomer] });

export const handle = createMcpHandler({
  app,
  verificationKeys: [
    {
      keyId: env("LISA_KEY_ID"),
      publicKey: env("LISA_VERIFY_KEY"),
      environment: lisaEnvironment(),
    },
  ],
  actions: [searchCustomer],
  onEvent: (event) => {
    console.log("store the event", event.type, event.eventId);
  },
});

export const handler = toLambdaHandler(handle);
```

`createMcpHandler` verifies every `POST`. It answers `initialize`, `ping`, `tools/list` and
`tools/call`. It has no session. It answers `GET` and `DELETE` with `405`, another method with the
JSON-RPC error `-32601`, and an unknown tool or missing `lisa/` fields with `-32602`.

| Your answer | MCP result |
|---|---|
| `ok` | `structuredContent` is the output; `_meta["lisa/display"]` is the display |
| `accepted` | `structuredContent: { status: "accepted", job: { id } }` |
| `failure` | `isError: true`, `structuredContent: { code, effect }` |

Over MCP, `release`, `traceId` and `surface` of the context are `null`.
