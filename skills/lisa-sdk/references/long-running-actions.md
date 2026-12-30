# Long-running Actions

At the end your Action answers at once, and you send the result later.

Before: [an Action](write-an-action.md), and an app key from the app page.

## Answer `accepted`

1. Set `maxDurationSeconds` (1 to 14,400) on the Action. The app needs an `events` address.
2. Put the work on a queue and return `accepted(jobId)`. Keep `organizationId` and
   `installationId` with the job.

```ts
const startReport = async (
  warehouse: "vienna" | "munich",
  job: { jobId: string; organizationId: string; installationId: string },
): Promise<void> => {
  console.log("put the report on your queue", warehouse, job.jobId);
};

export const stockReport = defineAction({
  code: "stock_report",
  name: { en: "Prepare a stock report", de: "Bestandsbericht erstellen" },
  description: "Prepares a report of the stock of one warehouse.",
  type: "change",
  dataLeavesEu: false,
  maxDurationSeconds: 600,
  inputSchema: {
    type: "object",
    properties: { warehouse: { type: "string", enum: ["vienna", "munich"] } },
    required: ["warehouse"],
    additionalProperties: false,
  },
  outputSchema: {
    type: "object",
    properties: { parts: { type: "integer" } },
    required: ["parts"],
  },
  run: async ({ warehouse }, context) => {
    const jobId = context.executionId;
    await startReport(warehouse, {
      jobId,
      organizationId: context.organizationId,
      installationId: context.installationId,
    });
    return accepted(jobId);
  },
});

export const reportQueueWorker = async (job: {
  jobId: string;
  organizationId: string;
  installationId: string;
}): Promise<void> => {
  const sent = await lisa.completeJob(job, {
    output: { parts: 1280 },
    retryForMs: 15 * 60_000,
  });
  if (!sent.ok) {
    console.log("LISA did not take the result", sent.status);
  }
};
```

Work you start after the answer does not continue on AWS Lambda. Use a queue.

## Send the result

3. Create one client for your server. It gets and keeps the installation tokens.

```ts
const lisa = createLisaClient({
  lisaUrl: process.env.LISA_URL ?? "https://preview.app.lisa.aicompany.at",
  appKey: env("LISA_APP_KEY"),
});
```

4. In your queue worker, call `completeJob` with the same `jobId` (the function above does). For a
   job that failed, call `failJob(job, { code, effect })`.

`output` must match the Action's `outputSchema`. A job result is at most 256 KiB.

## Refusals

A refusal is `{ ok: false, status, retryAfterSeconds? }`, never an exception.

| `status` | Meaning | The SDK retries a job result |
|---|---|---|
| `unauthorized` | wrong or revoked app key, or the installation is gone or stopped | yes |
| `unknown_job` | LISA does not know the job yet | yes |
| `rate_limited` | over the limit per minute | yes |
| `unavailable`, `not_saved`, `unreachable` | temporary | yes |
| every other | see [errors](errors.md) | no |

The SDK waits 1, 2, 4 … seconds, at most 5 minutes between tries. It retries for one minute. Set
`retryForMs` up to 15 minutes, in a queue worker only. LISA closes a job as `unknown` when
`maxDurationSeconds` passes without a result.

## Notify a person

`lisa.notify(installationId, notification)` shows a notification to a person who used your app.
`type` is a code of `notifications` in the manifest. Use the same `dedupeKey` for a repeat.
The fields are in [the SDK reference](sdk.md#inotification).

## Files a person attached

A field with `"format": "chat-file"` holds a download link. It lives 15 minutes. Download with
`downloadChatFile` **before** you answer, also before `accepted`. Never log or store the link. An
Action with such a field has `type` `change` or `critical`. See
[`downloadChatFile`](sdk.md#downloadchatfile).

## See it locally

5. Start your server with the values `npx @vaic/lisa-cli dev --server …` prints, `LISA_URL` and `LISA_APP_KEY`
   included. Confirm a call in the page. You see it wait, then you see the result that your worker
   sends. `notify` is not answered locally.

The rules are in
the contract, section 5.4.
