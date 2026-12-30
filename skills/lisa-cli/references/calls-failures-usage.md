# Calls, failures and usage

At the end you see what LISA did with your app.

Before: a developer key in `LISA_DEVELOPER_KEY` and the address in `LISA_URL`. Run the commands in
your project, or name the app with `--app <code>`.

## Read

1. See single calls. You see a table with the action, the outcome, the duration and the execution id.

   ```sh
   npx @vaic/lisa-cli calls --outcome failed
   ```

2. See failures, grouped. At most 7 days.

   ```sh
   npx @vaic/lisa-cli failures
   ```

3. See calls per day, or totals per organization.

   ```sh
   npx @vaic/lisa-cli usage --by-organization
   ```

4. See lifecycle events.

   ```sh
   npx @vaic/lisa-cli events
   npx @vaic/lisa-cli failed-events
   ```

Days are `YYYY-MM-DD` in UTC. Without them you get the last 7 days, at most 31. The next page is
named at the end of the output. `--json` prints LISA's own answer. The filters are in
[commands](commands.md). What each number counts is in
partner reads.

## What your server answered

| Your server | When |
|---|---|
| `200` with your answer | the normal case, also for a refusal |
| `200` `invalid_input` | the input does not match the schema, or the message misses a field |
| `200` `unavailable` | `run` threw, or LISA would refuse its answer. A change ends `unknown` |
| `403` | missing header, wrong signature, old message, unknown key id, other environment |
| `401` | the account token was rejected |
| `404` | unknown Action or address |
| `405`, `413` | another method, a body over 1,100,000 bytes |
| `400` | an event that is not a lifecycle event |
| `500` | `onEvent` threw; LISA sends the event again |

This table is for the SDK's handler. An answer over 1,000,000 bytes is reported to `onError`; LISA
reads it only when your quota is higher. A key named `__proto__` is dropped from every message.

## Find an error

- Set `onError` on the handler. It gets what your code threw and where. The SDK logs nothing.
- Quote `traceId` and `executionId` when you ask about a call.
- The codes and who reports them are in [errors](../../lisa-sdk/references/errors.md).

## What the packages tell LISA

Each request to LISA carries one `User-Agent` header: the package, its version, the command or
`server`, and the major version of Node or Bun. No host name, user name or path. It decides nothing.
