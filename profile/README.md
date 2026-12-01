<!--
  Profilo pubblico dell'organizzazione CavadaLabs su GitHub.
  Hero: assets/hero-dark.svg, generato da make_hero.py con mark.svg e
  wordmark.svg di cavadalabs-core/brand/cavadalabs. Non ritoccarlo a mano.
  Regola: niente clienti, niente repo private, niente dettagli dei nodi.
-->

![CavadaLabs](assets/hero-dark.svg)

# CavadaLabs

**We take an idea to a working system.** AI, software and hardware, built by
the same three people you talk to.

Val di Fiemme, Trentino. We work with companies that want AI they can own.

[Website](https://cavadalabs.com) · [PrivateAI](https://privateai.cavadalabs.com) · [Blog](https://cavadalabs.com/blog/) · [info@cavadalabs.com](mailto:info@cavadalabs.com)

[![License: Apache-2.0](https://img.shields.io/badge/evals-Apache--2.0-2f6feb)](https://github.com/cavadalabs/cavadalabs-evals)
[![Release](https://img.shields.io/github/v/release/cavadalabs/xr-sfscon-2026)](https://github.com/cavadalabs/xr-sfscon-2026)

## First, the boring checks

```text
$ cavada doctor

check                              result
───────────────────────────────────
models served on our own hardware  ok
prompts and benchmarks in git      ok
eval harness, versioned            ok
third-party licenses               permissive only
vendor drift this week             none
secrets in git                     none
```

Small lab, small receipts: every claim below has a measurement behind it, and
every measurement lives in a repo.

## What we build

| | |
|---|---|
| **Private AI** | Assistants, document search and automations that run where the data already is. |
| **Conversational experiences** | Avatars and voice interfaces, with a real human behind the answer. |
| **Immersive and XR** | Godot and OpenXR on Meta Quest, with the whole voice chain on a local node. |
| **Prototyping and hardware** | Devices, robotics, integrated systems. From the first prototype to something that ships. |

## How we work

- **Spec before code.** Deliverables, constraints and acceptance criteria get
  agreed before the first commit, not after the first demo.
- **Benchmarks before features.** A metric gets pinned before anything is
  built on top of it.
- **Thin slices on a shared core.** Reusable modules, vendored and checked,
  never copy-pasted forks.
- **Our own testbed.** Nothing ships that we do not run ourselves, on our own
  hardware.
- **Small team, total ownership.** The person who designs it is the person who
  ships it.

## What we open, and why

Most of what we write is not here. That is a decision, not an oversight.

| Tier | What | License |
|---|---|---|
| Open to everyone | Tooling that is only useful if other people can use it too | Apache-2.0 |
| Public exports | Artifacts our own pipelines generate, readable and studyable | CavadaLabs Source-Available 1.0 |
| Core and products | The parts we sell | Proprietary, all rights reserved |

Code we take from elsewhere is MIT, BSD or Apache only, with the original
notices kept and every dependency logged. Copyleft does not go into a product
we sell, so it never becomes a surprise for you either.

## Public work

| Repo | What it is |
|---|---|
| [cavadalabs-evals](https://github.com/cavadalabs/cavadalabs-evals) | Local-first, auditable evaluation framework for AI quality, safety, compliance evidence and serving performance. Apache-2.0, Python. |
| [xr-sfscon-2026](https://github.com/cavadalabs/xr-sfscon-2026) | Godot and OpenXR demos for Meta Quest 3 plus a realtime voice agent proxy (STT, LLM, TTS) on a local node. |

## Not here

Our core, our products and our clients. If you want to see what the private
half looks like in practice, write to us and we will walk you through it.

---

*Le persone che incontri sono quelle che costruiscono.*
