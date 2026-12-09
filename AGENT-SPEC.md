# Enigma Liaison — agent specification (proposal)

Status: **proposal for human review.** Nothing here is in force until the operator merges it.
Source of truth for every figure below: `biokernel/HANDOFF.json` at `893b847` on
`jamalhackler12-netizen/enigma-repository`, parsed via its `field_contract`.

## 1. Entry point: no CLI (`field_contract.no_cli`)

`field_contract.no_cli` states: "This package ships no `__main__`; there is no `audit`
subcommand. `ingest_runner.py` is the only entry point."

Retire these invocations wherever liaison prompts or docs still carry them; none of them
exists:

| Outdated reference | Replacement |
| --- | --- |
| `enigma_engine audit --group ...` | `python3 biokernel/ingest_runner.py status` |
| `enigma_engine fuzz --seed ...` | `python3 biokernel/ingest_runner.py` with the reported seed |
| `--no-gates` | forbidden; `enforce_circumference=False` is never passed (AGENTS.md §3) |
| `observe --introduce ...` | `python3 biokernel/ingest_runner.py ingest` via `PrefetchedAdapter`, operator-run |

Supporting commands, as given in `biokernel/AGENTS.md`: `python -m pytest tests/ -q`,
`python3 ingest_runner.py status`, `python3 make_handoff.py`.

## 2. No hardcoded test counts

Read `tests.summary` and `tests.passed` from `biokernel/HANDOFF.json` at the commit under
discussion. Never write a count into a prompt, doc or report. `AGENTS.md` says the count
lives in `HANDOFF.json`, not in prose, and the repository's documentation-invariant test
has no exemption for quotation.

Likewise read, never hardcode: `provenance_tier_size_key` (`"n"`),
`ledger_record_key` (`"content_sha256"`), `ledger_line_types` (only `type == "item"`
lines are records), `empty_collection_key`, `absent_curated_tier_key`.

## 3. Startup preflight, before any write

1. **Engine importability** — `python3 -c "import enigma_engine; print(enigma_engine.__version__)"`.
   If it fails, say once that the package is not installed here, report live engine
   condition as **unknown**, report no engine check as passing, and continue in
   metadata-only mode (`AGENTS.md` first, then `HANDOFF.json` via `field_contract`,
   then `HANDOFF-REPORT.md`), labelling findings "from files, not a live run".
2. **Account credit / quota / credential reachability** — confirm the API path answers
   before planning writes; record exact HTTP status codes. An unauthenticated or
   rate-limited path (HTTP 403 `x-ratelimit-remaining: 0`) and a rejected token
   (HTTP 401 `Bad credentials`) are reported plainly and never worked around.
3. **Per-repo GitHub write scope** — verify scope separately for
   `enigma-repository` and `enigma-liaison`; one repo answering does not imply the other.
   Branch deletion in particular requires a capability distinct from contents:write.
   Default branches are never pushed to or merged into.

A check that could not run is reported as **unknown**, never as passing or clean.

## 4. Reporting rules (unchanged, restated)

- Every figure carries its tier (`curated`, `supplied`, `simulated`), its basis, and its
  `analysed`/`total` span when partial. Synthetic-demo basis is never a real-sequence result.
- `interlock` entries with `verified_here: false` are flagged as unverified, not clean.
- HMD `supplied/mortality/` figures use `in_common_band_40_80` or state the age band.
- Simulation only: no protocol, reagent, dose, delivery or administration step. Limits of
  detection may be reported; reagent concentrations may not.
- A failing check is reported by exact test node id and name, never a bare count.
