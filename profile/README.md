# Invariant Labs

**Agent reliability infrastructure. Ship agents that hold.**

An invariant is a behavioral contract that must remain true while a system runs. We help teams define, test, measure, and enforce those contracts for LLM agents.

```text
Maul  →  Holds  →  Vigil
find       measure     prevent
failures   quality     incidents and spend
```

Site: [getinvariant.sh](https://getinvariant.sh)

## Products

| Product | Question it answers | v0.1 |
|---|---|---|
| **[Maul](https://github.com/invariant-sh/maul)** | How does the agent behave when its dependencies fail or lie? | Adversarial OpenAI-compatible proxy |
| **[Holds](https://github.com/invariant-sh/holds)** | Does the agent reliably complete the intended task? | Suite-first eval harness |
| **[Vigil](https://github.com/invariant-sh/vigil)** | Are unsafe or expensive behaviors stopped in production? | Open policy SDK (gateway later) |

The products share a thesis, not an artificially combined runtime: test failures before deployment, measure quality continuously, then enforce the policies that matter in production.

## How the stack composes

1. **Maul** injects controlled dependency failures and writes `reliability_report.json`.
2. **Holds** runs representative tasks, grades outcomes, and detects regressions against a baseline. Suites can include Maul scenarios.
3. **Vigil** turns reviewed limits into policy: budgets, allowlists, circuit breakers, routing, and audit. Maul findings become **suggestions**, never silent production blocks.

```text
Agent  →  Maul (chaos)  →  Holds (eval)  →  Vigil (policy)
```

## Install

```bash
# Maul — Rust proxy (current published tag)
cargo install --git https://github.com/invariant-sh/maul.git --tag v0.1.0-alpha.1

# Holds — Python eval harness
git clone https://github.com/invariant-sh/holds.git && cd holds && uv sync

# Vigil — Python policy SDK
git clone https://github.com/invariant-sh/vigil.git && cd vigil && uv sync
```

Apache-2.0. Local and air-gapped workflows are a product principle, not an afterthought.

## Community

- [Code of Conduct](../CODE_OF_CONDUCT.md)
- [Contributing](../CONTRIBUTING.md)
- [Security policy](../SECURITY.md)
