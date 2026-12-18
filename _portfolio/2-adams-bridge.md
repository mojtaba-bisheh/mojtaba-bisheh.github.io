---
title: "Adams Bridge: Post-Quantum Cryptography Accelerator"
excerpt: "Adams Bridge is a side-channel-protected hardware accelerator for ML-DSA and ML-KEM, the NIST post-quantum standards, integrated into Caliptra."
collection: portfolio
---

<a href="https://github.com/chipsalliance/adams-bridge">Adams Bridge</a> is an open-source hardware accelerator for the NIST lattice-based post-quantum standards ML-DSA (FIPS 204) and ML-KEM (FIPS 203), developed for the Caliptra root of trust.

**My role:** I lead its architecture, development, design review, and validation, including TVLA side-channel leakage assessment.

* Unified datapath shared between ML-DSA and ML-KEM to save silicon area
* Side-channel countermeasures including masking and shuffling
* Enables quantum-resistant firmware signing in Caliptra and ML-KEM key management for OCP LOCK
* Adams Bridge 3.0 adds architectural masking that uses the linearity of the number theoretic transform (NTT) to protect ML-DSA and ML-KEM at lower cost

Read more in the paper: M. Bisheh-Niasar, E. Karabulut, K. Upadhyayula, M. Norris, B. Pillilli, "Adams Bridge Accelerator: Bridging the Post-Quantum Transition," IEEE PAINE 2026 ([ePrint 2026/256](https://eprint.iacr.org/2026/256)).

* RTL: <a href="https://github.com/chipsalliance/adams-bridge">github.com/chipsalliance/adams-bridge</a>

**Related papers and posters**
* [Adams Bridge Accelerator: Bridging the Post-Quantum Transition](/publication/2026-10-01-adams-bridge-paine), IEEE PAINE 2026, <b style="color:#C00000;">Best Paper Award</b>
* Low-Cost Side-Channel Protection for Adams Bridge Dilithium Accelerator, [poster](/publications/#posters), CHES 2024

**Related talks**
* [Architectural Masking for PQC: Adams Bridge 3.0 Leveraging NTT Linearity](/talks/2026-10-ocp-global-summit-adams-bridge-masking), OCP Global Summit 2026
* [Adams Bridge ML-KEM Integration for Post-Quantum OCP LOCK in Caliptra](/talks/2026-04-icmc-2026), ICMC 2026
* [How Adams Bridge Connects Classical and PQC in Caliptra Roots of Trust](/talks/2025-10-iccad-wpqc-2025), WPQC'25 at ICCAD 2025
* [Side Channel Countermeasures for the Adams Bridge Accelerator](/talks/2024-10-ocp-global-summit-adams-bridge-sca), OCP Global Summit 2024
* [Adams Bridge Accelerator](/talks/2024-04-ocp-emea-summit-adams-bridge) and [The Bridge Accelerator](/talks/2024-04-ocp-emea-summit-quantum-bridge-accelerator), OCP EMEA Summit 2024

**Related patents**
* [Secure NTT and INTT](https://patents.justia.com/patent/12632609)
* [Architecture for number theoretic transform and inverse number theoretic transform](https://patents.justia.com/patent/12531723)
* [Lattice based cryptographic rejection bounded sampling](https://patents.justia.com/patent/12585832)
* [Low-cost, high-security solutions for digital signature algorithm](https://patents.justia.com/patent/12273462)
* [Simplified masking for signed cryptography operations](https://patents.justia.com/patent/12273446)
* [Low-cost masking for post-quantum cryptography](https://patents.justia.com/patent/20260121834)
* [Optimizing MakeHint on a hardware platform](https://patents.justia.com/patent/20260039466)
* [Memory conflict resolution for Dilithium cryptography](https://patents.justia.com/patent/20260010490)
* [Reconfigurable butterfly architecture](https://patents.justia.com/patent/20260037218)
* [Dilithium modular reduction architecture](https://patents.justia.com/patent/20250335155)
