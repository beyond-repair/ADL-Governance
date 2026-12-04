# CLAIM_STATUS

**Repository:** ADL-Governance  
**Classification:** ACTIVE  
**Claim Level:** ≤0 (meta-governance / constitution only)  
**Last Verified:** 2026-12-04  
**Lifecycle:** ACTIVE (governing source for portfolio)  

## Status

This repository is the **canonical governing constitution** for the beyond-repair / Atomic Dream Labs portfolio. It defines classification, claim validation (Levels 0–5), lifecycle, and pass-record standards.

- No product claims.
- No physics, energy, thrust, or AGI claims.
- No experimental validation implied by presence of docs, scripts, or CI.
- Scripts (e.g. `scripts/check_passes.py`) enforce structural consistency of pass records and sweep history only.

## Evidence

- README.md declares constitution role and links to docs/CONSTITUTION.md, CLAIM_VALIDATION.md.
- docs/CONSTITUTION.md Articles 1–7 establish purpose, classification, claim integrity, boundaries.
- docs/passes/ contains machine-readable PASS-*.yaml records.
- docs/SWEEP_HISTORY.md and OPERATOR_QUEUE.md track portfolio state.
- CI (if present) and tests validate pass schema and headings, not scientific claims.

## Termination

Termination conditions for ACTIVE class are MET: maintained, classified, claim-capped, history preserved. Operator action optional for any further policy amendments via reviewed commits.

**Governing source remains this repository.** No promotion beyond claim ≤0 without explicit evidence hierarchy satisfaction.
