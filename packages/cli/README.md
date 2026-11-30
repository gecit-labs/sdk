# @userelay/cli

Relay from your terminal.

```bash
npm install -g @userelay/cli
```

Node 20+.

## Sign in

You need an account on a Relay deployment and an API key from Settings in its
console.

```bash
export RELAY_BASE_URL=https://relaymesh.io   # your deployment
pbpaste | relay login                        # reads the key from stdin
relay whoami
```

Or per command: `relay --url https://relaymesh.io runs list`.

There is no default host — it refuses to run without one. `login` checks the
key before storing it, and takes it from stdin so it stays out of your shell
history.

In CI, set `RELAY_API_KEY` instead of logging in. The environment wins over
stored config, so a machine behaves the same as the command you tested by hand.

## Try it on demo data

A run without `--live` reads Relay's built-in demo orgs. It signs in to
nothing and touches no real system.

```bash
relay runs start --source salesforce --dest attio --watch
```

It scouts both sides, plans the mapping, rehearses it, and then stops at the
approval gate and prints what it is waiting for. `--watch` keeps following
until the run finishes, so carry on in a second terminal, or press Ctrl+C: that
stops the watching, not the run.

Read the plan before you answer it:

```bash
relay runs list              # the ones waiting on a person come first
relay runs show run-2026...  # stages, the cost estimate, the open question
```

Then decide:

```bash
relay runs approve run-2026...
relay runs reject run-2026... --note "the stage mapping is wrong"
```

Both need a key minted with the `runs:approve` scope. Ordinary keys can start
migrations, read the plan and answer questions about fields, but not sign off.
At the gate, use `approve` or `reject`: `reply` and `tell` need the same scope
there, and anything the gate can't read as one or the other leaves the run
waiting.

After approval the run carries on to the end. `relay runs show` is where you
see what each stage did. A run that says `completed` finished; whether the
result is what you wanted is still yours to check.

## Your own systems

```bash
# One login per system. The secret is read from stdin; add --token if it is an
# API token rather than a password.
pbpaste | relay creds put sf/readonly --system salesforce --username svc-migration@acme.com
pbpaste | relay creds put attio/readonly --system attio --username ops@acme.com

relay runs start --live \
  --source salesforce --source-url https://acme.my.salesforce.com --source-credential sf/readonly \
  --dest attio --dest-url https://app.attio.com --dest-credential attio/readonly \
  --watch
```

`--live` points the agents at real orgs, so both entry URLs are required and
must be `https`. The deployment has to be set up for live runs, and storing a
login needs the `credentials:write` scope.

`--live` is not a switch that writes. A run started from the CLI reads the real
systems and rehearses; this tool has no way to start one that writes to the
destination.

## The rest

```bash
relay runs reply run-2026... "skip Deal_Registration__c"   # answer what it asked
relay runs tell run-2026... skip the custom objects        # say something to a working run
relay runs pause run-2026...
relay runs resume run-2026...
relay runs stop run-2026...                                # stop a working run; anything written is rolled back
relay credits
relay usage run-2026...
```

`stop` takes effect at the run's next checkpoint, so it is for a run that is
working. End one that is waiting at the gate with `reject`.

Everything goes over HTTP through [`@userelay/sdk`](../sdk).

## License

Apache-2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE).
