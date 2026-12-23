# AegisGate Security

**Secure every AI interaction. Prove it.**

Self-hosted, open-source AI security. Five products, one posture: deterministic
detection, published receipts, no claims we haven't run.

[![Website](https://img.shields.io/badge/website-aegisgatesecurity.io-blue)](https://aegisgatesecurity.io)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](https://www.apache.org/licenses/LICENSE-2.0)

---

## The Products

| Product | What it does |
|---------|--------------|
| [Platform](https://github.com/aegisgatesecurity/aegisgate-platform) | The AI security gateway — inspects every request and response across MCP, A2A, ACP, and HTTP: secrets, PII, prompt injection, exfil chains, 30+ compliance frameworks. One binary, air-gap ready. |
| [Scanner](https://github.com/aegisgatesecurity/aegisgate-scanner) | Static analysis for AI artifacts — agent skills, RAG corpora, model configs, CI. Runs as a CLI or GitHub Action; gates every repo in this org on every push. |
| [Rampart](https://github.com/aegisgatesecurity/aegisgate-rampart) | Local firewall for AI coding tools — a MITM proxy that catches secrets, PII, and injection before they leave your machine. Zero telemetry. |
| [Lens](https://github.com/aegisgatesecurity/aegisgate-lens) | Browser extension that scans prompts in 12 AI chat tools for PII, secrets, and injected instructions — 100% on-device, free forever. |
| [MCP](https://github.com/aegisgatesecurity/aegisgate-mcp) | Standalone Model Context Protocol security server — deterministic detection layers, SSE streaming, zero module dependencies. |

## The Posture: Receipts, Not Claims

We publish what we ran, not what we believe:

- **The census.** The scanner's reference-corpus census reproduces to the
  finding — same corpus, same version, same count, every time. Every release
  ships with the number and the recipe.
- **Pre-registered drills.** When we test, predictions are written down
  before the run. Our 17-case collaboration with
  [Bloom Labs](https://github.com/aegisgatesecurity/aegisgate-scanner/blob/main/THANKS.md)
  published both sides' errors — the comparison is only credible because
  neither side got to retune quietly.
- **Quiets are published.** A deterministic scanner can name what it does not
  catch and why. We do.
- **We find our own dead code and say so.** The wiring-audit lesson is
  standing policy: a detector that isn't invoked is a bug, and the fix ships
  with a regression test that makes the class unforgivable.
- **Every repo in this org is gated by our own scanner on every push** —
  including this one.

## Try It

```sh
# Scan a repository for AI-artifact threats (CI or local)
aegisgate-scanner scan ./my-repo --format sarif -o findings.sarif

# Gate a repo in CI — the same workflow we run on all of ours
# .github/workflows: aegisgatesecurity/.github @ aegisgate-scan.yml
```

Apache 2.0. Everything is free, self-hosted, and offline-capable — the
air-gap is a product claim you can verify by pulling the network cable.

*— AegisGate Security*
