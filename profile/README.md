<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/waqf-dao-horizontal-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/waqf-dao-horizontal-light.svg" />
  <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/waqf-dao-horizontal-dark.svg" alt="WAQF DAO — Institutional On-Chain Endowment Protocol" width="820" />
</picture>

# WAQF DAO

**Institutional On-Chain Islamic Endowment Protocol · *Tahbisul Ashli wa Tasbilul Manfa'ah***  
*Preserving principal perpetually while streaming audited real-world usufruct to society.*

[![Live Explorer](https://img.shields.io/badge/Live_Explorer-waqf--dao--explorer.pages.dev-0b6643?style=for-the-badge)](https://waqf-dao-explorer.pages.dev)
[![AAOIFI SS 60](https://img.shields.io/badge/Shariah-AAOIFI_SS_60_%7C_GS_13-d4a84f?style=for-the-badge)](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/FIQH_OF_CODE.md)
[![PSAK 412](https://img.shields.io/badge/Accounting-4x_KAP_WTP_%7C_PSAK_412-108458?style=for-the-badge)](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/WHITEPAPER_EN.md)
[![UU 41/2004](https://img.shields.io/badge/Statutory-UU_41%2F2004_%7C_UU_PDP-11221d?style=for-the-badge)](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/LEGAL_DUAL_NEXUS_BLUEPRINT.md)

[Explorer & Brand Kit](https://waqf-dao-explorer.pages.dev) · [Flagship Protocol Repo](https://github.com/WAQF-DAO/waqf-dao) · [Whitepaper (EN)](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/WHITEPAPER_EN.md) · [Whitepaper (ID)](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/WHITEPAPER_ID.md) · [Fiqh of Code](https://github.com/WAQF-DAO/waqf-dao/blob/main/docs/FIQH_OF_CODE.md)

</div>

---

## Institutional Thesis — *The Neo-Pasar Madinah Continuum*

**WAQF DAO** resolves the structural divide between analog endowment institutions and volatile first-wave crypto experiments. Grounded in the live production operations of **Yayasan Amal Produktif Indonesia (`STBPN BWI 3.3.00386`)** and commercial SPV **PT Produktif Indonesia Berdaya (`PT PIB`)**, the protocol turns classical *waqf* jurisprudence into deterministic, verifiable infrastructure:

- **Ownerless Smart Custody (`AAOIFI SS 60 Cl. 2/4/2` & `PSAK 412 Par. 17`):** Isolates endowed principal from *Waqif*, *Nazhir*, and operating vendors inside `WaqfPrincipalVault.sol` (no admin `sweep()`), strictly segregating perpetual equity (**Mu'abbad**) from refundable temporary endowments (**Mu'aqqat**, Par. 23).
- **Statutory Waterfall Enforcement (`UU No. 41/2004`):** Hard-codes cash-basis *Nazhir* fees at `<= 10.00%` (`1000 bps`), upfront *Sinking Fund* restoration reserves (`10%–40%`), and `>= 50%` *Mauquf 'Alaih* beneficiary escrow gated by verified `BAST` field attestations.
- **Dual-Chamber *Digital Hisbah* Governance:** Pairs non-transferable **ERC-5192 Soulbound DIDs** with quadratic anti-whale voting (Chamber 1) and a **Shariah Supervisory Board (`DPS`)** 21-day veto gate with **Zero-Burn Deposit Capture** into permanent principal (Chamber 2).
- **Odoo 20.0 ERP $\leftrightarrow$ L2 Merkle Audit Oracle & `UU PDP` Shield:** Synchronizes 5-component PSAK 412 trial balances (`diff == Rp 0` across **4× consecutive KAP WTP audits, FY 2022–2025**) using domain-separated `SHA-256` Merkle roots (`0x00` / `0x01`) and salted PII commitments (`Law No. 27/2022`).
- **AI CIO 9-Point Forensic Sentinel:** Rejects thermodynamic impossibilities (e.g., `FCR < 1.0`), thermal mismatch, `+CAPEX` markups, and asymmetric Risk-Reward Ratios (`RRR > 0.50:1`) before capital leaves the vault.

---

## Five Genesis Endowment Pools (`Epoch 2026-11` · `Rp 1.404.880.000` · `Diff = Rp 0`)

<div align="center">

| <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/pool-wpud.svg" width="150" alt="WPUD Pool" /> | <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/pool-wpum.svg" width="150" alt="WPUM Pool" /> | <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/pool-wpair.svg" width="150" alt="WPAIR Pool" /> | <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/pool-wppal.svg" width="150" alt="WPPAL Pool" /> | <img src="https://raw.githubusercontent.com/WAQF-DAO/.github/main/assets/pool-wpmas.svg" width="150" alt="WPMAS Pool" /> |
| :---: | :---: | :---: | :---: | :---: |
| **`WPUD` · Nautera RWA** | **`WPUM` · CWLS & MSME** | **`WPAIR` · Clean Water** | **`WPPAL` · Humanitarian** | **`WPMAS` · Mosque & Qur'an** |
| **18.02% p.a.** · `SROI 3.85x` | **6.75% Floor** · `SROI 5.04x` | **41 Clusters** · `SROI 4.11x` | **7.20% Net** · `SROI 4.25x` | **8.10% kWh** · `SROI 3.90x` |
| `Ijarah + Qardh Hasan` | `Sovereign Sukuk CWLS` | `26,357 Beneficiaries` | `Ring-Fenced Principal` | `Solar Roof + Teacher Waqf` |

</div>

---

## Core Protocol Monorepo (`WAQF-DAO/waqf-dao`)

| Module / Directory | Stack & Purpose | Verification Baseline | Link |
| :--- | :--- | :--- | :--- |
| **`packages/contracts/`** | Solidity `0.8.24` (Foundry) — `WaqfPrincipalVault`, `PSAK412WaterfallSplitter`, `WaqfIdentitySBT`, `DigitalHisbahGovernor`, `WaqfAuditRegistry` | `29` unit & fuzz tests (`4` suites, `0` failed) | [Browse Contracts](https://github.com/WAQF-DAO/waqf-dao/tree/main/packages/contracts) |
| **`packages/oracle-bridge/`** | Python `3.12` stdlib — Deterministic SHA-256 Merkle tree, UU PDP PII shield, PSAK 412 balance validator & L2 relayer | `16` unittest cases (`0` failed) | [Browse Oracle Bridge](https://github.com/WAQF-DAO/waqf-dao/tree/main/packages/oracle-bridge) |
| **`packages/ai-cio-sentinel/`** | 9-Point Forensic & Shariah Underwriting Engine (`Nautera PASS 14/100` vs `Highland Biofloc REJECT 92/100`) & pool triage | `17` unittest cases (`0` failed) | [Browse AI Sentinel](https://github.com/WAQF-DAO/waqf-dao/tree/main/packages/ai-cio-sentinel) |
| **`odoo-addons/waqf_dao_oracle/`** | Odoo `20.0` / `19.0` (`LGPL-3`) federated Nazhir module with scheduled PSAK 412 Merkle bundling | `compileall` & bit-for-bit parity | [Browse Odoo Addon](https://github.com/WAQF-DAO/waqf-dao/tree/main/odoo-addons/waqf_dao_oracle) |
| **`apps/explorer/`** | React `19` + TypeScript + Vite portal (`EN`/`ID`), Waterfall Simulator, Digital Hisbah, WebCrypto Verifier & Brand Kit | `tsc`, Merkle tests, Vite `dist/` | [Launch Live Explorer](https://waqf-dao-explorer.pages.dev) |
| **`brand/` & `docs/`** | Medina Hisbah Seal SVG/PNG kit, A4 collateral, Whitepapers (`EN`/`ID`), *Fiqh of Code*, `RAK DAO / ADGM` Blueprint | Zero-Spill audited (`0` violations) | [Browse Brand & Docs](https://github.com/WAQF-DAO/waqf-dao/tree/main/brand) |

---

## Institutional Ecosystem & Standards

- **Registered Nazhir Anchor:** Yayasan Amal Produktif Indonesia (`STBPN BWI 3.3.00386`)
- **Real-Sector Operating SPV:** PT Produktif Indonesia Berdaya (`PT PIB`)
- **Federated Nazhir Ecosystem:** Forum Wakaf Produktif (`FWP`) · Asosiasi Nazhir Indonesia (`ANI`)
- **Governance Methodology:** WAQF Framework (*Wijhah · 'Azam · Qiyam · Fahs*)
- **Jurisprudential & Regulatory References:** AAOIFI Shari'ah Standard No. 60 · AAOIFI GS 13 · PSAK 412 · Law No. 41/2004 on Waqf · OJK POJK 23/2025 · Law No. 27/2022 (`UU PDP`)
