---
title: "Tessera: Open-Source Integrated HSM Cryptographic Hardware"
excerpt: "Project Tessera is an open-source integrated hardware security module (HSM), announced by Microsoft at the 2026 OCP Global Summit with Marvell and Oracle. Its RTL provides side-channel-aware cryptographic accelerators for AES, ECC, RSA, SHA-2, SHA-3, HMAC, DRBG, ML-DSA and ML-KEM."
collection: portfolio
---

Project Tessera is an open-source integrated hardware security module (HSM) that places HSM-grade key protection next to the workload on the server. Microsoft announced it at the 2026 OCP Global Summit as the open-source evolution of Azure Integrated HSM, developed with Marvell, Oracle, and the Open Compute Project, with its architecture, firmware, and software made public and post-quantum readiness built in ([Azure blog, Oct 2026](https://azure.microsoft.com/en-us/blog/advancing-hardware-security-with-open-source-integrated-hsm-technology/)).

**My role:** I work on Tessera's cryptographic hardware.

<a href="https://github.com/TesseraHSM/tessera-rtl">tessera-rtl</a> is the Apache-2.0 RTL for its cryptographic accelerators:

* AES (all modes)
* ECC (ECDSA and ECDHE) and RSA (2K, 3K, 4K)
* SHA-2 (256, 384, 512, including masked variants) and SHA-3/SHAKE
* HMAC (256, 384, 512) and HMAC-DRBG
* ML-DSA and ML-KEM at all security levels

* RTL: <a href="https://github.com/TesseraHSM/tessera-rtl">github.com/TesseraHSM/tessera-rtl</a>

**Related patents**
* [Side channel analysis protected HMAC architecture](https://patents.justia.com/patent/20250106034)
* [Elliptic curve cryptography masked blinding countermeasure](https://patents.justia.com/patent/12457092)
* [Scalar masking countermeasure](https://patents.justia.com/patent/12664259)
* [Montgomery multiplier architecture](https://patents.justia.com/patent/12500736)
* [Side channel attack resistant cryptographic accelerator](https://patents.justia.com/patent/12381742)
