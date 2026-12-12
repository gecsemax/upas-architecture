# UPAS: Unlinkable Personhood & Authentication Stack

[![IETF Draft](https://img.shields.io/badge/IETF-draft--gecse--upas--architecture--00-blue.svg)](https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/)
[![Version](https://img.shields.io/badge/version-v2.1%20blueprint-informational.svg)](#changelog)
[![Zenodo v1.8](https://img.shields.io/badge/v1.8%20DOI-10.5281%2Fzenodo.25076322-blue.svg)](https://doi.org/10.5281/zenodo.25076322)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)
[![Author](https://img.shields.io/badge/Author-Max%20Gecse%20%7C%20Blackanalytica-black.svg)](https://blackanalytica.com)

**Author:** Max Gecse, Principal Cybersecurity Architect (https://blackanalytica.com)  
**IETF & Specification Inquiries:** `ietf@blackanalytica.com`  
**Latest version:** v2.1 (Open Architectural Blueprint, December 2026; supersedes v1.8 and incorporates v1.9–v2.0)  
**DOI:** v2.1 pending assignment · v1.8 archived at `10.5281/zenodo.25076322` · v1.7 (*Lattice*) archived at `10.5281/zenodo.24983020`  
**IETF Internet-Draft:** `draft-gecse-upas-architecture-00` (Individual Submission, 2026-12-11; `https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/`)  
**ORCID:** `0009-0008-3294-1119`

> **Naming & compatibility note:** Up to `v1.7`, this project was called *Lattice*. It was renamed to **UPAS** to avoid confusion with post-quantum lattice-based cryptography (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which appears in the §11 post-quantum migration plan. All domain-separation tags in `v2.1` use the `upas/v2/` prefix; values derived under `v1.x` (`upas-anchor/v1`, `upas/v1`) or earlier drafts are not compatible. Old links to `gecsemax/lattice-architecture` redirect here.

## Overview

Most identity systems force users to choose between privacy and security. Centralized identity providers can track users across services and are single points of failure. Fully anonymous systems, on the other hand, remain exposed to Sybil farms, credential stuffing, and session hijacking.

UPAS separates one-time personhood deduplication from day-to-day authentication at individual services. Each person holds a vector link secret `s` (`N = 64` scalars of `Z_q`) and signer entropy `e` sealed under a hardware wrapping key (`K_wrap` in a TPM 2.0 or Secure Enclave), alongside a P-256 device key pair `(sk_dev, pk_dev)` whose public coordinates are represented as four 128-bit limbs (`dk.x0`, `dk.x1`, `dk.y0`, `dk.y1`). From `s` and `e`, the wallet derives a context-scoped pseudonym `nym_RP` for each relying party (RP). An RP sees the same pseudonym across visits for a given context—supporting at most one account per credential per context (or per index)—while distinct contexts and RPs cannot link pseudonyms under the stated assumptions.

## Repository Contents

- **UPAS Architecture Specification (v2.1, Open Architectural Blueprint):** Covers trust zones (`Z1`–`Z6`), `upas-profile-2` parameters, eIDAS 2.0 / EUDI Wallet context (§1.1), JSON Web Proof (`upas-personhood-v2`) credential layout, enrollment and Threshold-OPRF deduplication (§3), per-state anchor profiles and lifecycle rules (§3.3–§3.4), `nym_RP` presentations and the circuit-free device-binding proof (`π_bridge` over Tom-256, §4.2–§4.3), WebAuthn and DBSC session binding (§4.4–§5), security goals (`I-1`–`I-8`) and threat model (§6–§7), dynamic universal accumulator revocation (§8), C2SP transparency and issuer accreditation (§9), infrastructure hardening (§10), two-phase post-quantum migration (§11), EU/GDPR privacy considerations (§12), open problems (§13), validation plan (§14), and registration items (§15).
- **IETF Internet-Draft (`draft-gecse-upas-architecture-00`):** Individual submission snapshot published on 2026-12-11 alongside ongoing working revisions in this repository.
- **Earlier versions & appendices:** Supersedes `v1.8` and incorporates `v1.9` and `v2.0` changes (summarised in Appendix A).

## Core Architectural Pillars

- **Blind issuance & per-state anchors (`Z1`, `Z2`, `Z3`, `Z5`):** Accredited issuers (`Z2`) verify identity evidence under a per-state anchor profile (such as an ICAO 9303 eMRTD with Passive Authentication, Active/Chip Authentication, and presentation/injection-attack liveness checks, or an eligible EUDI PID), check `pk_dev` key attestation, obtain blinded threshold-OPRF (`2HashTDH` over `ristretto255`) outputs `T` and `z` from `Z3`, reserve `T` at `Z5`, blind-sign a BBS (`BLS12-381`) JSON Web Proof credential over `s` (with signer entropy `e` bound to `gen`, `z`, and log commitment `C_0`), and delete identity evidence, `pk_dev`, attestation, and `z` after issuance.
- **Scoped pseudonyms & Sybil bounds (`Z3`, `Z4`, `Z5`):** Pseudonyms `nym_RP` are scoped to `context_id` (`upas/v2/ctx`, `scope_RP`, and optional `ctx`), with site-level scope derived from the platform origin and Public Suffix List snapshot, related sites capped at 5, and a per-site/global context budget (`N = 64` vector secret, at most 3 distinct non-empty contexts per site, warning at `N - 1 = 63`). RPs store pseudonyms only as `HMAC(k_RP, nym_RP)`.
- **Lifecycle, recovery, resets & disputes (`§3.4`, `§4.4`):** Supports blind renewal on a valid issuer key; device addition/replacement (`D-1`) using optional backups of `(s, r_0)` (excluding `e`) with zero-knowledge linking proof `π_link` and fresh identity re-proofing (up to 5 live credentials per anchor); single-device revocation; rate-limited `catastrophic_reset` (at most once per 12 months per anchor, advancing `gen` and setting `enrolled` week to the reset week); dispute handling with escalated review for repeat disputes within 36 months; and account rebinding.
- **Device-bound & hardware-assisted sessions (`§4.3`–`§5`):** At onboarding, step-up, re-presentation (recommended at least every 90 days), and renewal, the wallet proves possession of `sk_dev` via `π_bridge` (`draft-cllz-cfrg-ecdsa-pop-00` circuit-free Sigma-protocol proof over Tom-256) without exposing `pk_dev`. Everyday logins use WebAuthn passkeys bound to `nym_RP` (with a 5-minute onboarding transaction window and recommended 24-hour device-addition delay), paired with Device Bound Session Credentials (DBSC, 5–10 minute cookie refresh intervals) and DPoP (RFC 9449) tokens where supported, with explicit fallbacks and platform caveats (including Apple Digital Credentials API / App Attest constraints).
- **Private revocation & transparency (`Z5`, `Z6`, `§8`–`§9`):** Uses a threshold-managed dynamic universal accumulator over `BLS12-381` in non-membership mode with 24-hour epochs, a 2-hour grace period (26-hour maximum revocation latency), and fixed 14-epoch witness update windows over Oblivious HTTP (RFC 9458), paired with C2SP-format transparency logs cosigned by independent witnesses (`Z6`), key-consistency rules, and re-keying tombstones (§3.5, §12).
- **Two-phase post-quantum migration (`§11`):** Separates statistically zero-knowledge proof transcripts from discrete-log pseudonyms, commitments (`C_0`), and OPRF keys vulnerable to a CRQC: **Phase 1** introduces hybrid TLS key agreement (`X25519MLKEM768`, RFC 10024), dual signatures (`ML-DSA-65` and `SLH-DSA`) for registry/log/witness keys, keyed-hash RP storage, and context budgets; **Phase 2** migrates pre-CRQC to fresh link secrets `s_pq`, post-quantum commitments, proof-system-aligned PRFs, lattice/STARK credentials (such as LaBRADOR), and post-quantum OPRF/MPC evaluation.

## Status and Limitations

UPAS v2.1 is an open architectural blueprint and specification proposal, not a deployed production system or a formal security proof of the composed system:

- Several referenced building blocks (`BBS`, `Blind BBS`, `BBS pseudonyms`, `JWP modular BBS`, `ECDSA PoP`, `Sigma protocols`, `Fiat-Shamir`, `Digital Credentials API`, and `DBSC`) are still drafts (with near-term draft expirations and version-alignment checks noted in §1 and §13).
- §13 documents open problems, including formal composition and cost measurement of `π_bridge` and sub-proofs, hiding nonce point `K` against a subverted secure element, a software-only profile, rogue-issuer minting prevention, `Z3` key-rotation MPC/verification-share procedures, legal assessment of log erasure/tombstones, multi-nationality deduplication, public log batch metadata, range-proof constructions, accumulator reduction tightness, EUDI/HSM cryptographic acceptance, Apple platform support, draft alignment, witness distribution sizing, operational funding models, and recovery UX.
- Out-of-band account rental/coercion, multi-citizenship Sybil exposure, compromised endpoints/OS, and reset/renewal edge cases are bounded rather than eliminated and tracked in §6–§7 and §14.

Feedback, critique, and review from the cryptography, identity, and systems security community are welcome. Please open an issue or write to `ietf@blackanalytica.com`.

## Changelog

- **v2.1 (December 2026):** Supersedes `v1.8` and incorporates `v1.9` and `v2.0` revisions; targets `upas-profile-2` and `upas/v2/` tags; binds signer entropy `e` to `(z, gen, C_0)` after commitment verification; adds per-state anchor profiles, `D-1` / per-device revocation / catastrophic reset / dispute & rebinding rules, `π_bridge` over Tom-256, `Z6` witness zone and C2SP transparency log, 26-hour revocation latency bound, Apple/OpenID4VP fallback rules, DBSC coverage notes, two-phase PQC migration (§11), GDPR/eIDAS 2.0 mapping (§12), open problems (§13), validation plan (§14), and registration considerations (§15).
- **v1.9 & v2.0 (December 2026):** Interim architectural revisions consolidated into `v2.1` (see Appendix A).
- **v1.8 (2026-12-11):** Renamed from *Lattice* to *UPAS*; updated domain-separation tags to `upas-anchor/v1` and `upas/v1`; added end-to-end flow, passkey-bound DBSC registration rules, revocation epochs/freshness, status note, and open problems.
- **v1.7 (2026-12-08):** Initial public version, published under the name *Lattice* (DOI: `10.5281/zenodo.24983020`).

## Citation

For the v2.1 specification blueprint (DOI pending assignment):

```bibtex
@techreport{gecse2026upas_v2_1,
  author      = {Gecse, Max},
  title       = {{UPAS: Unlinkable Personhood \& Authentication Stack, Technical Architecture Specification (Version 2.1)}},
  institution = {Blackanalytica},
  year        = {2026},
  month       = dec,
  note        = {Open Architectural Blueprint; DOI pending assignment}
}
