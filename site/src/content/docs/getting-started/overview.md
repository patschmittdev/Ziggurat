---
title: Overview
description: What Ziggurat is and how a signed page becomes memory an AI can read.
---

Ziggurat decides what an AI is allowed to remember. A model can suggest a memory
with citations to stored sources. The suggestion stays a draft until a trusted
reviewer signs the finished page with a key Ziggurat does not hold.

## The boundary in one paragraph

A signature shows that a trusted key approved this exact page. It does not show
that the page is true or that the reviewer read it carefully. See
[Bronze, Silver, and Gold](../concepts/tiers.md), the
[human authority boundary](../concepts/human-authority-boundary.md), and the
[enforced boundaries](../security/guarantees.md#enforced-boundaries).

## What this is for

Use Ziggurat when you want persistent retrieval context for an AI system and you are not
willing to let the AI system decide what enters it. It addresses agent memory and
context poisoning, described by
[OWASP ASI06 - Memory & Context Poisoning](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)
and [MITRE ATLAS AML.T0080 - AI Agent Context Poisoning, Memory](https://d3fend.mitre.org/offensive-technique/attack/AML.T0080/):
untrusted content enters a durable store and silently influences later model behaviour.

## How it differs from other agent-memory systems

[Mem0's add pipeline](https://docs.mem0.ai/core-concepts/memory-operations/add)
supports automatic memory extraction.
[Letta agents](https://docs.letta.com/v1-sdk/concepts/stateful-agents) can edit
their memory blocks through tools, and
[Zep](https://help.getzep.com/adding-messages.md) extracts facts into a context
graph from conversation messages.

Tools like Mem0, Letta, and Zep let the AI save memories on its own. Ziggurat
makes a person approve each memory first. That is a trade-off: more control, more
review work. Ziggurat does not integrate with these products.

Limits are listed in the [threat model](../security/threat-model.md#explicit-non-guarantees-and-residual-risks).

:::caution[Gold is authorization, not truth]
Gold carries no truth or safety guarantee; see
[provenance and authority](../concepts/provenance-and-authority.md).
:::

## Where to go next

- [Installation](./installation.md) builds the CLI from source and verifies
  it.
- [Your first vault](./first-vault.md) creates a vault and captures
  evidence.
- [The garden walkthrough](./garden-walkthrough.md) prepares the poisoned-memory
  fixture vault and explains the separate end-to-end automated test and remaining
  manual steps.
- [The human authority boundary](../concepts/human-authority-boundary.md) explains why the
  boundary is a capability rather than a convention.
- [Threat model](../security/threat-model.md) covers assets, actors, assumptions, and
  residual risk.

## Canonical specifications

- [ARCHITECTURE.md](https://github.com/patschmittdev/Ziggurat/blob/main/ARCHITECTURE.md)
- [Threat model](../security/threat-model.md)
- [docs/authorization-protocol.md](https://github.com/patschmittdev/Ziggurat/blob/main/docs/authorization-protocol.md)
- [docs/local-model-protocol.md](https://github.com/patschmittdev/Ziggurat/blob/main/docs/local-model-protocol.md)
