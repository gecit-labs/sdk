# @userelay/sdk

Move a company off a legacy system, from your own code.

```bash
npm install @userelay/sdk
```

Zero runtime dependencies. Node 18+.

## Configure

```bash
RELAY_API_KEY=relay_sk_...            # Settings → API keys, in the console
RELAY_BASE_URL=https://relaymesh.io   # your deployment
```

Or pass both to the constructor. There is no default host — it throws if the
base URL is unset, rather than sending your key somewhere you didn't choose.

## Try it on demo data

A `fixture` run reads Relay's built-in demo orgs. It signs in to nothing and
touches no real system, so it is the way to see the whole pipeline first.

```ts
import { Relay, approvalCard } from "@userelay/sdk";

const relay = new Relay(); // RELAY_API_KEY and RELAY_BASE_URL

const run = await relay.runs.create({
  mode: "fixture",
  source: { system: "salesforce", orgLabel: "Demo Salesforce" },
  dest: { system: "attio", orgLabel: "Demo Attio" },
});

for await (const event of relay.runs.watch(run.runId)) {
  if (event.type === "done") {
    console.log(`Finished: ${event.status}`);
    break;
  }
  if (event.type !== "run") continue;

  console.log(event.record.status, "-", event.view.headline);

  // The plan is ready and nothing has been written. Put it in front of a person.
  const card = approvalCard(event);
  if (card) {
    console.log(card.summary);
    console.log(`${card.objectsMapped} objects mapped, ${card.unmappedFields.length} fields left behind`);
  }
}
```

`create()` returns as soon as the run is queued. `watch()` reconnects on its
own and ends only when the run does, so while a run is waiting on a person the
loop above simply waits with it. Every event carries the whole run state rather
than a delta, so a reconnect can't miss a transition.

To stop watching without stopping the run, pass `{ signal }` and abort it.
`relay.runs.stop(id)` is what stops the run.

## Questions and the approval gate

A run rests when it needs a person, and says why in `view.pendingQuestion`.
There are two kinds of rest, and they are not the same permission:

| `record.status` | it is waiting for | a default key can answer |
|---|---|---|
| `awaiting-input` | a sign-in, or a question about a field | yes |
| `awaiting-approval` | someone to approve the plan | no — needs `runs:approve` |

```ts
const question = event.view.pendingQuestion;
if (question) {
  const reply = await askSomeone(question.question, question.options); // your UI, your pager
  await relay.runs.answer(run.runId, reply, question.id);
}
```

Don't answer in a loop. At the gate any answer is the decision, and `"yes"` is
an approval: code that replies `"yes"` to whatever is pending approves
migrations nobody read.

Approval is deliberately a separate scope, which is not in the default set:

```ts
import { MissingScopeError } from "@userelay/sdk";

try {
  await relay.runs.approve(run.runId); // or relay.runs.reject(run.runId, "why")
} catch (err) {
  if (err instanceof MissingScopeError) {
    // Expected on an ordinary CI key. Hand it to a person.
  }
}
```

Default scopes are `runs:read`, `runs:write` and `usage:read` — enough to start
a migration, watch it, read the plan and answer questions about fields.

## When it finishes

The stream ends with a `done` event carrying the final status: `completed`,
`failed`, `rejected` or `aborted`.

```ts
const { record, view } = await relay.runs.get(run.runId);
for (const stage of view.stages) console.log(stage.id, stage.status, stage.detail ?? "");
if (record.error) console.error(record.error);
```

`completed` means the run reached the end of its pipeline. Read the stages
before you treat a migration as accepted.

## Your own systems

```ts
const run = await relay.runs.create({
  mode: "live",
  source: {
    system: "salesforce",
    orgLabel: "Acme prod",
    entryUrl: "https://acme.my.salesforce.com",
    credentialPath: "sf/readonly",
  },
  dest: {
    system: "attio",
    orgLabel: "Acme Attio",
    entryUrl: "https://app.attio.com",
    credentialPath: "attio/readonly",
  },
});
```

`live` points the agents at real orgs. Both sides need an `https` entry URL and
a stored login (see Credentials), and the deployment has to be set up for live
runs. While it works, someone may need to clear an SSO or MFA prompt: when
`event.liveViewUrl` is set, hand that URL to a person.

A live run still only rehearses unless it was created with `execute: true`.
That asks for a run that can write; it approves nothing. Nothing reaches the
destination until someone holding `runs:approve` approves the plan.

## Errors

| | means | retry? |
|---|---|---|
| `InsufficientCreditsError` | 402, out of credits | never |
| `MissingScopeError` | 403, this key can't do that — carries `.scope` | never |
| `AuthenticationError` | 401, key absent, revoked, or expired | never |
| `NotFoundError` | 404, or not yours — the API doesn't distinguish | never |
| `RelayError` | anything else, with `.status` | maybe |

`GET`s retry through connection errors and 5xx. `POST`s never retry: run
creation has no idempotency key, so a replayed request is a second migration
against a real org. If `create()` times out, check `relay.runs.list()` before
trying again.

## Credits

One credit is one US cent.

```ts
const { balance, entries } = await relay.credits.balance();
const usage = await relay.credits.usage(run.runId);
```

Rehearsals are free; only a real cutover is billed. A run that exhausts its
balance rests instead of failing — top up and call `relay.runs.resume(id)`.

## Credentials

```ts
await relay.credentials.put("sf/readonly", {
  system: "salesforce",
  username: "svc-migration@acme.com",
  password: process.env.SF_PASSWORD,
});
```

Needs `credentials:write`. Secrets can't be read back; there is no endpoint
that unseals one.

## Not in this client

- **Minting or revoking keys** — needs a console session.
- **Adding credits** — operator-side only.
- **Driving the browser during a takeover** — `runs.takeover()` returns a URL
  for a person to open.

## License

Apache-2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE).
