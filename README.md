# swiss-cheese-bench

Does pairing two different models as code reviewers catch more agent-introduced defects than
either alone? 24 small fixtures (20 seeded defects, 4 clean controls; Python, Go, Terraform)
cover eight failure modes. Standard library only.

    cp bench.example.json bench.json      # set model ids AND real prices; keys come from env vars
    python -m swiss_cheese_bench run --config bench.json --dry-run     # no network, nothing spent
    python -m swiss_cheese_bench run --config bench.json --cap-usd 2   # live; stops at the cap
    python -m swiss_cheese_bench report --run runs/latest --out report.md   # + report.chart.svg

A third subcommand, `adjudicate`, judges a run's non-seeded findings via Cursor (see `DECISIONS.md`).

Configs compared: A, B, A then B (B sees A's findings), and A ∪ B (independent). See
`fixtures/INVENTORY.md` for ground truth, `DECISIONS.md` for design decisions and known limits,
and `examples/dry-run-report.md` for a SIMULATED example report (fake reviewer, not real results).

## Development

Requires Python 3.11 or newer. The check script expects a virtualenv named `.venv`:

    python3 -m venv .venv && .venv/bin/pip install pytest==9.2.0 ruff==0.17.4 mypy==2.4.1
    bash scripts/check.sh      # ruff check, ruff format --check, mypy, pytest

The tool versions match CI, because `ruff format --check` output depends on the ruff version. The
checks are offline: no model is called and no API key is read. The Go and Terraform fixtures are
data; `check.sh` does not build or validate them.

## CI and Dependabot

GitHub Actions (`.github/workflows/ci.yml`) runs `scripts/check.sh` on Python 3.11, 3.12 and 3.13
for every push to `main` and every pull request, with read-only `contents` permission. It never
does a live run.

Dependabot (`.github/dependabot.yml`) checks pip and GitHub Actions weekly and waits 7 days after a
release before proposing it (`cooldown`). It does not see the tool versions pinned inside `ci.yml`;
bump those by hand.
