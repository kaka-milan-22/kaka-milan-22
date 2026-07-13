# Kaka

**Building least-privilege infrastructure for non-human callers.**

I'm a platform / DevOps engineer working across Kubernetes, networking, Zero Trust,
and real-time systems. My open-source work applies cryptographic and policy boundaries
to AI agents: let them use privileged capabilities without inheriting raw secrets or
unconstrained authority.

[![Blog](https://img.shields.io/badge/blog-kakacn.com-59636e?style=flat-square)](https://blog.kakacn.com/)
[![Focus](https://img.shields.io/badge/focus-agent%20security-64748b?style=flat-square)](https://github.com/kaka-milan-22/AnB)

## Current focus

```text
untrusted agent  →  constrained interface  →  policy / custody boundary  →  capability
                      MCP · CLI · JSON          mTLS · allowlists             secrets · K8s · EVM
```

Prompt instructions are guidance. Security guarantees belong below the model—in
identity, authorization, key custody, policy enforcement, and auditable execution.

## Featured work

| Project | What it does | Boundary |
|---|---|---|
| **[AnB](https://github.com/kaka-milan-22/AnB)** · Go | Self-hosted secrets vault and compact KMS for AI agents | The client keeps ciphertext; a separate mTLS daemon holds the master key |
| **[AnB MCP](https://github.com/kaka-milan-22/AnB_MCP)** · Go | Lets agents use secrets through MCP without returning plaintext | Dedicated identity, scoped authorization, command allowlists, redacted output |
| **[kops](https://github.com/kaka-milan-22/kops)** · Python | Read-only Kubernetes diagnostics exposed as structured MCP tools | Hardcoded safe verbs, validated inputs, bounded output |
| **[wallet](https://github.com/kaka-milan-22/wallet)** · Python | Agent-native EVM wallet with machine-readable workflows | Policy gates, idempotency, audit trail, isolated signing path |

Also building **[kind-reminder](https://github.com/kaka-milan-22/kind-reminder)** for
single-node task orchestration and **[Encipherr](https://github.com/kaka-milan-22/aes_cli)**
for local AES-256-GCM encryption. **[agent-vault](https://github.com/kaka-milan-22/agent-vault)**
is the TypeScript predecessor to AnB and established its placeholder-based redaction model.

## Engineering principles

| Principle | Practical consequence |
|---|---|
| Least privilege by construction | Give each agent only the identity, commands, and resources required for one job |
| Separate custody from execution | The component performing work should not own the root secret or signing key |
| Enforce below the prompt | Safety controls live in code and policy, not in instructions the model may ignore |
| Design for machines | Stable CLIs, structured JSON, idempotency, bounded output, and useful audit trails |

`Go` · `Python` · `Kubernetes` · `MCP` · `mTLS / PKI` · `AES-GCM` · `EVM` · `Terraform`
