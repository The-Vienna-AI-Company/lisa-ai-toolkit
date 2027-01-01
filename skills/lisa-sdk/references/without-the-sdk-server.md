# Server without the SDK

At the end you have a server in plain Node `http` that LISA can call. You can write the same in any
language.

Before: the contract is the rule. The whole server is
server.mjs.

## Check the signature

LISA sends these headers: `webhook-id`, `webhook-timestamp` (seconds), `webhook-signature`
(`v2a,<base64>`, several separated by spaces) and `lisa-key-id`.

1. Refuse a message without them, with an unknown key id, or more than 300 seconds old or ahead.
2. Build the bytes `<provider code>.<webhook-id>.<webhook-timestamp>.` followed by the raw body.
3. Take the SHA-256 of these bytes. Verify the Ed25519 signature over the digest.
4. Each key belongs to one environment. A message that names another is refused.

`whpk_` is followed by the base64 of the 32 raw bytes of the public key.

```js
const ED25519_SPKI_PREFIX = "302a300506032b6570032100";

const publicKeyOf = (whpk) =>
  createPublicKey({
    key: Buffer.concat([
      Buffer.from(ED25519_SPKI_PREFIX, "hex"),
      Buffer.from(whpk.slice("whpk_".length), "base64"),
    ]),
    format: "der",
    type: "spki",
  });

const keyOfMessage = (headers, keys) => {
  const id = headers["webhook-id"];
  const timestamp = headers["webhook-timestamp"];
  const key = keys.find((entry) => entry.keyId === headers["lisa-key-id"]);
  const age = Math.abs(Date.now() / 1000 - Number(timestamp));
  if (!id || !timestamp || !key || !(age <= 300)) {
    return null;
  }
  return key;
};

export const signedEnvironment = (headers, { body, keys, providerCode }) => {
  const key = keyOfMessage(headers, keys);
  if (!key) {
    return null;
  }
  const digest = createHash("sha256")
    .update(
      `${providerCode}.${headers["webhook-id"]}.${headers["webhook-timestamp"]}.`,
    )
    .update(body)
    .digest();
  const isSigned = String(headers["webhook-signature"])
    .split(" ")
    .filter((candidate) => candidate.startsWith("v2a,"))
    .slice(0, 3)
    .some((candidate) =>
      verify(
        null,
        digest,
        publicKeyOf(key.publicKey),
        Buffer.from(candidate.slice("v2a,".length), "base64"),
      ),
    );
  return isSigned ? key.environment : null;
};
```

A wrong signature is `403` with this body, never `401`:
`{ "status": "error", "error": { "code": "unauthorized_config", "effect": "none" } }`.

## Answer an Action

LISA posts to `{url}/actions/{action}`.

```json
{
  "contractVersion": 1,
  "executionId": "execution-1",
  "environment": "sandbox",
  "provider": "acme_parts",
  "action": "stock_lookup",
  "release": "1.0.0",
  "installationId": "installation-1",
  "organizationId": "organization-1",
  "principal": {
    "id": "person-1",
    "locale": "de"
  },
  "input": {
    "partNumber": "A-100"
  },
  "settings": {},
  "trace": {
    "traceId": "execution-1",
    "surface": "chat"
  },
  "deadlineMs": 30000
}
```

Answer with one of three shapes: it worked, the work takes longer, or it did not work.

```json
{
  "status": "ok",
  "output": {
    "partNumber": "A-100",
    "available": 4
  }
}
```

```json
{
  "status": "accepted",
  "job": {
    "id": "execution-1"
  }
}
```

```json
{
  "status": "error",
  "error": {
    "effect": "none",
    "code": "not_found"
  }
}
```

```js
const refusal = (code) => ({
  status: "error",
  error: { effect: "none", code },
});

const ACTIONS = {
  stock_lookup: ({ input }) => {
    if (input.partNumber !== "A-100") {
      return refusal("not_found");
    }
    return { status: "ok", output: { partNumber: "A-100", available: 4 } };
  },
  stock_report: ({ executionId }) => ({
    status: "accepted",
    job: { id: executionId },
  }),
};
```

Apply a change once per `executionId`.

## `/check` and events

LISA posts this to `{url}/check`:

```json
{
  "type": "signature_check"
}
```

Answer `200` with:

```json
{
  "status": "ok"
}
```

LISA posts events to your `events` address. Answer `2xx` only after you stored it. Ignore an
`eventId` you have seen. This example keeps them in memory; use your database.

```json
{
  "type": "account_connected",
  "eventId": "0f3a5c7e-1b2d-4e6f-8a9b-0c1d2e3f4a5b",
  "occurredAt": "2027-01-11T09:30:00.000Z",
  "organizationId": "mJc2f7b1u0m8n5w3v9d4e6h8k0p2r4t6y8a0c2e4g6i",
  "installationId": "1b2c3d4e-5f60-4718-9a2b-3c4d5e6f7081",
  "provider": "acme_parts",
  "release": "1.0.0",
  "connection": "personal",
  "principalId": "q0t8m1mJ0m9o2m1l9b0uS1yXr3lq0cQ4s2rQJZr8m2E",
  "accountSubject": "4711"
}
```

```js
const storedEvents = new Map();

const storeEvent = (event) => {
  if (!storedEvents.has(event.eventId)) {
    storedEvents.set(event.eventId, event);
  }
};
```

## Route the messages

```js
const BASE_PATH = "/lisa/v1";

const answerOf = (path, message) => {
  if (path === `${BASE_PATH}/check`) {
    return [200, { status: "ok" }];
  }
  if (path === `${BASE_PATH}/events`) {
    storeEvent(message);
    return [200, { status: "ok" }];
  }
  if (
    !Object.hasOwn(ACTIONS, message.action) ||
    path !== `${BASE_PATH}/actions/${message.action}`
  ) {
    return [404, refusal("not_found")];
  }
  return 200, ACTIONS[message.action];
};

const bodyOf = async (request) => {
  const chunks = [];
  let size = 0;
  for await (const chunk of request) {
    size += chunk.length;
    if (size > 1_100_000) {
      return null;
    }
    chunks.push(chunk);
  }
  return Buffer.concat(chunks);
};

export const createLisaServer = ({ keys, providerCode }) =>
  createServer(async (request, response) => {
    const send = (status, answer) => {
      response.writeHead(status, { "content-type": "application/json" });
      response.end(JSON.stringify(answer));
    };
    const body = await bodyOf(request);
    if (request.method !== "POST" || body === null) {
      response.writeHead(body === null ? 413 : 405).end();
      return;
    }
    const environment = signedEnvironment(request.headers, {
      body,
      keys,
      providerCode,
    });
    const message = environment ? JSON.parse(body.toString("utf8")) : null;
    if (!message || (message.environment ?? environment) !== environment) {
      send(403, refusal("unauthorized_config"));
      return;
    }
    send(
      ...answerOf(new URL(request.url, "http://localhost").pathname, message),
    );
  });
```

## Send the result of a long job

5. Ask for a token with your app key: `POST /api/partner/token`.

```json
{
  "installationId": "installation-1",
  "scopes": [
    "job_results"
  ]
}
```

The answer has `token`, `expiresAt` and `scopes`.

6. Send the result with that token: `POST /api/partner/events`.

```json
{
  "type": "job.completed",
  "output": {
    "parts": 1280
  },
  "organizationId": "organization-1",
  "installationId": "installation-1",
  "job": {
    "id": "execution-1"
  }
}
```

The answer has `status`: `settled` or `duplicate`. Retry `409`, `429`, `503` and `401` with growing
pauses, for at most 15 minutes.

```js
const postToLisa = async (url, { bearer, body }) => {
  const response = await fetch(url, {
    method: "POST",
    headers: {
      authorization: `Bearer ${bearer}`,
      "content-type": "application/json",
    },
    body: JSON.stringify(body),
  });
  return response.json();
};

export const completeJob = async (job, { lisaUrl, appKey, output }) => {
  const { token } = await postToLisa(`${lisaUrl}/api/partner/token`, {
    bearer: appKey,
    body: { installationId: job.installationId, scopes: ["job_results"] },
  });
  return postToLisa(`${lisaUrl}/api/partner/events`, {
    bearer: token,
    body: {
      type: "job.completed",
      output,
      organizationId: job.organizationId,
      installationId: job.installationId,
      job: { id: job.jobId },
    },
  });
};
```

## Next

Save your app as a draft: [publishing without the SDK](../../lisa-cli/references/without-the-sdk-publishing.md).
