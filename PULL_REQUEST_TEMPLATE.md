## Summary

<!-- Describe what this PR changes, why it is needed, and link any related Issue or HIP. -->

Closes #

## Affected Modules

- [ ] `packages/contracts/` — Solidity smart contracts & Foundry tests
- [ ] `packages/oracle-bridge/` — Python Merkle oracle, UU PDP shield & L2 relayer
- [ ] `packages/ai-cio-sentinel/` — AI CIO 9-Point Forensic Sentinel & Laya pool triage
- [ ] `odoo-addons/waqf_dao_oracle/` — Odoo 20.0 / 19.0 module
- [ ] `apps/explorer/` — React 19 + TypeScript Web3 Explorer & Brand Kit
- [ ] `docs/` / `brand/` / `.github` — Whitepapers, legal/fiqh docs, brand collateral, or org templates

## Core Engineering & Shariah Invariants Checklist

- [ ] **Ownerless Principal Preservation (`AAOIFI SS 60 Cl. 2/4/2`):** No administrative `sweep()` or unilateral principal withdrawal paths on *Mu'abbad* pools; temporary *Mu'aqqat* endowments remain segregated (`PSAK 412 Par. 23`).
- [ ] **Statutory Waterfall Cap (`UU No. 41/2004`):** *Nazhir* operational fee caps remain strictly bounded `<= 10.00%` (`1000 bps`), *Sinking Fund* `>= 10.00%`, and *Mauquf 'Alaih* distributions remain gated behind verified `BAST` attestations.
- [ ] **Cross-Language Merkle Parity:** Leaf (`0x00`) and sorted-pair internal node (`0x01`) SHA-256 hashing remains bit-for-bit identical across `WaqfAuditRegistry.sol`, `waqf_oracle/merkle.py`, Odoo `merkle_stdlib.py`, and Explorer `merkleVerify.ts`.
- [ ] **Zero-Spill & Privacy Compliance (`UU PDP`):** Zero raw PII, NIK, private salts, API tokens, or forbidden entity strings introduced (`scripts/audit_hygiene.py`).

## Verification Suite (`./scripts/test_all.sh`)

- [ ] `forge test -vv` (Foundry Solidity unit & fuzz suites)
- [ ] `python3 -m unittest discover -s tests -v` (`packages/oracle-bridge`)
- [ ] `python3 -m unittest discover -s tests -v` (`packages/ai-cio-sentinel`)
- [ ] `python3 -m compileall -q odoo-addons/waqf_dao_oracle` (Odoo addon syntax & Merkle parity)
- [ ] `npm run typecheck && npm run test:merkle && npm run build` (`apps/explorer`)
- [ ] `python3 scripts/audit_hygiene.py` (Zero-Spill & secret hygiene audit)
