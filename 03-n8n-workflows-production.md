# Designing n8n workflows that survive production

Every n8n project has a moment where the workflow stops being a demo. You click **Execute Workflow**, the nodes light up green, the row appears in the database. Then you activate it, and a week later something has gone quietly wrong that nobody noticed for three days.

Clicking Execute gives you a clean, supervised run with fresh credentials. Production gives you duplicate deliveries, a revoked token, an unexpected rate limit, and a payload with one extra field.

## Where "it works when I click Execute" breaks

- **Retries happen whether you planned them or not.** The sender redelivered, or Retry On Fail fired after the write committed.
- **Partial failures.** Node four succeeds, node five fails, and the workflow stops with no record of what was done.
- **Silent errors.** The HTTP Request node returns a `200` containing `{"error": "quota exceeded"}`. Nothing throws, and the data is lost.
- **Credential expiry.** OAuth tokens get revoked and API keys rotate. The failure surfaces at 3am.
- **Rate limits.** A loop that was fast in testing hits a 429 on its four-hundredth iteration.
- **Duplicate runs.** The same event arrives twice, and you create two customers, two invoices, two emails.

Adding nodes does not solve this. Decide, per workflow, what "already done" means, what "failed permanently" means, and where the record of both lives.

## Idempotency: assume every webhook fires twice

Webhook senders retry by design: Stripe for days, GitHub on delivery failure. Your own upstream may retry on timeout after the original request succeeded, because it never saw your `200`.

The defence is a dedupe key stored outside the workflow, checked before any side effect.

```sql
create table processed_events (
  event_id     text primary key,
  source       text not null,
  received_at  timestamptz not null default now()
);

create index on processed_events (received_at);
```

The primary key does the work. Do not check-then-insert; that is a race between concurrent executions. Insert and see whether you won:

```sql
insert into processed_events (event_id, source)
values ($1, $2)
on conflict (event_id) do nothing
returning event_id;
```

A returned row means this execution owns the event. An empty result means another execution already claimed it, and the branch ends. In n8n that is a **Postgres** node with *Execute Query*, then an **If** node on the empty result; enable *Always Output Data* so the no-rows case still produces an item instead of stalling.

### Choosing the key

Use the provider's own identifier where it exists: Stripe's `id`, GitHub's `X-GitHub-Delivery`, your internal outbox row ID. Do not hash the whole payload, since legitimate updates produce different payloads for the same event. Fall back to `source + entity_id + event_type + version` only when no ID is supplied.

Put an expiry on the table: a **Schedule Trigger** workflow deleting rows older than 30 days keeps it small. Redis works the same way with `SET key NX EX 604800`, but Postgres gives you a free audit trail.

Dedupe must happen before the side effect, and the record must survive a later failure in the workflow. Otherwise a retry after a downstream error sees an empty table and runs again. Where that matters, write the dedupe row in the same transaction as the business row, or make the downstream write an upsert.

## Error handling that does something

### The error workflow

In *Workflow Settings*, set **Error Workflow** to a dedicated workflow starting with an **Error Trigger** node. It receives the failed execution's ID, URL, workflow name, node name and error message. Route it to a channel a human reads, with the execution URL so triage is one click. It fires once, after the execution has failed: a safety net, not a retry mechanism.

### Retry versus continue on fail

On any node, open *Settings*:

- **Retry On Fail** with **Max Tries** and **Wait Between Tries (ms)** handles transient blips: a dropped connection, a momentary 503.
- **On Error → Continue (using error output)** routes the bad item somewhere useful, so one failure in a batch does not sink the other 499.
- **Execute Once** runs the node for the first item only. Useful for a setup call; dangerous on collections.

Retry On Fail retries on *any* failure, including a 400 that will never succeed. For external APIs, enable *Never Error* in the HTTP Request node and branch on the status code yourself.

### Transient versus permanent

```
2xx  → success
400, 401, 403, 404, 422 → permanent. Do not retry. Route to dead-letter.
408, 429, 500, 502, 503, 504 → transient. Back off and retry.
```

Permanent failures should fail loudly and immediately. Transient ones should back off non-linearly: a 429 means slow down, not retry in 500ms alongside everyone else.

n8n's built-in retry uses a fixed interval. For exponential backoff, build a loop: an **If** on the status, a **Code** node computing the delay, a **Wait** node, and a path back to the HTTP node. Cap attempts at four or five, then fail.

```js
const attempt = $json.attempt ?? 1;
if (attempt > 5) {
  throw new Error(`Giving up after ${attempt} attempts: ${$json.status}`);
}
return [{ json: { ...$json, attempt: attempt + 1, delayMs: Math.min(1000 * 2 ** attempt, 60000) } }];
```

## Observability

If you cannot answer "what did this workflow do with this event, and when", it is not in production. n8n's execution history is pruned, awkward to query, and stores full item data that may include personal information.

Write one row per execution to a `workflow_runs` table: workflow name, execution ID, correlation ID, status, timings, payload identifiers, error message. Keep full payloads in object storage, referenced by key, with a retention window.

Stamp a correlation ID in a **Code** node and pass it downstream as a header. `$execution.id` is useful, but it will not help you find the record in the provider's dashboard.

Alert to Slack or Telegram from the error workflow: workflow name, failing node, error, execution link, correlation ID. Alert on absence too: a workflow that should run hourly and has not run in three hours is failing more quietly than one that throws.

### What not to log

Never write full request bodies when they contain emails, phone numbers, addresses, payment details, tokens or user free-text. Log identifiers, shapes and counts — `{ userId: "u_812", fields: 6, hasAttachment: true }` — not the body. Redact `Authorization` and `Cookie` headers before any logging node. Store debug payloads encrypted, with a defined retention period.

## Cost and rate control

**Batching.** The HTTP Request node has *Batching*: items per batch and interval between batches. A hundred rows as five batches of twenty, with a pause, behaves very differently from a hundred parallel requests.

**Looping instead of fanning out.** **Loop Over Items** (formerly *Split In Batches*) keeps concurrency at one by default. It is slower and almost always right for a rate-limited API.

**Caching lookups.** A workflow resolving the same country code or price tier on every run should cache in Postgres with a TTL, or use **Execute Once** for a value constant within one run.

n8n also bills per execution, so a loop spinning a sub-workflow per item multiplies cost. Batch the call or process ten items per invocation.

## AI nodes: the output is not a contract

A model returns a string. Your workflow needs an object with a specific shape, and that gap is where production AI workflows break. Treat every response as untrusted input:

1. **Ask for JSON and pin the schema in the prompt.** Use structured output or JSON mode where available. That reduces errors; it does not eliminate them.
2. **Validate in a Code node before anything downstream touches the fields.** Parse inside a `try`, check required keys and types, and throw a typed error rather than letting `undefined` reach a database write.
3. **Set a timeout**, so a hung call does not hold an execution open until the workflow-level timeout.
4. **Have a fallback path.** On validation failure, retry once with a corrective prompt ("your previous output was invalid because X; return only JSON"). If that fails, route to human review or a deterministic rule-based path, never a silent default.
5. **Log the prompt version and model name.** When output quality shifts, you need to know which change caused it.

```js
let out;
try {
  out = JSON.parse($json.text);
} catch {
  throw new Error("Model returned non-JSON");
}
if (typeof out.category !== "string" || !Array.isArray(out.tags)) {
  throw new Error("Model output failed schema check");
}
return [{ json: out }];
```

Temperature near zero and a schema simple enough not to be half-satisfied also help.

## Worked example: webhook to Supabase with retry and alerting

A workflow that receives an order event, validates it, writes to Supabase, calls a fulfilment API, and alerts on failure.

**1. Webhook** — POST, production URL, *Respond: Immediately*. Respond inside the sender's timeout; do the work after.

**2. Code (normalise)** — reject malformed payloads and attach the dedupe key.

```json
{
  "name": "Normalise",
  "type": "n8n-nodes-base.code",
  "typeVersion": 2,
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "const b = $json.body ?? {};\nif (!b.event_id || !b.order?.id) throw new Error('bad payload');\nreturn [{ json: { eventId: b.event_id, order: b.order } }];"
  }
}
```

**3. Postgres (dedupe)** — the `insert ... on conflict do nothing returning` above, against `processed_events`, with *Always Output Data* on.

**4. If (is new)** — did the query return a row? The false branch ends the workflow. This is the idempotency guarantee.

**5. HTTP Request (fulfilment API)** — *Never Error* enabled, timeout set, retry handled by the loop rather than by node settings.

```json
{
  "name": "Create Fulfilment",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.2,
  "retryOnFail": false,
  "onError": "continueErrorOutput",
  "parameters": {
    "method": "POST",
    "url": "https://api.example.com/fulfilments",
    "options": { "response": { "response": { "neverError": true } }, "timeout": 15000 }
  }
}
```

**6. If (transient)** — status in `[408, 429, 500, 502, 503, 504]` and `attempt < 5` → **Wait** with the computed backoff → back to step 5.

**7. Postgres (write order)** — upsert on `order_id`, so a retry after partial success does not duplicate.

**8. Error branch** — log to `workflow_runs` with status `failed`, error message and correlation ID, then alert Slack or Telegram.

The shape matters more than the specifics: dedupe first, validate before side effects, retry only what is retryable, record everything, and make failure visible.

## Production checklist

- [ ] Dedupe key defined, stored outside the workflow, checked before the first side effect.
- [ ] Downstream writes are upserts.
- [ ] Error Workflow set, pointed at a channel someone reads.
- [ ] Retries bounded, with backoff; 4xx excluded.
- [ ] Every HTTP call has an explicit timeout.
- [ ] Webhook responds immediately; work happens after.
- [ ] Correlation ID generated and propagated.
- [ ] One row per execution in a queryable table.
- [ ] No PII, tokens or credentials in logs or execution history.
- [ ] Retention policy on logs, payloads and the dedupe table.
- [ ] Large loops batched, with a wait between batches.
- [ ] Model output parsed and schema-checked, with a fallback path.
- [ ] Credential expiry known and tracked.
- [ ] Alert for "workflow has not run when it should have".
- [ ] A documented way to replay a failed event without duplicating its effects.

If replaying one event safely is impossible, the design is not finished.
