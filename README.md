<img src="assets/hackshetra-logo.png" alt="Team HACKSHETRA logo" width="160">

# Codebase Time-Machine 2.0

> Give it a git repo and an error log. It finds the commit that broke the code, **proves** it, explains why in plain language, and ships a verified patch with a regression test.

Team **HACKSHETRA** (Arjun Shaw, Raj Nandani, Soumodip Khalko, Nabiha Saleem) · Central India Hackathon 4.0 (2026–27) · Track: AI & Cognitive Systems → Agentic Intelligence

---

## What is this project?

On a team project, code changes many times a day. When something suddenly breaks, developers lose hours digging through old changes (commits) to work out which one caused it. The error message shows *where* the code crashed, not *which change* broke it.

**Codebase Time-Machine** does that detective work automatically. You give it your repository and the error log, and it:

1. **Finds suspects.** It ranks the recent commits most likely to be guilty, and also checks dependency, environment and config changes.
2. **Proves the culprit.** It re-runs the failing test on old versions in a safe sandbox (git bisect) to find the exact commit where things broke. It then undoes only that commit on today's code: if the test passes, the cause is proven, not guessed.
3. **Explains it** in plain language, e.g. *"this commit removed a None check, so empty carts now crash."*
4. **Fixes it.** It writes a patch plus a regression test, and shows them only after verifying the test fails before the fix and passes after.
5. **Hands over proof.** A signed certificate records every step, so anyone can re-run the proof with one command.

Think of it as **CCTV for your code**: every commit is a frame, and Time-Machine finds the exact frame where the damage happened, with evidence.

### Why it's different

| | Typical AI fix tools | Time-Machine |
|---|---|---|
| Finding the cause | Inferred from logs | Proven by bisect + counterfactual revert |
| Fix | Patches the symptom | Verified patch + regression test |
| Evidence | None | Signed, replayable certificate |
| Deployment | Vendor cloud | Can run fully self-hosted, so private code stays in-house |
| Domains | Web apps | Also robotics/edge code, with a simulation as the test |

### Who it helps

Developers (hours of digging become minutes), teams (blame-free: it reports the change, not the person), companies (shorter outages, bugs stay fixed), students (learn mode explains real bugs step by step), and DeepTech teams (robotics and edge code regressions).

## Links

- **Live architecture (playable):** https://harshpersonalagarwal-hackathon.github.io/-codebase-time-machine/

## Status

This repository holds **planning and design material only**. CIH 4.0 disqualifies pre-built projects, so the engine code will be written during the 24-hour Grand Finale (22–23 Jan 2027).

| Folder | What's inside |
|---|---|
| [`docs/architecture.html`](docs/architecture.html) | Animated high-level architecture (open in a browser) |
| [`docs/project-handbook.pdf`](docs/project-handbook.pdf) | Beginner-friendly handbook of the whole project (11 pages) |
| [`docs/whats-new-v2.pdf`](docs/whats-new-v2.pdf) | Verdict, gaps, impact, competition, financial plan, 24-hour plan |
| [`docs/demo-repo-spec.md`](docs/demo-repo-spec.md) | Spec for the intentionally broken demo repos |
| [`docs/decisions.md`](docs/decisions.md) | One set of tech decisions for the build |
| [`schemas/`](schemas/) | JSON schemas: evidence bundle, LLM finding, proof certificate |

## How it works

```
tools find evidence  ->  sandbox proves cause  ->  LLM explains + repairs  ->  certificate lets anyone replay the proof
```

1. **Ingest**: parse the stack trace; walk `git blame -L`, `git log -L` and pickaxe (`-S`/`-G`).
2. **Rank suspects**: cheap signals, plus an agent explorer when blame can't trace the cause.
3. **Dependency & environment forensics**: lockfiles, container image digest, env vars, config.
4. **Validated repro oracle**: a test kept only if it fails on HEAD and passes on the last good commit.
5. **Bisect** in a no-network Docker sandbox, with a 3-run vote against flaky tests.
6. **Counterfactual revert**: revert only the guilty commit on HEAD; the test must pass.
7. **Privacy shield**: redact secrets; route to a cloud or self-hosted model.
8. **LLM root cause + patch + test**, checked against a JSON schema.
9. **Verifier**: test fails before the patch, passes after, suite stays green. At most 2 retries, otherwise the patch is labelled *unverified*.
10. **Proof certificate**: a signed JSON record; `timemachine replay cert.json` re-runs the proof.

## What's new in v2

Counterfactual revert · signed proof certificate · validated repro oracle · agent explorer fallback · environment/config drift · privacy shield + model router · simulation runner for robotics/edge code · bug memory + learn mode.

## Planned CLI

```bash
timemachine investigate --repo ./shop --log error.log --good v1.4.0
timemachine replay forensics_out/cert.json
```

## Team roles

| Role | Owns |
|---|---|
| R1 Git & sandbox | git engine, bisect, counterfactual, certificate |
| R2 AI & verifier | prompts, schemas, verifier loop, privacy shield |
| R3 Frontend | live stream, rewind timeline, diff view |
| R4 Demo, QA & pitch | demo repos, benchmark, pitch |
