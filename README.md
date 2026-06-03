# InferTrust

[![License](https://img.shields.io/github/license/infertrust-labs/infertrust)](LICENSE)
[![Issues](https://img.shields.io/github/issues/infertrust-labs/infertrust)](https://github.com/infertrust-labs/infertrust/issues)
[![Status](https://img.shields.io/badge/status-active%20development-2ea44f)](https://github.com/infertrust-labs/infertrust)
[![Platform](https://img.shields.io/badge/platform-Linux-2ea44f)](https://github.com/infertrust-labs/infertrust)
[![Related Project](https://img.shields.io/badge/related-infertrust--runtime-6f42c1)](https://github.com/infertrust-labs/infertrust-runtime)

InferTrust is an open-source project for verifying the supply chain behind Linux-based AI inference deployments. It is built for Linux security engineers, platform teams, and DevSecOps practitioners who need a clear, defensible record of what sits behind an inference endpoint: the host and kernel, the container image, the serving framework, the runtime dependencies, and the model artifacts that make the service behave the way it does. The goal is straightforward: turn deployment evidence into something operators can inspect, compare, approve, and automate.

## Mission

Give teams a practical way to answer a simple question with evidence:

**What exactly are we trusting in this inference stack?**

## Why this project exists

A healthy endpoint does not tell you whether the right image, the right model, or the right runtime actually made it to production.

An inference service can look fine from the outside while still running with:

- an unexpected container image
- a changed tokenizer or adapter
- an untracked model artifact
- missing provenance or weak signature coverage
- a runtime that no longer matches the approved baseline

InferTrust focuses on the deployment and artifact side of that problem. It helps you collect the evidence behind an inference service before that evidence disappears into a live system.

## What InferTrust is meant to do

InferTrust is being built to help teams:

- generate AI-aware SBOMs for Linux-based inference deployments
- inventory model, tokenizer, and adapter artifacts with stable hashes
- collect supply-chain evidence from the host, container, framework, and model layers
- verify container digests and related OCI provenance signals
- compare a deployment against an approved baseline or policy
- produce machine-readable reports that can support release gates, audit workflows, and attestation pipelines

## What this repository is not

InferTrust is not trying to solve every AI security problem.

It is **not** focused on:

- prompt filtering or model behavior evaluation
- jailbreak detection
- live runtime drift detection inside the kernel
- a single framework or serving stack

If you are looking for runtime integrity and Linux-native observability, see the companion project: [infertrust-runtime](https://github.com/infertrust-labs/infertrust-runtime).

## Who this is for

InferTrust is designed for people who need evidence they can act on, including:

- Linux security engineers
- platform engineers
- DevSecOps teams
- AI infrastructure teams
- compliance and assurance teams reviewing inference deployments

## Project scope at a glance

In practical terms, InferTrust is intended to answer questions such as:

- Which image and digest were approved for this service?
- Which model, tokenizer, and adapter artifacts were present?
- What framework and runtime components were part of the deployment?
- Does this deployment match the baseline we expected?
- Can we produce a report another team can review without guesswork?

## Related projects

| Repository | Purpose |
|---|---|
| [infertrust](https://github.com/infertrust-labs/infertrust) | Supply-chain verification, AI-aware SBOMs, provenance, artifact integrity, and attestation-ready reporting |
| [infertrust-runtime](https://github.com/infertrust-labs/infertrust-runtime) | Runtime integrity monitoring for Linux AI serving stacks, with an emphasis on eBPF and Linux-native observability |
| [InferTrust Labs](https://github.com/infertrust-labs) | Organization profile, roadmap, and related open-source work |

A simple way to think about the split:

- **InferTrust** helps verify what was packaged, approved, and deployed.
- **InferTrust Runtime** helps observe what was actually loaded and executed at runtime.

## Project status

This repository is under active development.

The core direction is stable:

- collect supply-chain evidence
- normalize it into a usable model
- make it easy to compare and report on that evidence

The internal layout, report schema, and CLI surface may evolve as the first working releases take shape. Early contributors are welcome, especially around evidence collection, report design, policy mapping, and CI/CD integration.

## Near-term priorities

Current priorities include:

- a clear evidence model for Linux-based AI inference deployments
- AI-aware SBOM output that includes model-side artifacts
- provenance and digest checks for containerized inference workloads
- baseline comparison and report generation
- examples that fit common platform and DevSecOps workflows

## Contributing

Contributions are welcome. The project is early enough that good design input matters, but mature enough that clarity and discipline matter just as much.

### Filing issues

Use [Issues](https://github.com/infertrust-labs/infertrust/issues) for bugs, feature requests, design questions, and documentation gaps.

When opening an issue, please include the information someone would need to reproduce or review the problem:

- Linux distribution and version
- kernel version
- container runtime, if relevant
- GPU/runtime details, if relevant
- inference framework or serving stack
- what you expected to happen
- what actually happened
- minimal reproduction steps or sample evidence

For feature requests, start with the operator problem you are trying to solve. Proposed implementation details are helpful, but the problem statement matters more.

### Before large changes

If you want to introduce a new report format, a new evidence source, a schema change, or a major architectural shift, please open an issue first. A short design discussion up front is usually faster than reworking a large pull request later.

### Pull requests

Please keep pull requests focused and reviewable.

A good pull request should:

- solve one problem well
- include tests when behavior changes
- include documentation updates when interfaces or outputs change
- avoid unrelated refactoring
- call out breaking changes clearly
- include sample output if the change affects reports or CLI behavior

A useful PR description usually answers four questions:

- What changed?
- Why did it change?
- How was it tested?
- What should reviewers pay attention to?

### Coding style

This repository is intended to stay practical and easy to maintain.

Please follow these guidelines:

- prefer small, composable modules over large abstractions
- keep user-facing error messages clear and specific
- use structured output for machine-readable workflows where appropriate
- keep naming consistent across evidence fields and report formats
- run the formatter and linter for the language you touch before opening a PR
- document assumptions in security-sensitive code paths

If a change adds complexity, explain why that complexity is necessary.

## Governance

InferTrust is maintained in the open through issues, pull requests, and review.

Project direction, proposed changes, and design discussion should happen in public whenever possible. Maintainers are responsible for:

- roadmap curation
- review and merge decisions
- release readiness
- security triage
- managing breaking changes carefully

The goal is straightforward governance: open discussion, clear review, and a bias toward small, understandable changes.

## Security

If you believe you have found a security issue, please avoid opening a public issue with sensitive details.

Use GitHub's private vulnerability reporting flow if it is enabled for this repository. If that is not available, contact the maintainers through the repository first so the issue can be handled responsibly.

## License

InferTrust is released under the [Apache License 2.0](LICENSE).

Unless noted otherwise, contributions are accepted under the same license.

## Maintainers and contact

InferTrust is part of [InferTrust Labs](https://github.com/infertrust-labs).

For general questions, feature ideas, and bug reports, please open an issue in this repository:

- [Issues](https://github.com/infertrust-labs/infertrust/issues)
- [Pull Requests](https://github.com/infertrust-labs/infertrust/pulls)

If you are trying to understand how this repository relates to runtime observability work, start here:

- [infertrust-runtime](https://github.com/infertrust-labs/infertrust-runtime)

## A simple statement of intent

Healthy AI infrastructure should not depend on guesswork.

InferTrust exists to make the supply chain behind Linux-based AI inference visible, reviewable, and easier to trust.
