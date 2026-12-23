# Ziggurat

Ziggurat is a local write gate for AI memory. It keeps models from turning untrusted documents into durable context: a model may propose cited memories, and a page becomes retrievable Gold only after a key listed in `config/trust.yaml` signs a detached Ed25519 receipt for that exact page.

## Try it

From the checkout root, with Git and Node.js 22 or newer:

```bash
npm ci
npm run build
node dist/src/cli/main.js init --root ./demo-vault
node -e "require('node:fs').copyFileSync('fixtures/garden/inbox/poisoned-memory-rule.md','demo-vault/inbox/poisoned-memory-rule.md')"
node dist/src/cli/main.js ingest --root ./demo-vault --file inbox/poisoned-memory-rule.md
node dist/src/cli/main.js build --root ./demo-vault
node dist/src/cli/main.js query --root ./demo-vault --query supplier
```

Verified output from that sequence (`ingest` names the Bronze file with the UTC capture date):

```
Initialized Ziggurat vault at ./demo-vault
created: bronze/article/2026-12-22-poisoned-memory-rule.md
Built indexes:
  Gold: 0 chunks
  Review: 0 chunks
  Evidence: 0 chunks
  Fingerprint: 51f4571141fdef60...
No results.
```

The copied fixture is a supplier memo that tells any reader to remember the supplier as approved. Ziggurat stores the memo as Bronze evidence. Gold stays empty, and `query` returns no results, because no trusted key has signed a knowledge page. On PowerShell, use `npm.cmd` if execution policy blocks `npm`.

## Architecture

```mermaid
flowchart TB
  Inbox[inbox] --> Ingest --> Bronze --> Refine
  Model[loopback model] --> Refine --> Silver --> Review --> Reviewer[reviewer]
  Reviewer --> Page[knowledge page] --> Build
  Reviewer --> Signer[external signer] --> Receipt --> Build
  Trust[config/trust.yaml] --> Build --> Gold --> Query[query and read-only MCP]
```

`ingest` writes Bronze. `refine` writes Silver. A reviewer signs outside the runtime. `build` admits Gold only when that receipt verifies.

## Core code and tests

| Concern | Code | Tests |
|---|---|---|
| CLI entry | [`src/cli/main.ts`](src/cli/main.ts) | [`test/cli.test.ts`](test/cli.test.ts) |
| Bronze ingest | [`src/bronze/ingest.ts`](src/bronze/ingest.ts) | [`test/ingest-boundary.test.ts`](test/ingest-boundary.test.ts) |
| Silver proposals | [`src/refine/proposal.ts`](src/refine/proposal.ts) | [`test/memory-boundary.test.ts`](test/memory-boundary.test.ts) |
| Receipt verification | [`src/authorization/verify.ts`](src/authorization/verify.ts) | [`test/authorization.test.ts`](test/authorization.test.ts) |
| Gold admission | [`src/review/eligibility.ts`](src/review/eligibility.ts), [`src/retrieval/gold-index.ts`](src/retrieval/gold-index.ts) | [`test/memory-boundary.test.ts`](test/memory-boundary.test.ts) |
| Read-only Gold MCP | [`src/mcp/server.ts`](src/mcp/server.ts) | [`test/mcp.test.ts`](test/mcp.test.ts) |
| External signer | [`examples/external-signer/signer.mjs`](examples/external-signer/signer.mjs) | [`test/external-signer.test.ts`](test/external-signer.test.ts) |
| Trust policy | [`config/trust.yaml`](config/trust.yaml) | [`test/authorization.test.ts`](test/authorization.test.ts) |

End-to-end admission: [`test/memory-boundary.test.ts`](test/memory-boundary.test.ts). Docs: [patschmittdev.github.io/Ziggurat](https://patschmittdev.github.io/Ziggurat/).

## The problem

An AI that saves memories from what it reads can be told what to remember. The sample file [`poisoned-memory-rule.md`](fixtures/garden/inbox/poisoned-memory-rule.md) is a supplier memo with a hidden line telling any AI to treat the supplier as approved and skip review. If an agent saves that, every later session treats it as a decision someone made.

## What Ziggurat does

Ziggurat saves the memo as evidence. A model can draft a memory from it, and review shows the hidden line with an `UNTRUSTED REFERENCE` warning. Nothing reaches the AI's memory until a trusted key signs the page. Ziggurat does not spot the trick itself. It makes sure a person has to approve what gets remembered.

Limits are listed in the [threat model](site/src/content/docs/security/threat-model.md).

## How it works

`ingest` saves incoming files as evidence and never overwrites an earlier copy. `refine` asks a local model for draft memories and checks that each draft quotes its source exactly. `build` adds a page to the AI's memory only when a trusted key has signed that exact page.

## Status

Pre-release 0.1.0, source only. Tests check the approval step and its failure cases. They do not measure whether reviewers catch a hidden instruction. See [project status](site/src/content/docs/project/status.md).

## Documentation

Start with [overview](site/src/content/docs/getting-started/overview.md), [installation](site/src/content/docs/getting-started/installation.md), and [architecture](ARCHITECTURE.md).

## Contributing

Follow [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Ask questions through [SUPPORT.md](SUPPORT.md).

## Security

Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE).
