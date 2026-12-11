# Demo repo spec

Generate these with a script at the finale. Commit messages should read naturally, never "add bug".

## Demo A: `broken-shop` (code + dependency + red herring)

- Small FastAPI shop app, 60 commits of features, refactors and docs.
- **Commit 37**, `refactor: simplify price calculation`: removes a `None` check, so an empty cart raises `TypeError`. **This is the guilty commit.**
- **Commit 44**, `chore: bump pydantic`: a version bump that looks suspicious but is harmless. **Red herring.**
- HEAD: `tests/test_checkout.py::test_empty_cart` fails; save the CI log as `ci_error.log`.
- Each test runs in under 1 second, so each bisect step is near-instant.

## Demo B: `dep-break` (dependency only)

- Same app; one commit bumps a library whose default behaviour changed.
- Bisect lands on the lockfile commit. Dependency forensics names the package, old and new version, and the changelog line.

## Demo C: `rover-controller` (DeepTech, simulation oracle)

- Python rover heading controller (PID) with a tiny 2D physics simulation as the test.
- **Guilty commit**, `refactor: unify angle helpers`: passes degrees where radians are expected.
- Oracle: the simulated rover must reach the waypoint within 5 m in 30 simulated seconds.
- Shows the simulation runner proving a regression in robotics code.

## Expected outputs to rehearse

| Demo | Guilty | Counterfactual | Patch verified |
|---|---|---|---|
| A | commit 37 (not 44) | revert 37 on HEAD → green | yes |
| B | lockfile commit | pin old version → green | yes |
| C | angle helper commit | revert on HEAD → rover reaches waypoint | yes |

## Mini benchmark

Seed 10 more bugs (off-by-one, timezone, config flag, env var, removed import) to report live top-1 accuracy during the pitch.
