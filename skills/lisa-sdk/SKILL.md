---
name: lisa-sdk
description: Write the code of a LISA partner app with the @vaic/lisa-sdk package. Use when writing or changing an Action, its schemas and answers, the app's server, a card or a card element.
---

# Writing a LISA app with `@vaic/lisa-sdk`

## What a LISA app is

- LISA is the software a car dealership works in, with an AI assistant.
- An app gives that assistant new Actions, served by the partner's own server.
- LISA calls the server over HTTPS or MCP and signs every call.
- A card is the app's own view in the chat: before a change (confirmation) or for an answer
  (result).
- `lisa.config.mjs` (or `.js`, `.ts`) names the app, its category, its Actions and its logo.

## An Action

Write it with `defineAction`. `input` is typed from `inputSchema`.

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

| `type` | Use it for | A person confirms |
|---|---|---|
| `read` | reading | no |
| `change` | altering data | yes |
| `critical` | money, a step that cannot be undone, a message to a customer | yes |

- `output` is for the model, `display` for the screen. LISA drops fields no schema declares.
- Every string in an answer schema needs `maxLength`, every list `maxItems`.
- `additionalProperties: false` in `inputSchema`.
- `name` and every text a person sees is `{ en, de }`.
- `description` is the text for the model. `summary` (`{ en, de }`, at most 240 characters each)
  is what a customer reads on the app's page; a customer never sees `description`. Give every
  Action both.

## Answers

`run` returns one of three:

- `ok(output, { display?, attachments?, modelFiles? })`: it worked. `output` matches `outputSchema`.
- `failure(code, { effect?, userMessage? })`: it did not work. Say `effect: "none"` only when you
  are certain nothing was applied. `userMessage` has `en` and `de`.
- `accepted(jobId)`: the work takes longer. Only for an Action with `maxDurationSeconds`; send the
  result later with `completeJob` or `failJob` of `createLisaClient` under the same id.

## A change is applied once per `executionId`

`context.executionId` is the same for every attempt of one call. The SDK does not deduplicate: the
server stores the key with what it did and applies the change once.

## The server

`createRequestHandler` is one function from a web `Request` to a `Response`. It checks LISA's
signature, so never write that check by hand.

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

- For an MCP server use `createMcpHandler` in its place.
- On AWS Lambda export `toLambdaHandler(handle)`.
- The handler takes its paths from `app.environments`.

## Functions of `@vaic/lisa-sdk`

| Function | What it does |
| --- | --- |
| `accepted` | The work takes longer than one call. Only for an Action that declares `maxDurationSeconds`. `jobId` is your name for the work; send the result later with `completeJob` or `failJob` under the same id. Throws a `TypeError` for an id that is not 1 to 64 characters. |
| `authorizationRedirect` | The address to send the browser back to. `redirectUri` is the one of the checked request, `answer` carries LISA's `state` with a `code` or an `error`. |
| `buildManifest` | Builds the manifest of a release from the app's description and its Actions and checks it with LISA's own validator. Returns `valid: true` with the manifest, or `valid: false` with the issues; it does not throw for an invalid manifest, also not for a value that cannot be written as JSON. An Action with `card` or `page` is refused here: only the `lisa` command builds those files. Nothing is sent. Domain ownership, quotas and the version number are checked by LISA only. |
| `checkAuthorizationRequest` | Checks the query of your authorization page against the client you registered for LISA. Returns the request, or the error: `invalid_client` and a wrong redirect address (`invalid_request`) come with `redirectTo: null`, so show your own error page and never redirect. `unsupported_response_type` and `invalid_request` (no `state`, no `S256` challenge) come with the address to redirect to. Throws for an empty `clientId`. |
| `createLisaClient` | The calls a partner's server makes to LISA, with one app key. Create it once and reuse it: it keeps the installation tokens. `lisaUrl` is LISA's address of the environment the key belongs to (`https`, or `localhost`), `appKey` the key, `maxCachedTokens` how many tokens are kept (10,000 by default). LISA's refusals are values (`ok: false` with a `status`), not exceptions. Throws at once for an empty `appKey` or a `lisaUrl` that is empty or not `https`; a call with a `retryForMs` that is not a finite number of 0 or more is rejected. A value that cannot be written as JSON is `bad_request` and is not sent. |
| `createMcpHandler` | The server of an app over MCP (Streamable HTTP, no session): one function from a web `Request` to a `Response`, built from the same Actions and `run` as the HTTPS handler. It answers `initialize`, `tools/list`, `tools/call` and `ping` at the `url` of the environments with transport `mcp`, and lifecycle events at their `events` address. The signature of every `POST` is verified first; a refusal there is 403, a rejected account token 401. A broken message is answered with the JSON-RPC error. Throws at once when the app has no environment with transport `mcp`, the provider code is empty, a key is unusable or two Actions have the same tool name. |
| `createRequestHandler` | The server of an app over HTTPS: one function from a web `Request` to a `Response`. It answers `{url}/actions/{code}`, `{url}/check` and the `events` address, with `url` and `events` taken from `options.app.environments`. Every message is verified before anything else happens; a wrong signature, an old message, an unknown key id or a message that names another environment than the key's is answered with 403; 401 is left for a rejected account token. Other refusals: 405 (not `POST`), 413 (too large), 404 (unknown address or Action). Input that does not match the schema is answered `invalid_input`, a `run` that throws, or whose answer does not match the Action, `unavailable`. Throws at once when the app has no environment with transport `https`, the provider code is empty or a key is unusable. |
| `createScreenTokenVerifier` | Prepares the check of the token LISA gives the app's own screen (contract section 4.1e). Create it once, when your server starts, and call the returned function for each token. It answers `ok: false` for a token that is not three canonical segments, an unknown key id, a wrong signature, missing claims, another issuer, app or environment, an expired token, one issued in the future or one that lives longer than 300 seconds; it does not say which. To allow one use only, remember `jti` until `exp`. Throws at once for an empty `issuer` or `providerCode` and for an unusable key. |
| `createSignatureVerifier` | LISA's signature check alone, for a server with its own request handling. Returns a function that says whether a message (`headers` and the raw `body`) is signed by LISA for this app and at most 5 minutes old; `false` for a missing header, an unknown key id, a key of another environment, an old message or a wrong signature. Only the first three `v2a,` signatures are tried. Call it before you read or do anything else. The handlers of the SDK already do it. Throws at once for an empty provider code, a key that is not a public Ed25519 key, a repeated `keyId`, a key without `environment`, or a missing `environment` option. |
| `defineAction` | Describes one Action in one place: what the manifest says about it and what it does. The `input` of `run` is typed from `inputSchema`; LISA's input is checked against the schema before `run` is called, and what `run` throws is answered as `unavailable`. `kind`, `confirmation` and `idempotency` follow from `type` and are not written. |
| `downloadChatFile` | Downloads a file a person attached in the chat. `link` must come from a `chat-file` field of the input of a verified call, and from nothing else: the function fetches the address it is given, so never pass one a person typed or another system sent. Download before you answer the call; the link lives 15 minutes. The link is never logged and must not be stored. |
| `failure` | A refusal. `code` is one of the contract's codes. Set `details.effect: "none"` only when you are certain that nothing was applied, and `details.userMessage` for a text the person may see. |
| `oauthErrorResponse` | The answer of your token or revocation address for a refusal: HTTP 400 with the OAuth `error` code. |
| `ok` | A successful answer. `output` is for the model and must match `outputSchema`. `extras.display` is for the screen only, `extras.attachments` are links to files the person opens, `extras.modelFiles` are files the model reads. `modelFiles` of an Action that does not declare `answersWithModelFiles` do not reach the model: over HTTPS LISA drops them, over MCP the SDK leaves them out of the result. Throws a `TypeError` for `attachments` with an `output` that is not an object. |
| `readRevocationRequest` | Reads a request to your revocation address and checks the client. Returns the token to revoke, or the response to send back: `invalid_client` or `invalid_request` (no `token`, or a body over 16 KiB). Throws as `readTokenRequest` does. |
| `readTokenRequest` | Reads a request to your token address and checks the client (`client_id`, and `client_secret` unless you give `null`). Returns the grant, or the response to send back: `invalid_client`, `unsupported_grant_type` or `invalid_request` (also for a body over 16 KiB, which is not read to the end). Looking up the code or the refresh token, and checking the redirect address and the verifier against what you stored, stays yours. Throws for an empty `clientId` and an empty or `undefined` `clientSecret`, before anything of the request is read. |
| `REFUSED_REQUEST_REASONS` | Why a handler refused a request before any of your code ran for it. |
| `tokenResponse` | The answer of your token address with the tokens you issued. Throws for tokens LISA would refuse: longer than 4,096 characters, or an access token that lives less than 120 seconds. |
| `toLambdaHandler` | Runs a `Request` to `Response` handler behind an AWS Lambda HTTP event, payload 2.0 or 1.0. `serveRequest` is the handler from `createRequestHandler` or `createMcpHandler`; the result is the function Lambda calls. An event that is not an HTTP request, or one that cannot be turned into a `Request`, is answered 400. |
| `verifyPkce` | Whether `codeVerifier` of the code exchange belongs to the `codeChallenge` of the sign-in. Compared in constant time. `false` also for a verifier that is not 43 to 128 allowed characters; answer `invalid_grant` then. |

## A card

```tsx
/** @jsxImportSource @vaic/lisa-sdk/ui */
import {
  Choice,
  defineCard,
  Field,
  type IConfirmationCardProps,
  Input,
  Stack,
} from "@vaic/lisa-sdk/ui";

interface IVisitInput {
  day: string;
  slot: string;
}

const Visit = ({
  input,
  setInput,
  disabled,
  language,
}: IConfirmationCardProps<IVisitInput>) => {
  const isGerman = language === "de";
  return (
    <Stack>
      <Field label={isGerman ? "Tag" : "Day"} htmlFor="day">
        <Input
          id="day"
          type="date"
          value={input.day}
          disabled={disabled}
          onChange={(event) => setInput({ day: event.target.value })}
        />
      </Field>
      <Choice
        label={isGerman ? "Zeit" : "Time"}
        value={input.slot}
        disabled={disabled}
        options={[
          { value: "morning", label: isGerman ? "Vormittag" : "Morning" },
          { value: "afternoon", label: isGerman ? "Nachmittag" : "Afternoon" },
        ]}
        onValueChange={(slot) => setInput({ slot })}
      />
    </Stack>
  );
};

defineCard({ confirmation: Visit });
```

- A confirmation card gets `input`, `setInput`, `language`, `disabled` and `chatFiles`.
- A result card gets `input`, `result`, `files` and `language`.
- Import the elements from `@vaic/lisa-sdk/ui` and build the card from them, not from HTML tags.
- Take `useState`, `useEffect` and `useRef` from there too; do not import `react`.
- Start a `.tsx` card with `/** @jsxImportSource @vaic/lisa-sdk/ui */`.
- Call `defineCard` exactly once, at the end of the file.
- A card cannot make requests. Put the data it needs into `display`.
- Import only relative files, JSON files and `@vaic/lisa-sdk/ui`.
- A card takes no class names and no styles: the look is LISA's.

## Exports of `@vaic/lisa-sdk/ui`

Use only these. Do not invent an element or a prop.

| Export | Props (* required) | What it is |
| --- | --- | --- |
| `Avatar` | `name`, `src` | The round picture of a person, or their initials. |
| `Badge` | `variant`, `children` | A small label with a look you choose. |
| `Button` | `onClick`, `disabled`, `variant`, `children` | A button inside the card. LISA's own Confirm and Decline sit outside the card. |
| `Checkbox` | `checked`, `onCheckedChange`, `disabled`, `id` | A box to tick. |
| `Choice` | `options`, `value`, `onValueChange`*, `label`, `disabled` | One value of two to five, all of them visible. |
| `CustomerCard` | `name`, `src`, `lines` | A person with lines of text under the name. |
| `defineCard` |  | Tells LISA which components the file provides. Call it exactly once, at the end of the file. LISA shows its generic view when it is not called, called twice, or when the view LISA asks for is missing. |
| `Emphasis` | `children` | Bold text. |
| `Facts` | `items` | A list of facts: the name on the left, the value on the right. |
| `Field` | `label`*, `htmlFor`, `children`* | A name with its control under it. |
| `FileTile` | `name`, `mediaType`, `url` | A file with its icon, name and ending. It opens nothing: the address is shown as text. |
| `FileTypeIcon` | `name`, `mediaType`, `size` | The icon of a file type. |
| `formatDate` |  | A date the way LISA writes it. No time zone shifts the day. A text that is not a date comes back as it is. |
| `formatDateTime` |  | A date and a time in the time zone of the person's browser. A text that is not a date comes back as it is. |
| `formatMoney` |  | An amount with its ISO 4217 currency. An amount or a currency that cannot be used gives the amount back as text. |
| `Fragment` |  | What `<>…</>` becomes: children without an element around them. |
| `Heading` | `children` | The heading of a section. |
| `Input` | `value`, `onChange`, `disabled`, `id` | A text field of one line. |
| `KeyNumbers` | `items` | Large numbers, each over its name. |
| `Label` | `htmlFor`, `children` | The name of a field. |
| `LicencePlate` | `plate` | A licence plate. |
| `Link` | `href`, `label` | An address as text the person can copy. The frame cannot open it. |
| `List` | `items`, `ordered` | A list with dots or numbers. |
| `Paragraph` | `children` | A paragraph. Line breaks of the text are kept. |
| `Picture` | `src`, `alt` | A picture. A click opens it large in LISA. A confirmation card shows only `data:` pictures, a result card also those on your verified domains. |
| `ProductIcon` | `product`, `size` | The icon of a LISA product. |
| `RadioGroup` | `value`, `onValueChange`, `disabled`, `children` | One value of several, each on its own row. Holds `RadioGroupItem`s. |
| `RadioGroupItem` | `value`*, `id`, `disabled` | One option of a `RadioGroup`. In a `Row` with its `Label` it is shown as an option row. |
| `Row` | `children`, `align` | Children side by side; they wrap when the card is narrow. |
| `Select` | `options`*, `value`, `onValueChange`*, `disabled`, `id` | One value from a long list. |
| `Stack` | `children` | Children one under another, with even gaps. |
| `Status` | `label`, `tone` | A small label coloured by its meaning. |
| `Switch` | `checked`, `onCheckedChange`, `disabled`, `id` | An on and off switch. |
| `Table` | `children` | A table. It scrolls sideways when it is too wide. |
| `TableBody` | `children` | The rows of a `Table`. |
| `TableCaption` | `children` | A line of text under a `Table`. |
| `TableCell` | `children` | A cell of a row. |
| `TableFooter` | `children` | The closing rows of a `Table`, for a sum. |
| `TableHead` | `children` | A cell of a heading row. |
| `TableHeader` | `children` | The heading rows of a `Table`. |
| `TableRow` | `children` | One row of a `Table`. |
| `Textarea` | `value`, `onChange`, `disabled`, `id` | A text field of several lines. |
| `useEffect` |  | Runs a function after the card is shown, and again when a listed value changed, as in React. |
| `useRef` |  | Keeps a value that does not redraw the card when it changes, as in React. |
| `useState` |  | Keeps a value between two renderings of the card, as in React. |
| `VehiclePhoto` | `src`, `alt`, `size` | The photo of a vehicle, or a car icon when there is none. |
| `VideoPlayer` | `src`, `label` | A small tile with a frame of the video and a Play button; a click opens the video large in LISA. Only in a result card and only from your verified domains. It never starts by itself. |

## References

Do not write against the contract from memory. Read the file before you write the code:

| Question | File |
|---|---|
| every function and type of `@vaic/lisa-sdk`, with examples | [references/sdk.md](references/sdk.md) |
| every card element and its props, with examples | [references/card-elements.md](references/card-elements.md) |
| an Action step by step, sign-in to a person's account, events | [references/write-an-action.md](references/write-an-action.md) |
| a card step by step, two cards for one Action, files of the chat, the app's own screen | [references/add-a-card.md](references/add-a-card.md) |
| work that takes longer than one call | [references/long-running-actions.md](references/long-running-actions.md) |
| an app on top of an MCP server | [references/connect-an-mcp-server.md](references/connect-an-mcp-server.md) |
| keys and LISA's signature | [references/signature-and-keys.md](references/signature-and-keys.md) |
| a server without the SDK | [references/without-the-sdk-server.md](references/without-the-sdk-server.md) |
| error codes | [references/errors.md](references/errors.md) |
| sizes and times | [references/limits.md](references/limits.md) |

The command that builds, checks and sends the app is in the skill `lisa-cli`.
