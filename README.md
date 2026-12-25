# UPAS: Unlinkable Personhood & Authentication Stack

[![IETF Draft](https://img.shields.io/badge/IETF-draft--gecse--upas--architecture--03-blue.svg)](https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/)
[![Version](https://img.shields.io/badge/version-v2.5.1-informational.svg)](#changelog)
[![Zenodo v2.5](https://img.shields.io/badge/v2.5%20DOI-10.5281%2Fzenodo.25637959-blue.svg)](https://doi.org/10.5281/zenodo.25637959)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)
[![Author](https://img.shields.io/badge/Author-Max%20Gecse%20%7C%20Blackanalytica-black.svg)](https://blackanalytica.com)

**Author:** Max Gecse, Principal Cybersecurity Architect (https://blackanalytica.com)  
**IETF & Specification Inquiries:** `ietf@blackanalytica.com`  
**Latest version:** v2.5.1 (Technical Architecture Specification, December 2026; corrects v2.5, which supersedes v2.1)  
**Credential profile (wire format):** `upas-profile-2.4`, unchanged in v2.5.1  
**DOI:** v2.5.1 pending assignment · v2.5 `10.5281/zenodo.25637959` · v2.1 `10.5281/zenodo.25133297` · v1.8 `10.5281/zenodo.25076322` · v1.7 (*Lattice*) `10.5281/zenodo.24983020`  
**IETF Internet-Draft:** `draft-gecse-upas-architecture-03` (Individual Submission, 2026-12-25; `https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/`)  
**ORCID:** `0009-0008-3294-1119`

> **Naming & compatibility note:** Up to `v1.7`, this project was called *Lattice*. It was renamed to **UPAS** to avoid confusion with post-quantum lattice-based cryptography (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which appears in the §11 post-quantum migration plan. All domain-separation tags use the `upas/v2/` prefix; values derived under `v1.x` (`upas-anchor/v1`, `upas/v1`) are not compatible. Values derived under the `upas/v2/` tags of v2.1 are unchanged. Old links to `gecsemax/lattice-architecture` redirect here.

## Overview

Most identity systems force users to choose between privacy and security. Centralized identity providers can track users across services and are single points of failure. Fully anonymous systems, on the other hand, remain exposed to Sybil farms, credential stuffing and session hijacking.

UPAS separates one-time personhood deduplication from day-to-day authentication at individual services. Each person holds a vector link secret `s` (`N = 64` scalars of `Z_q`) and signer entropy `e` sealed under a hardware wrapping key (`K_wrap` in a TPM 2.0 or Secure Enclave), alongside a P-256 device key pair `(sk_dev, pk_dev)`. From `s` and `e`, the wallet derives a context-scoped pseudonym `nym_RP` for each relying party (RP). An RP sees the same pseudonym across visits for a given context, supporting at most one account per credential per context, while distinct contexts and RPs cannot link pseudonyms under the stated assumptions.

## Repository Contents

- **UPAS Technical Architecture Specification (v2.5.1):** trust zones (`Z1`–`Z6`) and profile parameters (§1–§2); enrollment, threshold-OPRF deduplication, anchor profiles and lifecycle (§3); pseudonym scope, presentation and the device-binding proof `π_bridge` (§4); DBSC session binding (§5); security goals and threats (§6–§7); revocation (§8); transparency and accreditation (§9); infrastructure hardening (§10); post-quantum migration (§11); privacy, regulation and the position relative to the EUDI specifications (§12); open problems (§13); implementation and measurements (§14); registration (§15); protocol messages and encodings (§16); construction and security argument of the presentation proof (§17); deployment and operations (§18); changes (Appendix A), test vectors (Appendix B), review guide and claims register (Appendix C) and the full extraction argument for `π_bridge` (Appendix D).
- **Reference implementation `upas-ref` (TypeScript):** every derivation and proof of `upas-profile-2.4`, checked byte for byte against the published fixtures of the CFRG BBS, Blind BBS, pseudonym, Sigma-protocol and Fiat–Shamir drafts and the RFC 9497 vectors; the test vectors of Appendix B; mechanised checks of the extraction algebra; and measurement harnesses for browsers (`bench/bench.html`) and native code (`bench/native`, Rust).
- **IETF Internet-Draft (`draft-gecse-upas-architecture-03`):** the architecture part of the specification (§1–§13 and §16), with the construction, measurements and appendices referenced in the full specification.

## Core Architectural Pillars

- **Blind issuance & per-state anchors (`Z1`, `Z2`, `Z3`, `Z5`):** Accredited issuers verify identity evidence under a per-state anchor profile (an ICAO 9303 eMRTD with chip authentication and liveness checks, or an eligible EUDI PID), check the key attestation of `pk_dev`, obtain threshold-OPRF outputs `T` and `z` (`2HashTDH` over `ristretto255`) from `Z3`, reserve `T` at `Z5`, and blind-sign a BBS credential over the committed link secret with the issuance operation of the CFRG pseudonym draft, with signer entropy `e` bound to `gen`, `z` and the log commitment `C0`.
- **Specified protocol and proofs (§16–§17):** binary message formats for every zone boundary; the core proof is the BBS pseudonym proof of the CFRG drafts with UPAS inputs; `π_bridge` binds each presentation to the hardware P-256 key through a transfer to Tom-256 and the scalar-multiplication and point-addition proofs of `draft-cllz-cfrg-ecdsa-pop-01`, with seeded openings (about 40 KB); range, equality and non-membership sub-proofs; a pinned transcript on the duplex sponge of the Fiat–Shamir draft.
- **Scoped pseudonyms & Sybil bounds:** pseudonyms are scoped to a site-level `context_id`, with related sites capped at 5 and a per-site and global context budget. RPs store pseudonyms only as `HMAC(k_RP, nym_RP)`.
- **Lifecycle, recovery, resets & disputes (§3.4, §4.4):** blind renewal; device addition with optional backups of `(s, r0)` and the linking proof `π_link`, up to 5 live credentials per anchor; per-device revocation; rate-limited catastrophic reset; disputes with escalated review; account rebinding.
- **Device-bound sessions (§4–§5):** everyday logins use WebAuthn passkeys bound to `nym_RP`, with DBSC (5–10 minute cookie refresh) and DPoP where supported, and explicit fallbacks for platforms without the Digital Credentials API.
- **Private revocation & transparency (§8–§9):** a universal accumulator over BLS12-381, one per issuer key, with a cap that keeps Cheon's attack on q-SDH at about 2^115 operations; revoked handles also reach the accumulators of later issuer keys, so renewed credentials stay revocable; initial witnesses from public data or from threshold managers; 24-hour epochs and a 26-hour maximum revocation latency; public witness updates over Oblivious HTTP; C2SP-format transparency logs cosigned by independent witnesses (`Z6`).
- **Threshold committee (§16.4):** distributed key generation with complaint rounds over a signed bulletin board, proactive refresh, and key rotation whose online phase needs any `t` nodes.
- **Two-phase post-quantum migration (§11):** Phase 1 with hybrid TLS key agreement (`X25519MLKEM768`, RFC 10024), dual-signed registry, log and witness keys and keyed-hash RP storage; Phase 2 with fresh link secrets, post-quantum commitments and lattice- or STARK-based credentials before a cryptographically relevant quantum computer exists.

## Status and Limitations

UPAS is a technical architecture specification with a reference implementation, not a deployed production system:

- Several building blocks (BBS, Blind BBS, BBS pseudonyms, JWP modular BBS, ECDSA proof of possession, Sigma protocols, Fiat–Shamir, the Digital Credentials API and DBSC) are still drafts; the profile pins exact revisions and gets a new profile when a revision changes octets.
- The security argument is a proof sketch in the random-oracle model with rewinding extraction; the algebra of the extraction is checked by machine, but there is no machine-checked proof of the whole system and no claim of universal composability. Independent review is pending; Appendix C lists every claim and what it rests on.
- Phone measurements are open: §14.2 gives operation counts, native per-operation costs on a server core, estimates and a measurement protocol with user-experience budgets.
- §13 lists the remaining open problems, among them subverted secure elements, rogue-issuer minting, multiple nationalities, log erasure, platform support and operation and funding.

Feedback, critique and review from the cryptography, identity and systems security community are welcome. Please open an issue or write to `ietf@blackanalytica.com`.

## Changelog

- **v2.5.1 (December 2026):** corrections to revocation: revoked handles are added to the accumulators of all later live keys of the issuer, so that renewed credentials stay revocable; the accumulator managers compute initial-witness values themselves and refuse revoked handles; the managers multiply only the points of the batch-update chain. No octets change; the profile stays `upas-profile-2.4`.
- **v2.5 (2026-12-25):** supersedes v2.1; adds the protocol layer (§16), the construction and security argument of the presentation proof (§17, Appendix D), per-issuer-key revocation with threshold managers, the threshold committee protocols, the reference implementation, test vectors, measurements, the review guide, deployment stages and the position relative to the EUDI specifications (DOI: `10.5281/zenodo.25637959`).
- **v2.2–v2.4:** internal working drafts, not published; their changes are incorporated into v2.5.
- **v2.1 (2026-12-12):** supersedes v1.8 and incorporates the internal drafts v1.9 and v2.0; `upas-profile-2` and `upas/v2/` tags; signer entropy bound to `(z, gen, C0)`; per-state anchor profiles; lifecycle rules; `π_bridge` over Tom-256; witness zone `Z6`; 26-hour revocation latency bound; post-quantum migration; GDPR and eIDAS 2.0 mapping (DOI: `10.5281/zenodo.25133297`).
- **v1.8 (2026-12-11):** renamed from *Lattice* to *UPAS*; tags `upas-anchor/v1` and `upas/v1`; end-to-end flow, revocation epochs, open problems (DOI: `10.5281/zenodo.25076322`).
- **v1.7 (2026-12-08):** initial public version, published under the name *Lattice* (DOI: `10.5281/zenodo.24983020`).

## Citation

```bibtex
@techreport{gecse2026upas_v2_5,
  author      = {Gecse, Max},
  title       = {{UPAS: Unlinkable Personhood \& Authentication Stack, Technical Architecture Specification (Version 2.5.1)}},
  institution = {Blackanalytica},
  year        = {2026},
  month       = dec,
  note        = {Corrects version 2.5, doi:10.5281/zenodo.25637959}
}
```
