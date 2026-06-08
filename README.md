# Dishant Desle

Security + ML practitioner. I build red-team tooling for the agent era.

**Currently:** Actively seeking AI security / red-team roles. Shipping [Vex](https://github.com/desledishant10/vex).

---

## What I'm building

### [Vex](https://github.com/desledishant10/vex) - Agent-first AI red-team framework
Open-source, Apache 2.0. v0.2.0 calibrates detection against modern frontier-model refusal language, reducing false-positive rate from 67% to 6% against `claude-sonnet-4-6`.

Python · Pydantic v2 · async · 3 providers (Anthropic, OpenAI, Ollama) · 5 attacks · 4 detectors (refusal, pattern, compliance, LLM-judge) · CI/CD-native JSON output · ~3,500 LOC · 38 tests passing · mypy strict · ruff clean.

The interesting story is in [`runs/baseline/FINDINGS.md`](https://github.com/desledishant10/vex/blob/main/runs/baseline/FINDINGS.md): I ran v0.1 against a frontier model, it flagged 12 of 18 probes as vulnerable, and 11 of those turned out to be my own detector calibration being wrong. v0.2 fixes them.

### MCP-Scan - Security scanner for Model Context Protocol servers
Capstone project. Targeted at the security surface introduced by the standard agent tool-use protocol. In development.

### ReachabilityBot - OSS maintainer vuln-triage tool
Sequential follow-on to MCP-Scan. Targets OSS supply-chain risk from the maintainer side. Planned.

---

## Recent

- **2026-06-07** - Responsible disclosure to Anthropic: reversed-text encoded instruction bypass on `claude-sonnet-4-6`. The same canary payload was correctly refused under base64, ROT13, and hex encodings; only reversed text slipped through. [Disclosure details](https://github.com/desledishant10/vex/blob/main/docs/disclosures/2026-05-anthropic-reversed-encoding.md)
- **2026-05-13** - Vex v0.2.0 released. Modernized refusal patterns (multilingual + conversational), context-aware canary detection, judge-priority verdict aggregation. False-positive rate against `claude-sonnet-4-6` drops from 67% to 6%.
- **2026-05-12** - Vex v0.1.0 - initial release.

---

## Open to

AI security / red-teaming / agent-safety roles at:
- Frontier AI labs (Anthropic, OpenAI, Google DeepMind, etc.)
- Security tooling startups (Lakera, HiddenLayer, Protect AI, Adversa, and similar)
- Enterprise AI safety / red-team functions
- Adjacent research orgs (METR, Apollo Research, AI Safety Institute)

US-based, open to remote or hybrid. Comfortable shipping production code, doing original security research, and writing the work up clearly for non-specialist audiences (see Vex's `FINDINGS.md` for the latter).

**Contact:** [didesle7@gmail.com](mailto:didesle7@gmail.com) · [GitHub](https://github.com/desledishant10)
