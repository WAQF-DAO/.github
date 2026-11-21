# Contributing to WAQF DAO

Thank you for contributing to open-source Islamic endowment infrastructure under **WAQF DAO**.

## Core Engineering & Shariah Invariants

All changes must uphold the protocol's four non-negotiable guarantees:
1. **Ownerless Principal Preservation (`AAOIFI SS 60 Cl. 2/4/2`):** Never introduce administrative `sweep()` or unilateral principal withdrawal paths on *Mu'abbad* pools.
2. **Statutory Waterfall Cap (`UU No. 41/2004`):** *Nazhir* operational fee caps must remain strictly bounded `<= 10.00%` (`1000 bps`), and *Mauquf 'Alaih* distributions must remain gated behind `BAST` attestations.
3. **Cross-Language Merkle Parity:** Any change to leaf or internal node hashing must preserve bit-for-bit identity across Solidity (`WaqfAuditRegistry.sol`), Python (`waqf_oracle/merkle.py` & Odoo `merkle_stdlib.py`), and TypeScript WebCrypto (`apps/explorer/src/utils/merkleVerify.ts`) using `0x00` leaf and `0x01` sorted-pair domain separation.
4. **Zero-Spill & Privacy Compliance (`UU PDP`):** Never commit raw PII, credentials, or external isolated entity strings flagged by `scripts/audit_hygiene.py`.

## Required Verification Before Opening a Pull Request

Run the complete six-stage verification suite in [`WAQF-DAO/waqf-dao`](https://github.com/WAQF-DAO/waqf-dao):

```bash
./scripts/test_all.sh
```

This verifies:
1. Foundry Solidity unit & fuzz suites (`forge test -vv`)
2. ERP Merkle Oracle Bridge Python tests (`unittest`)
3. AI CIO Forensic & Shariah Sentinel tests (`unittest`)
4. Odoo 20.0 addon syntax compilation (`compileall`)
5. Web3 Explorer `tsc --noEmit`, WebCrypto Merkle tests, and `vite build`
6. Repository hygiene & Zero-Spill scan (`scripts/audit_hygiene.py`)
