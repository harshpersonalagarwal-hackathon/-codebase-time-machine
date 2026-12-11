# Build decisions

These settle the places where the four earlier blueprints disagreed.

| Topic | Decision | Why |
|---|---|---|
| Language | Python 3.12 | Best git, parsing and LLM tooling |
| API | FastAPI + Server-Sent Events | Live progress stream for the demo |
| Frontend | React + Vite + Tailwind, Monaco diff, CSS timeline | Fastest to build in 24 hours |
| Job queue | asyncio background tasks (MVP); Temporal later | No extra infrastructure on stage |
| Database | SQLite (MVP); Postgres + pgvector later | Zero setup |
| Git access | git CLI (bisect, blame, log -L, pickaxe) + PyDriller | Reliable and scriptable |
| Sandbox | Docker, `--network none`, CPU/memory/time limits, warm pool | Safe and fast; gVisor next |
| LLM | Claude via JSON schema (strong model for cause and patch, small model for triage) | Structured output |
| Verifier retries | 2, then label the patch *unverified* | One rule everywhere |
| Flaky handling | 3 runs per bisect step, all must agree | Simple and explainable |
| CLI name | `timemachine` | One name |
| Certificate signing | ed25519 via `cryptography`, SHA-256 hashes | Small, standard |
| Secret redaction | gitleaks rules + regex before any LLM call | Privacy shield |
| Demo repo | 60 script-generated commits (see `demo-repo-spec.md`) | About 6 bisect steps |

## Suspect score (starting weights; tune on the benchmark)

```
score = 0.35*line_overlap + 0.20*file_overlap + 0.15*recency
      + 0.15*dep_or_env_change + 0.10*blame_match + 0.05*diff_risk
```

If the top score is below 0.4, or the top three are within 0.05 of each other, run the agent explorer.
