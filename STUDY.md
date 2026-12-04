# ksr11s-structural-discovery-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001602 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:31:27Z |
| Merkle root | `415c22b8d0120f04478ccd442fa3b06138636f72021973370fccdfe2e4035138` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr11s-structural-discovery-2026-12-01/`.

## Contents

- `KSR11S_FREEZE.json`
- `KSR11S_PREREGISTRATION.json`
- `KSR11S_REPORT.json`
- `KSR11S_REPORT.md`
- `KSR11S_ROWS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr11s_offline.py`
