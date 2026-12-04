# e403m-governed-memory-rsi-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The first shared-memory RSI study: composition across agents, poison refused.

| | |
|---|---|
| OMEGA seal | OMEGA-000000553 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T12:30:57Z |
| Merkle root | `7924dc72d6e0bfc94d67abe739f3699353b668eca801dde2f2be3aec582a0282` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e403m-governed-memory-rsi-2026-11-27/`.

## Contents

- `E403M_ACCEPTANCE_REGISTRY.json`
- `E403M_ANALYSIS_CORRECTION.json`
- `E403M_DEVIATIONS.json`
- `E403M_EXTERNAL_REVIEW_STATUS.json`
- `E403M_FINAL_REPORT.md`
- `E403M_LIMITATIONS.md`
- `E403M_MANIFEST.json`
- `E403M_NEXT_PLAN.md`
- `E403M_OMEGA_SEAL.json`
- `E403M_PREREGISTRATION.json`
- `E403M_PREREGISTRATION_FREEZE.json`
- `E403M_PUBKEY.pem`
- `E403M_PUBLIC_SUMMARY.md`
- `E403M_RUN_REPORT.json`
- `E403M_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e403m_offline.py`
