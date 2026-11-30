# Relay SDK and CLI

The client side of [Relay](https://relaymesh.io) — agent infrastructure for
moving a company off a legacy system. Apache-2.0.

| | npm | what it is |
|---|---|---|
| [`packages/sdk`](packages/sdk) | [`@userelay/sdk`](https://www.npmjs.com/package/@userelay/sdk) | Start a migration from your own code, watch it, answer it |
| [`packages/cli`](packages/cli) | [`@userelay/cli`](https://www.npmjs.com/package/@userelay/cli) | The same verbs from a terminal or from CI |

```bash
npm install @userelay/sdk       # a library: import it
npm install -g @userelay/cli    # a command: `relay`
```

Relay's backend is private; these two packages are not. They are a typed way to
call an HTTP API you already have a key for. They do the same things, so pick
by where you are working: the SDK inside your own product or scripts, the CLI
at a terminal or in CI.

## Try it

You need an account on a Relay deployment and an API key from Settings in its
console. Then, against demo data:

```bash
export RELAY_BASE_URL=https://relaymesh.io   # your deployment
pbpaste | relay login                        # reads the key from stdin

relay runs start --source salesforce --dest attio --watch
```

That runs a whole migration against Relay's built-in demo orgs: it reads both
sides, plans the mapping, rehearses it, and stops for a person to approve. The
[CLI README](packages/cli) carries on from there. The
[SDK README](packages/sdk) does the same from code; it takes the key from
`RELAY_API_KEY`, not from `relay login`.

## Working on them

```bash
npm install
npm run build
npm test
```

An npm workspace. The SDK has zero runtime dependencies and targets Node 18+;
the CLI depends on the SDK and on `commander`, which needs Node 20+. Both build
with `tsc`.

## Releases

`npm stage publish` from CI, approved with 2FA before anything reaches the
registry. Each version carries a Sigstore provenance attestation binding it to
the commit it was built from — verify with `npm audit signatures`.

## Licence

Apache-2.0. See [LICENSE](packages/sdk/LICENSE) and [NOTICE](packages/sdk/NOTICE).
