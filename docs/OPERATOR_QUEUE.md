# Operator Queue

**Last Updated:** 2026-12-15T00:10 UTC (Sweep-2026-12-15-001 — GAP-CI-YAML-004)

## Current Items (non-destructive)
- GAP-CLASSIFY-001: Systematic deep classification of residual RESEARCH/SUPERSEDED repositories continues. Next recommended: select next residual (e.g. next unclassified or deeper graph slice).
- GAP-GRAPHS-001: Full capability inventory and dependency graph for all ~91 remains residual. Progressive slices continue. Recommended next: residual classification or next graph slice.
- GAP-CI-YAML-001: governance-ci failing because remaining docs/passes/PASS-*.yaml have invalid YAML (unquoted scalars with ': ' or schema mismatch). Incremental repair continues. Next: GAP-CI-YAML-005 (identify and quote next failing file PASS-2026-11-01-612.yaml).
- High Dependabot residual: Digital_Double_virtual_workforce alert (cross-spawn GHSA-w3gc-668g-rf8f / CVE-2026-137197, high) and related glob / minimatch family. Operator review recommended; non-critical for CI green status. Reconfirmed this cycle.
- Optional: Address non-critical Dependabot residuals on Digital_Double_virtual_workforce.
- All prior optional items remain operator-gated or residual. No new escalations this cycle.
- ADL-Nexus: Classification RESEARCH / Claim ≤1 reconfirmed. Local features verified; live adapters UNSUPPORTED. No action required.
- aegis-repo-graph: Classification RESEARCH / Claim ≤1 reconfirmed. Locked snapshot validator, CI green, drift witnesses intact. No action required.
- btc-adl-trader: Classification RESEARCH / Claim ≤1 reconfirmed. README.md added (claim-capped). Experimental trading UI workspace. No CI. No action required beyond residual classification.

## Destructive / High-Risk (none pending)
No repository deletion, history rewrite, or destructive restructuring proposed. All archive candidates remain operator-gated. No new escalations this cycle.

## Security Escalations
High Dependabot residual noted for operator review. No critical findings that fail CI. Reconfirmed this cycle.

Evidence hierarchy enforced. No unsupported claims. This cycle (Sweep-2026-12-15-001): Quoted colon scalar in PASS-2026-10-31-609.yaml. Persisted as PASS-2026-12-14-621. 49 invalid YAMLs remain. Stop after governed sweep. Do not loop.
