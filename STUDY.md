# e152-compounding-code-2026-11-23

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000083 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:13:35Z |
| Merkle root | `97fd1dc619a50efc1dd08a0f89ad408df552c6dc297f58ea97e52ae378e9256a` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 29 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e152-compounding-code-2026-11-23/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `analysis.json`
- `confirm/arms.json`
- `confirm/confirmation_rows.jsonl`
- `confirm/confirmation_run.json`
- `confirm/confirmation_salt_commitment.json`
- `confirm/replication_rows.jsonl`
- `confirm/replication_run.json`
- `confirm/replication_salt_commitment.json`
- `development/api_ledger.jsonl`
- `development/candidates_public.jsonl`
- `development/development_log.txt`
- `development/library_public.json`
- `development/memory_chains.json`
- `development/rows.jsonl`
- `development/salt_commitments.json`
- `development/state.json`
- `docs/E152_FINAL_REPORT.md`
- `docs/E152_INCIDENT_FD_LEAK_2026-11-23.md`
- `docs/E152_INCIDENT_SANDBOX_HANG_2026-11-23.md`
- `docs/E152_PREREGISTRATION.md`
- `docs/E154_CORRECTIONS_2026-11-23.md`
- `e152-snapshot.json`
- `preregistration.json`
- `verification_tamper.json`
- `verifier_output.txt`
- `verify_e152_offline.py`
- `verify_tamper_e152.py`
