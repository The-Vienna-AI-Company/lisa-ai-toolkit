# SDK reference

Everything `@vaic/lisa-sdk` exports. The card elements are in [card-elements.md](card-elements.md).

## accepted

Kind: function or value.

```ts
export const accepted = (jobId: string): IAcceptedAnswer
```

The work takes longer than one call. Only for an Action that declares
`maxDurationSeconds`. `jobId` is your name for the work; send the result
later with `completeJob` or `failJob` under the same id. Throws a `TypeError`
for an id that is not 1 to 64 characters.

## authorizationRedirect

Kind: function or value.

```ts
export const authorizationRedirect = (
  redirectUri: string,
  answer:
    | { state: string; code: string }
    | { state: string; error: TOauthError },
): string
```

The address to send the browser back to. `redirectUri` is the one of the
checked request, `answer` carries LISA's `state` with a `code` or an `error`.

## buildManifest

Kind: function or value.

```ts
export const buildManifest = (
  app: IAppDescription,
  { actions }: IBuildManifestOptions,
): TManifestVerdict
```

Builds the manifest of a release from the app's description and its Actions and
checks it with LISA's own validator. Returns `valid: true` with the manifest,
or `valid: false` with the issues; it does not throw for an invalid manifest,
also not for a value that cannot be written as JSON.
An Action with `card` or `page` is refused here: only the `lisa` command builds
those files. Nothing is sent. Domain ownership, quotas and the version number are checked
by LISA only.

Example:

```ts
const built = buildManifest(app, { actions: [stockLookup] });
if (!built.valid) {
  console.log(built.issues);
}
```

## checkAuthorizationRequest

Kind: function or value.

```ts
export const checkAuthorizationRequest = (
  query: URLSearchParams,
  { clientId, redirectUris, pkce = PKCE_METHOD }: IAuthorizationClient,
): TAuthorizationCheck
```

Checks the query of your authorization page against the client you registered
for LISA. Returns the request, or the error: `invalid_client` and a wrong
redirect address (`invalid_request`) come with `redirectTo: null`, so show your
own error page and never redirect. `unsupported_response_type` and
`invalid_request` (no `state`, no `S256` challenge) come with the address to
redirect to. Throws for an empty `clientId`.

Example:

```ts
const check = checkAuthorizationRequest(url.searchParams, {
  clientId: "lisa",
  redirectUris: [lisaCallbackAddress],
});
```

## createLisaClient

Kind: function or value.

```ts
export const createLisaClient = ({
  lisaUrl,
  appKey,
  maxCachedTokens = DEFAULT_MAX_CACHED_TOKENS,
}: IClientOptions): ILisaClient
```

The calls a partner's server makes to LISA, with one app key. Create it once
and reuse it: it keeps the installation tokens. `lisaUrl` is LISA's address of
the environment the key belongs to (`https`, or `localhost`), `appKey` the
key, `maxCachedTokens` how many tokens are kept (10,000 by default). LISA's
refusals are values (`ok: false` with a `status`), not exceptions. Throws at
once for an empty `appKey` or a `lisaUrl` that is empty or not `https`; a call
with a `retryForMs` that is not a finite number of 0 or more is rejected. A
value that cannot be written as JSON is `bad_request` and is not sent.

Example:

```ts
const lisa = createLisaClient({
  lisaUrl: "https://app.lisa.aicompany.at",
  appKey: process.env.LISA_APP_KEY ?? "",
});
```

## createMcpHandler

Kind: function or value.

```ts
export const createMcpHandler = (options: IHandlerOptions): TRequestHandler
```

The server of an app over MCP (Streamable HTTP, no session): one function from
a web `Request` to a `Response`, built from the same Actions and `run` as the
HTTPS handler. It answers `initialize`, `tools/list`, `tools/call` and `ping`
at the `url` of the environments with transport `mcp`, and lifecycle events at
their `events` address. The signature of every `POST` is verified first; a
refusal there is 403, a rejected account token 401. A broken message is
answered with the JSON-RPC error. Throws at once when the app has no
environment with transport `mcp`, the provider code is empty, a key is
unusable or two Actions have the same tool name.

For an app with sign-in: the account token is checked at the handshake.
`acceptsAccessToken` answers 401 to `initialize`, which is where LISA
refreshes a token over MCP, and LISA sends no call without a token.

Example:

```ts
const serve = createMcpHandler({
  app,
  verificationKeys: [{ keyId, publicKey, environment: "sandbox" }],
  actions: [searchCustomer],
});
```

## createRequestHandler

Kind: function or value.

```ts
export const createRequestHandler = (
  options: IHandlerOptions,
): TRequestHandler
```

The server of an app over HTTPS: one function from a web `Request` to a
`Response`. It answers `{url}/actions/{code}`, `{url}/check` and the `events`
address, with `url` and `events` taken from `options.app.environments`. Every
message is verified before anything else happens; a wrong signature, an old
message, an unknown key id or a message that names another environment than
the key's is answered with 403; 401 is left for a rejected account token. Other refusals: 405 (not `POST`), 413 (too large), 404 (unknown
address or Action). Input that does not match the schema is answered
`invalid_input`, a `run` that throws, or whose answer does not match the
Action, `unavailable`. Throws at once when the
app has no environment with transport `https`, the provider code is empty or a
key is unusable.

Example:

```ts
const serve = createRequestHandler({
  app,
  verificationKeys: [{ keyId, publicKey, environment: "sandbox" }],
  actions: [stockLookup],
  onEvent: (event) => saveEvent(event),
});
```

## createScreenTokenVerifier

Kind: function or value.

```ts
export const createScreenTokenVerifier = ({
  verificationKeys,
  ...expectation
}: IScreenTokenExpectation): ((token: string) => TScreenTokenCheck)
```

Prepares the check of the token LISA gives the app's own screen (contract
section 4.1e). Create it once, when your server starts, and call the returned
function for each token. It answers `ok: false` for a token that is not three
canonical segments, an unknown key id, a wrong signature, missing claims,
another issuer, app or environment, an expired token, one issued in the future
or one that lives longer than 300 seconds; it does not say which. To allow one
use only, remember `jti` until `exp`. Throws at once for an empty `issuer` or
`providerCode` and for an unusable key.

Example:

```ts
const checkScreenToken = createScreenTokenVerifier({
  verificationKeys: [{ keyId, publicKey, environment: "production" }],
  issuer: "https://app.lisa.aicompany.at",
  providerCode: "acme_parts",
  environment: "production",
});
const check = checkScreenToken(token);
```

## createSignatureVerifier

Kind: function or value.

```ts
export const createSignatureVerifier = ({
  environment,
  ...options
}: ISignatureOptions): ((message: ISignedMessage) => boolean)
```

LISA's signature check alone, for a server with its own request handling.
Returns a function that says whether a message (`headers` and the raw `body`)
is signed by LISA for this app and at most 5 minutes old; `false` for a missing
header, an unknown key id, a key of another environment, an old message or a
wrong signature. Only the first three `v2a,` signatures are tried. Call it
before you read or do anything else. The handlers of the SDK already do it.
Throws at once for an empty provider code, a key that is not a public Ed25519
key, a repeated `keyId`, a key without `environment`, or a missing
`environment` option.

Example:

```ts
const isSignedByLisa = createSignatureVerifier({
  providerCode: "acme_parts",
  verificationKeys: [{ keyId, publicKey, environment: "sandbox" }],
  environment: "sandbox",
});
if (!isSignedByLisa({ headers: request.headers, body })) {
  return new Response(null, { status: 403 });
}
```

## defineAction

Kind: function or value.

```ts
export const defineAction = <const S extends IJsonSchema>(
  action: IActionDefinition<S>,
): IAction
```

Describes one Action in one place: what the manifest says about it and what it
does. The `input` of `run` is typed from `inputSchema`; LISA's input is checked
against the schema before `run` is called, and what `run` throws is answered
as `unavailable`. `kind`, `confirmation` and `idempotency` follow from `type`
and are not written.

Example:

```ts
defineAction({
  code: "stock_lookup",
  name: { en: "Look up stock", de: "Bestand prüfen" },
  description: "Looks up the stock of one spare part by its number.",
  type: "read",
  dataLeavesEu: false,
  inputSchema: {
    type: "object",
    properties: { partNumber: { type: "string" } },
    required: ["partNumber"],
  },
  outputSchema: {
    type: "object",
    properties: { available: { type: "integer" } },
  },
  card: "./stock-lookup.card.tsx",
  run: ({ partNumber }) => ok({ available: stockOf(partNumber) }),
});
```

## downloadChatFile

Kind: function or value.

```ts
export const downloadChatFile = async (
  link: string,
  { maxBytes, timeoutMs = DEFAULT_DOWNLOAD_TIMEOUT_MS }: IDownloadOptions,
): Promise<TDownloadedFile>
```

Downloads a file a person attached in the chat. `link` must come from a
`chat-file` field of the input of a verified call, and from nothing else: the
function fetches the address it is given, so never pass one a person typed or
another system sent. Download before you answer the call; the link lives 15
minutes. The link is never logged and must not be stored.

Only `https` links to a host name are fetched: an IP address or `localhost` is
`unavailable`. A failure is returned, not thrown.

`name` is the person's own file name, reduced to one path segment without `:`
or trailing dots, at most 200 characters. It is for display: do not build a
storage path or a key from it.

Example:

```ts
const file = await downloadChatFile(input.invoice, { maxBytes: 5_000_000 });
if (!file.ok) {
  return failure("invalid_input", { effect: "none" });
}
```

## failure

Kind: function or value.

```ts
export const failure = (
  code: TActionErrorCode,
  details: IFailureDetails = {},
): IFailureAnswer => ({ status: "error", error: { ...details, code } });
```

A refusal. `code` is one of the contract's codes. Set `details.effect: "none"`
only when you are certain that nothing was applied, and `details.userMessage`
for a text the person may see.

`auth_expired`: over HTTPS it is answered with HTTP 401, so LISA refreshes the
account token; say `effect: "none"` to have the call sent again. Over MCP the
account token is checked at the handshake, not on a tool call:
`acceptsAccessToken` answers 401 to `initialize`, where LISA refreshes it, and
LISA sends no call without a token.

## IAction

Kind: interface.

```ts
export interface IAction extends IActionFields {
  /** The schema of the input. */
  inputSchema: IJsonSchema;
  /** What the Action does. */
  run(
    input: unknown,
    context: IActionContext,
  ): TActionAnswer | Promise<TActionAnswer>;
}
```

An Action of the app, whatever its input is.

## IActionContext

Kind: interface.

```ts
export interface IActionContext {
  /** The idempotency key: apply a change once per `executionId`. */
  executionId: string;
  /** The signed `webhook-id` of the message. */
  webhookId: string;
  organizationId: string;
  /** The installation of your app in that organization. */
  installationId: string;
  /** The person the call is for. */
  principalId: string;
  locale: TScreenLanguage;
  /** The environment of the key that verified the signature. */
  environment: TEnvironment;
  /** `null` over MCP, as `traceId` and `surface`: LISA does not send them there. */
  release: string | null;
  /** The settings LISA forwards to you, by key. */
  settings: Record<string, string>;
  /** How long LISA waits for the answer, in milliseconds. */
  deadlineMs: number;
  /** The id to quote when you ask about a call. */
  traceId: string | null;
  /** Where the call came from. */
  surface: string | null;
  /** The token of the person's connected account, if the request carries one. */
  accessToken: string | null;
}
```

What LISA tells about one call.

## IActionDefinition

Kind: interface.

```ts
export interface IActionDefinition<S extends IJsonSchema>
  extends IActionFields {
  /** The schema of the input. LISA's input is checked against it before `run`. */
  inputSchema: S;
  /** What the Action does. `input` is typed from `inputSchema`. */
  run(
    input: TFromSchema<S>,
    context: IActionContext,
  ): TActionAnswer | Promise<TActionAnswer>;
}
```

What `defineAction` takes: the manifest fields of an Action and its `run`.

## IActionSources

Kind: interface.

```ts
export interface IActionSources {
  /**
   * The source of the Action's card, relative to the folder of the `lisa.config`
   * file: `.card.tsx`, `.card.jsx` or `.card.ts`, which the `lisa` command
   * compiles, or a plain `.js` file, which is taken as it is. One path is the
   * confirmation card of a `change` or `critical` Action and the result card of a
   * `read` Action. For the other view, or for both, name them.
   *
   * @example
   * card: { confirmation: "./book.card.tsx", result: "./book.card.tsx" }
   */
  card?: string | ICardSources;
  /**
   * The `.html` file of the Action's result page, relative to the folder of the
   * `lisa.config` file, alone or with the addresses it may use.
   *
   * @example
   * page: { file: "./offers.html", resourceDomains: ["https://cdn.acme.example"] }
   */
  page?: string | IPageSource;
}
```

Where the views of an Action are written.

## IActionViews

Kind: interface.

```ts
export interface IActionViews {
  confirmation?: ICardViewDeclaration;
  result?: ICardViewDeclaration | IPageViewDeclaration;
}
```

How an Action is shown to a person, when not with LISA's generic view.

## IAppDescription

Kind: interface.

```ts
export interface IAppDescription
  extends Pick<
    IPartnerManifest,
    "release" | "environments" | "oauth" | "notifications" | "widgets"
  > {
  /** Who you are. In a `lisa.config` file leave `logo` and `screenshots` out. */
  provider: IProviderDescription;
  /** The settings an organization fills in. None by default. */
  settings?: IPartnerManifest["settings"];
  /** The permissions your app declares. None by default. */
  permissions?: IPartnerManifest["permissions"];
}
```

Everything the manifest says about the app apart from its Actions. The fields
and their rules are those of the contract, section 4.

## IAttachment

Kind: interface.

```ts
export interface IAttachment {
  /** The media type of the file, for example `application/pdf`. */
  mediaType: string;
  /** The file name the person sees. */
  name: string;
  /** Where the file can be downloaded. */
  url: string;
  /** The size in bytes, when you know it. */
  sizeBytes?: number;
}
```

A file the person can open, as a link.

## IAuthorizationClient

Kind: interface.

```ts
export interface IAuthorizationClient {
  /** The client id you gave LISA. */
  clientId: string;
  /** LISA's callback address of each environment, compared character by character. */
  redirectUris: string[];
  /** As the manifest says. Default `S256`. */
  pkce?: typeof PKCE_METHOD | "none";
}
```

The client you registered for LISA at your sign-in server.

## IAuthorizationRequest

Kind: interface.

```ts
export interface IAuthorizationRequest {
  /** Where to send the browser back to. */
  redirectUri: string;
  /** LISA's value, to be sent back unchanged. */
  state: string;
  /** The scopes LISA asks for. */
  scopes: string[];
  /** Store it with the code; `verifyPkce` needs it. */
  codeChallenge: string | null;
  /** What the token is meant for, when LISA sends it. */
  resource: string | null;
}
```

A checked authorization request.

## ICardSources

Kind: interface.

```ts
export interface ICardSources {
  /** The file with the confirmation card. Only for `change` and `critical`. */
  confirmation?: string;
  /** The file with the result card. */
  result?: string;
}
```

One card file for each view. The same file may provide both.

## ICardViewDeclaration

Kind: interface.

```ts
export interface ICardViewDeclaration
  extends Omit<IManifestCardView, "sha256">,
    Partial<Pick<IManifestCardView, "sha256">> {}
```

A card of your own. Leave `sha256` out in a `lisa.config` file: the `lisa`
command computes it from the file.

## IClientOptions

Kind: interface.

```ts
export interface IClientOptions {
  /** LISA's address of the environment the app key belongs to. */
  lisaUrl: string;
  /** Your app key. Keep it on the server. */
  appKey: string;
  /** How many installation tokens are kept; the oldest is dropped first. */
  maxCachedTokens?: number;
}
```

What `createLisaClient` takes.

## IDownloadOptions

Kind: interface.

```ts
export interface IDownloadOptions {
  /** The largest file you take. A larger one is not read to the end. */
  maxBytes: number;
  /** 20 seconds by default. */
  timeoutMs?: number;
}
```

The limits of one download.

## IEventContext

Kind: interface.

```ts
export interface IEventContext {
  /** The signed `webhook-id` of the message. */
  webhookId: string;
  /** The environment of the key that verified the signature. */
  environment: TEnvironment;
}
```

What LISA's message says about a lifecycle event, beside the event itself.

## IFailureDetails

Kind: interface.

```ts
export interface IFailureDetails {
  /** `none` only when you are certain nothing was applied. */
  effect?: TEffect;
  /** A text the person may see, in both languages. */
  userMessage?: { en: string; de: string };
}
```

What a refusal may say beside its code.

## IHandlerOptions

Kind: interface.

```ts
export interface IHandlerOptions {
  /**
   * The same description `buildManifest` gets. The handler takes the provider
   * code and the addresses from it.
   */
  app: IAppDescription;
  /** LISA's verification keys from the app page. Two while LISA replaces its key. */
  verificationKeys: ILisaKey[];
  /** The Actions of the app, from `defineAction`. */
  actions: IAction[];
  /**
   * Called when a request carries an account token (`Authorization: Bearer`).
   * `false` answers 401 before anything else runs, and LISA refreshes the token.
   * A throw answers `unavailable` with `effect: "none"`.
   */
  acceptsAccessToken?: (token: string) => boolean | Promise<boolean>;
  /**
   * For an app where every Action needs the account: an Action call without a
   * token is `auth_expired` and `run` is not called. Only Action calls are held
   * to it: not events and not the other MCP messages. Over MCP the account token
   * is checked at the handshake: `acceptsAccessToken` answers 401 to
   * `initialize`, and LISA sends no call without a token.
   */
  requiresAccessToken?: boolean;
  /**
   * Called for each lifecycle event. Store what you need before returning: the
   * event is then delivered for good. A throw makes LISA send it again, so ignore
   * an `eventId` you have handled.
   */
  onEvent?: (event: TLisaEvent, context: IEventContext) => void | Promise<void>;
  /**
   * Called with what your own code threw and where, and with an `Error` that
   * names the place when an answer of `run` does not match the Action's schemas
   * or LISA's size limits. Nothing of it reaches LISA; what `onError` itself
   * throws is dropped.
   */
  onError?: (error: unknown, source: TErrorSource) => void;
  /**
   * Called when a request is refused for its signature headers, its signature,
   * its environment or its size, so you can log why. Not called for an answer of
   * an Action or for a rejected account token. What it throws is dropped.
   *
   * @example
   * onRefusedRequest: ({ reason, path }) => console.warn("refused", reason, path),
   */
  onRefusedRequest?: (refusal: IRefusedRequest) => void | Promise<void>;
}
```

What `createRequestHandler` and `createMcpHandler` take.

## IIssuedTokens

Kind: interface.

```ts
export interface IIssuedTokens {
  /** At most 4,096 characters. */
  accessToken: string;
  /** Seconds, at least 120. */
  expiresIn: number;
  /** At most 4,096 characters. */
  refreshToken?: string;
  /** Seconds. */
  refreshTokenExpiresIn?: number;
  /** The scopes granted, separated by spaces. */
  scope?: string;
}
```

The tokens you issued, for `tokenResponse`.

## IJobFailure

Kind: interface.

```ts
export interface IJobFailure extends IRetryOptions {
  /** One of the contract's error codes. */
  code: TActionErrorCode;
  /** `none` only when you are certain nothing was applied. */
  effect?: TEffect;
}
```

Why a long-running job failed.

## IJobReference

Kind: interface.

```ts
export interface IJobReference {
  /** The id you gave to `accepted`. */
  jobId: string;
  /** From the context of that call. */
  organizationId: string;
  /** From the context of that call. */
  installationId: string;
}
```

A long-running job, from the context of the call that was answered `accepted`.

## IJobResult

Kind: interface.

```ts
export interface IJobResult extends IRetryOptions {
  /** Must match the Action's `outputSchema`. */
  output: unknown;
  /** What the screen shows. */
  display?: unknown;
}
```

The result of a long-running job.

## IJsonSchema

Kind: interface.

```ts
export interface IJsonSchema {
  readonly type?: TJsonTypeName | readonly TJsonTypeName[];
  /** What the value means. The model reads it. */
  readonly description?: string;
  readonly title?: string;
  readonly properties?: Readonly<Record<string, IJsonSchema>>;
  readonly required?: readonly string[];
  /** `false` refuses fields that are not listed. */
  readonly additionalProperties?: boolean;
  readonly items?: IJsonSchema;
  readonly enum?: readonly TJsonScalar[];
  readonly const?: TJsonScalar;
  readonly minLength?: number;
  readonly maxLength?: number;
  readonly minimum?: number;
  readonly maximum?: number;
  readonly minItems?: number;
  readonly maxItems?: number;
  /** What a text holds. `chat-file` is a link to a file the person attached. */
  readonly format?: "uri" | "date" | "date-time" | "chat-file";
  /** The value LISA and the model assume when none is given. */
  readonly default?: unknown;
  readonly examples?: readonly unknown[];
  readonly anyOf?: readonly IJsonSchema[];
  readonly $schema?: string;
  readonly $ref?: string;
  readonly $defs?: Readonly<Record<string, IJsonSchema>>;
}
```

A schema of an Action, in the JSON Schema subset of the contract (section 4.1).

## ILambdaEvent

Kind: interface.

```ts
export interface ILambdaEvent {
  requestContext?: { http?: { method?: string }; domainName?: string };
  rawPath?: string;
  rawQueryString?: string;
  /** Payload 1.0 only. */
  httpMethod?: string;
  /** Payload 1.0 only. */
  path?: string;
  headers?: Record<string, string | undefined>;
  body?: string | null;
  isBase64Encoded?: boolean;
}
```

The parts of an AWS Lambda HTTP event the adapter reads: payload 2.0 (function
URL, HTTP API) or 1.0 (REST API).

## ILambdaResult

Kind: interface.

```ts
export interface ILambdaResult {
  statusCode: number;
  headers: Record<string, string>;
  body: string;
}
```

What the adapter returns to Lambda: the answer of your handler.

## ILisaClient

Kind: interface.

```ts
export interface ILisaClient {
  /**
   * The token of one installation, kept until shortly before it expires, per
   * set of `scopes`. A refusal that will not pass by itself (`unauthorized`,
   * `installation_not_found`, `installation_inactive`) is given to every caller
   * for 5 seconds without asking LISA again. Other refusals include
   * `scope_not_allowed`, `rate_limited` and `unreachable`.
   *
   * @example
   * const issued = await lisa.installationToken(context.installationId);
   * if (issued.ok) {
   *   issued.token;
   * }
   */
  installationToken(
    installationId: string,
    options?: ITokenRequestOptions,
  ): Promise<TTokenOutcome>;
  /**
   * Sends the result of a long-running job. Retries for one minute unless
   * `retryForMs` says otherwise, at most 15 minutes: retry that long from a queue
   * worker only. Refusals include `unknown_job`, `bad_request`, `too_large`,
   * `installation_inactive`, `rate_limited`, `unavailable` and `unreachable`.
   *
   * @example
   * const sent = await lisa.completeJob(job, { output: { parts: 1280 } });
   */
  completeJob(job: IJobReference, result: IJobResult): Promise<TJobOutcome>;
  /**
   * Says that a long-running job failed, with one of the contract's codes and
   * whether anything was applied. Retries and refuses as `completeJob` does.
   *
   * @example
   * await lisa.failJob(job, { code: "unavailable", effect: "none" });
   */
  failJob(job: IJobReference, failure: IJobFailure): Promise<TJobOutcome>;
  /**
   * Shows a notification to a person who has used the app. A temporary refusal
   * is retried for 10 seconds unless `retryForMs` says otherwise. Refusals
   * include `person_not_found`, `kind_not_declared`, `urgent_not_approved`,
   * `scope_missing`, `rate_limited` and `unreachable`.
   *
   * @example
   * await lisa.notify(installationId, {
   *   type: "stock_low",
   *   principalId,
   *   title: "Stock is low",
   *   body: "4 parts left.",
   *   dedupeKey: "stock_low:A-100",
   * });
   */
  notify(
    installationId: string,
    notification: INotification,
  ): Promise<TNotificationOutcome>;
}
```

The calls to LISA, from `createLisaClient`.

## ILisaKey

Kind: interface.

```ts
export interface ILisaKey {
  /** The id of the key, as LISA sends it with a message. */
  keyId: string;
  /** `whpk_…` or the PEM text of the public key. */
  publicKey: string;
  /**
   * The LISA the key belongs to: `sandbox` for preview LISA, `production` for
   * production LISA. A call signed with the key is a call of that environment.
   */
  environment: TEnvironment;
}
```

One of LISA's verification keys, as the app page shows it.

## ILisaProject

Kind: interface.

```ts
export interface ILisaProject {
  /** The description `buildManifest` takes, without `logo` and `screenshots`. */
  app: IAppDescription;
  /** The Actions of the app, from `defineAction`. */
  actions: IAction[];
  /** The folder of the card and page files the Actions' `views` name. */
  views?: string;
  /**
   * The logo file: PNG, JPEG or WebP. Leave it out only when `app.provider.logo`
   * names a logo LISA has already, as `lisa pull` writes it.
   */
  logo?: string;
  /** At most five, in the order they are shown. */
  screenshots?: IScreenshotFile[];
}
```

What `lisa.config` exports by default. Paths are relative to the folder of the
config file.

## ILocalizedLabel

Kind: interface.

```ts
export interface ILocalizedLabel {
  en: string;
  de: string;
}
```



## IManifestIssue

Kind: interface.

```ts
export interface IManifestIssue {
  code: string;
  path: string;
  message: string;
  params: Record<string, unknown>;
}
```



## IModelFile

Kind: interface.

```ts
export interface IModelFile {
  /** The media type of the file, for example `image/png`. */
  mediaType: string;
  /** The content of the file. The SDK encodes it. */
  bytes: Uint8Array;
  /** The file name. */
  name?: string;
}
```

A file the model reads, sent with the answer.

## INotification

Kind: interface.

```ts
export interface INotification extends IRetryOptions {
  /** A code of `notifications` in the manifest. */
  type: string;
  /** The person to notify. */
  principalId: string;
  /** The first line. */
  title: string;
  /** The text. */
  body: string;
  /** A place inside the app's own screen. */
  path?: string;
  /** The same key is shown once, so a repeat is safe. */
  dedupeKey: string;
}
```

A notification to one person.

## IOkExtras

Kind: interface.

```ts
export interface IOkExtras {
  /** What the screen shows; the model does not get it. */
  display?: unknown;
  /** Links to files the person opens. `output` must then be an object. */
  attachments?: IAttachment[];
  /** Files the model reads. */
  modelFiles?: IModelFile[];
}
```

What an `ok` answer may carry beside `output`.

## IPageSource

Kind: interface.

```ts
export interface IPageSource
  extends Pick<IManifestPageView, "resourceDomains" | "connectDomains"> {
  /** The `.html` file, relative to the folder of the `lisa.config` file. */
  file: string;
}
```

A result page and the addresses it may use.

## IPageViewDeclaration

Kind: interface.

```ts
export interface IPageViewDeclaration
  extends Omit<IManifestPageView, "sha256">,
    Partial<Pick<IManifestPageView, "sha256">> {}
```

A result page of your own, with `sha256` as for a card.

## IPartnerManifest

Kind: interface.

```ts
export interface IPartnerManifest {
  contractVersion: 1;
  provider: {
    code: string;
    name: ILocalizedLabel;
    description: ILocalizedLabel;
    modelDescription: ILocalizedLabel;
    category?: TAppCategory;
    logo: IManifestPicture;
    screenshots?: IManifestScreenshot[];
    instructions?: ILocalizedLabel;
    dataKinds: TDataKind[];
    subprocessors: IManifestSubprocessor[];
    setupUrl?: string;
    screen?: IManifestScreen;
  };
  release: { version: string; changes?: ILocalizedLabel };
  hosting: { mode: "partner_hosted" };
  environments: Partial<Record<TEnvironment, IManifestEndpoint>> & {
    sandbox: IManifestEndpoint;
  };
  settings: TManifestSetting[];
  oauth?: IManifestOAuth;
  permissions: IManifestPermissionScope[];
  actions: IManifestAction[];
  notifications?: IManifestNotification[];
  widgets?: IManifestWidget[];
}
```



## IProviderDescription

Kind: interface.

```ts
export interface IProviderDescription
  extends Omit<IPartnerManifest["provider"], "logo" | "screenshots">,
    Partial<Pick<IPartnerManifest["provider"], "logo" | "screenshots">> {}
```

The `provider` of the manifest. The `lisa` command fills `logo` and
`screenshots` from the files the config names; without the command you write
them yourself.

## IRefusedRequest

Kind: interface.

```ts
export interface IRefusedRequest {
  reason: TRefusedRequestReason;
  /** The path of the request's URL. */
  path: string;
}
```

What `onRefusedRequest` is told: never the body, a header or a key.

## IScreenshotFile

Kind: interface.

```ts
export interface IScreenshotFile {
  file: string;
  caption?: { en: string; de: string };
}
```

One screenshot of the catalogue page: the file and, if you like, its caption.

## IScreenTokenClaims

Kind: interface.

```ts
export interface IScreenTokenClaims {
  iss: string;
  aud: string;
  sub: string;
  organizationId: string;
  installationId: string;
  environment: TEnvironment;
  isOrganizationAdmin?: boolean;
  iat: number;
  exp: number;
  jti: string;
}
```



## IScreenTokenExpectation

Kind: interface.

```ts
export interface IScreenTokenExpectation {
  /** LISA's verification keys from the app page. */
  verificationKeys: ILisaKey[];
  /** LISA's address of the environment, the `iss` claim. */
  issuer: string;
  /** Your provider code, the `aud` claim. */
  providerCode: string;
  /** The `environment` claim. A key of the other one is not used. */
  environment: TEnvironment;
  /** The clock difference allowed for `exp` and `iat`. 30 by default. */
  clockToleranceSeconds?: number;
}
```

What a screen token of yours must say, and the keys that may have signed it.

## ISignatureOptions

Kind: interface.

```ts
export interface ISignatureOptions {
  /** Your provider code, as the manifest says it. */
  providerCode: string;
  /** LISA's verification keys from the app page. Two while LISA replaces its key. */
  verificationKeys: ILisaKey[];
  /** The environment your server answers for. Other keys do not verify. */
  environment: TEnvironment;
}
```

What `createSignatureVerifier` takes.

## ISignedMessage

Kind: interface.

```ts
export interface ISignedMessage {
  /** As `Headers` or as a plain object. */
  headers: Headers | Readonly<Record<string, string | undefined>>;
  /** The raw bytes of the body, before any parsing. */
  body: Uint8Array;
}
```

A request as LISA signed it: its headers and its raw body.

## ITokenClient

Kind: interface.

```ts
export interface ITokenClient {
  /** The client id you gave LISA. */
  clientId: string;
  /**
   * The secret you gave LISA, or `null` for a public client (PKCE only). An
   * empty string throws, and so does `undefined`: a missing environment variable
   * must not turn the client into a public one.
   */
  clientSecret: string | null;
}
```

The client that calls your token and revocation addresses.

## ITokenRequestOptions

Kind: interface.

```ts
export interface ITokenRequestOptions {
  /** Without it the token gets every scope the installation may have. */
  scopes?: TTokenScope[];
}
```

Which token to ask for.

## oauthErrorResponse

Kind: function or value.

```ts
export const oauthErrorResponse = (error: TOauthError): Response
```

The answer of your token or revocation address for a refusal: HTTP 400 with
the OAuth `error` code.

## ok

Kind: function or value.

```ts
export const ok = (output: unknown, extras: IOkExtras = {}): IOkAnswer
```

A successful answer. `output` is for the model and must match `outputSchema`.
`extras.display` is for the screen only, `extras.attachments` are links to
files the person opens, `extras.modelFiles` are files the model reads.
`modelFiles` of an Action that does not declare `answersWithModelFiles` do not
reach the model: over HTTPS LISA drops them, over MCP the SDK leaves them out
of the result. Throws a `TypeError` for `attachments` with an `output` that is
not an object.

## readRevocationRequest

Kind: function or value.

```ts
export const readRevocationRequest = async (
  request: Request,
  client: ITokenClient,
): Promise<TRevocationRequest>
```

Reads a request to your revocation address and checks the client. Returns the
token to revoke, or the response to send back: `invalid_client` or
`invalid_request` (no `token`, or a body over 16 KiB). Throws as
`readTokenRequest` does.

## readTokenRequest

Kind: function or value.

```ts
export const readTokenRequest = async (
  request: Request,
  client: ITokenClient,
): Promise<TTokenRequest>
```

Reads a request to your token address and checks the client (`client_id`, and
`client_secret` unless you give `null`). Returns the grant, or the response to send
back: `invalid_client`, `unsupported_grant_type` or `invalid_request` (also
for a body over 16 KiB, which is not read to the end). Looking up the code or
the refresh token, and checking the redirect address and the verifier against
what you stored, stays yours. Throws for an empty `clientId` and an empty or
`undefined` `clientSecret`, before anything of the request is read.

Example:

```ts
const read = await readTokenRequest(request, { clientId, clientSecret });
if (!read.ok) {
  return read.response;
}
```

## REFUSED_REQUEST_REASONS

Kind: function or value.

```ts
export const REFUSED_REQUEST_REASONS = [
  ...SIGNATURE_HEADER_FAULTS,
  "bad_signature",
  "other_environment",
  "too_large",
] as const;

export const CONTENT_LENGTH_HEADER = "content-length";
export const HOST_HEADER = "host";

export const SERVER_REPLIES = {
  ok: HTTP_STATUS.ok,
  bad_request: HTTP_STATUS.badRequest,
  not_found: HTTP_STATUS.notFound,
  not_handled: HTTP_STATUS.notFound,
  method_not_allowed: HTTP_STATUS.methodNotAllowed,
  too_large: HTTP_STATUS.payloadTooLarge,
  failed: HTTP_STATUS.internalError,
} as const;
```

Why a handler refused a request before any of your code ran for it.

## TActionAnswer

Kind: type.

```ts
export type TActionAnswer = IOkAnswer | IAcceptedAnswer | IFailureAnswer;
```

What `run` returns: the result of `ok`, `accepted` or `failure`.

## TActionErrorCode

Kind: type.

```ts
export type TActionErrorCode = (typeof ACTION_ERROR_CODES)[number];
```

The error codes a partner's server may answer with (contract section 6.2).

## TDownloadedFile

Kind: type.

```ts
export type TDownloadedFile =
  | { ok: true; bytes: Uint8Array; mediaType: string; name: string }
  | IDownloadRefused;
```

A downloaded file, or why there is none: `expired` (the link is too old),
`too_large` (over `maxBytes`), `unavailable` (anything else).

## TEnvironment

Kind: type.

```ts
export type TEnvironment = TContractEnvironment;
```

Which LISA: `sandbox` is preview LISA, `production` is production LISA.

## TErrorSource

Kind: type.

```ts
export type TErrorSource =
  | { source: "action"; actionCode: string; executionId: string }
  | { source: "event"; eventId: string }
  | { source: "access_token" };
```

Where a thrown value came from, for `onError`.

## TFromSchema

Kind: type.

```ts
export type TFromSchema<S> = S extends { readonly enum: readonly (infer V)[] }
  ? V
  : TConstValue<S>;
```

The TypeScript type of a value that matches the schema. A form the type cannot
be derived from (`$ref`, `anyOf`, a schema without `type`) is `unknown`.

## TJobOutcome

Kind: type.

```ts
export type TJobOutcome =
  | { ok: true; status: (typeof JOB_SENT_STATUSES)[number] }
  | IRefused;
```

Whether LISA took the result of a job. `duplicate` means it already had it.

## TLisaEvent

Kind: type.

```ts
export type TLisaEvent =
  | IInstalledEvent
  | IPlainEvent
  | IReleaseChangedEvent
  | ISuspensionEvent
  | IAccountEvent;
```

A lifecycle event of LISA (contract section 5.3). Narrow it by `type`.

## TLisaRefusal

Kind: type.

```ts
export type TLisaRefusal =
  | (typeof LISA_REFUSALS)[number]
  | "unreachable"
  | "unexpected_answer";
```

Why a call to LISA did not succeed. The names are LISA's own `status` values;
`unreachable` means no answer came, `unexpected_answer` an answer that is not
one of LISA's.

## TManifestVerdict

Kind: type.

```ts
export type TManifestVerdict =
  | { valid: true; manifest: IPartnerManifest }
  | { valid: false; issues: IManifestIssue[] };
```



## TNotificationOutcome

Kind: type.

```ts
export type TNotificationOutcome =
  | { ok: true; status: (typeof NOTIFICATION_SENT_STATUSES)[number] }
  | IRefused;
```

Whether the notification was shown. `duplicate` means its key was used before.

## TOauthError

Kind: type.

```ts
export type TOauthError =
  | "invalid_request"
  | "invalid_client"
  | "invalid_grant"
  | "invalid_target"
  | "unsupported_grant_type"
  | "unsupported_response_type"
  | "access_denied"
  | "interaction_required";
```

An OAuth error code, as your sign-in server sends it back.

## tokenResponse

Kind: function or value.

```ts
export const tokenResponse = (tokens: IIssuedTokens): Response
```

The answer of your token address with the tokens you issued. Throws for tokens
LISA would refuse: longer than 4,096 characters, or an access token that lives
less than 120 seconds.

Example:

```ts
return tokenResponse({ accessToken, expiresIn: 3600, refreshToken });
```

## toLambdaHandler

Kind: function or value.

```ts
export const toLambdaHandler =
  (serveRequest: TRequestHandler) =>
  async (event: ILambdaEvent): Promise<ILambdaResult>
```

Runs a `Request` to `Response` handler behind an AWS Lambda HTTP event, payload
2.0 or 1.0. `serveRequest` is the handler from `createRequestHandler` or
`createMcpHandler`; the result is the function Lambda calls. An event that is
not an HTTP request, or one that cannot be turned into a `Request`, is
answered 400.

Example:

```ts
export const handler = toLambdaHandler(createRequestHandler(options));
```

## TRefusedRequestReason

Kind: type.

```ts
export type TRefusedRequestReason = (typeof REFUSED_REQUEST_REASONS)[number];
```

`missing_headers`, `unknown_key`, `stale_timestamp` (more than 5 minutes off),
`bad_signature` (also a wrong provider code), `other_environment` (the message
names another environment than the key's) or `too_large`.

## TRequestHandler

Kind: type.

```ts
export type TRequestHandler = (request: Request) => Promise<Response>;
```

A server as one function, for any runtime with web `Request` and `Response`.

## TScreenTokenCheck

Kind: type.

```ts
export type TScreenTokenCheck =
  | { ok: true; claims: TVerifiedScreenClaims }
  | { ok: false };
```

The claims, or `ok: false` for a token that must not be trusted.

## TTokenGrant

Kind: type.

```ts
export type TTokenGrant =
  | {
      type: typeof AUTHORIZATION_CODE_GRANT;
      code: string;
      redirectUri: string;
      codeVerifier: string | null;
      resource: string | null;
    }
  | {
      type: typeof REFRESH_TOKEN_GRANT;
      refreshToken: string;
      resource: string | null;
    };
```

What LISA asks your token address for. Narrow it by `type`.

## TTokenOutcome

Kind: type.

```ts
export type TTokenOutcome =
  | { ok: true; token: string; expiresAt: string; scopes: string[] }
  | IRefused;
```

The installation token and its scopes, or why there is none.

## TTokenScope

Kind: type.

```ts
export type TTokenScope = (typeof TOKEN_SCOPES)[number];
```

What an installation token may do.

## TVerifiedScreenClaims

Kind: type.

```ts
export type TVerifiedScreenClaims = IScreenTokenClaims & {
  /** `false` when the token does not say. */
  isOrganizationAdmin: boolean;
};
```

The claims of a screen token LISA signed.

## verifyPkce

Kind: function or value.

```ts
export const verifyPkce = ({
  codeVerifier,
  codeChallenge,
}: IPkcePair): boolean
```

Whether `codeVerifier` of the code exchange belongs to the `codeChallenge` of
the sign-in. Compared in constant time. `false` also for a verifier that is not
43 to 128 allowed characters; answer `invalid_grant` then.
