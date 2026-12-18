---
permalink: /
title: "Mojtaba Bisheh-Niasar"
hide_title: true
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<p class="lead-hook">I build the hardware that decides whether a cloud server can be trusted, and that keeps it trustworthy once quantum computers arrive.</p>


I am a **Principal Security Architect** at <a href="https://www.microsoft.com/en-us/" style="color:#0645AD;">Microsoft</a>, working on secure silicon, cryptographic hardware, and post-quantum cryptography (PQC) for Azure, from architecture and RTL to side-channel countermeasures, formal verification, and silicon validation. Three open-source projects carry most of that work:

<div class="feature-grid">
  <div class="feature-card">
    <h3><a href="/portfolio/1-caliptra/">Caliptra</a></h3>
    <p class="feature-tag">The open-source silicon root of trust</p>
    <p>The security block that measures what a data center chip boots and proves it to the cloud. Built in the open at the CHIPS Alliance with Microsoft, Google, AMD, and NVIDIA. <b>I am one of its architects.</b></p>
    <p class="feature-links"><a href="https://github.com/chipsalliance/Caliptra">GitHub</a> · <a href="/talks/2026-04-icmc-2026">ICMC 2026 talk</a></p>
  </div>
  <div class="feature-card">
    <h3><a href="/portfolio/2-adams-bridge/">Adams Bridge</a></h3>
    <p class="feature-tag">Post-quantum crypto, in silicon</p>
    <p>A side-channel-protected accelerator for ML-DSA and ML-KEM, the new NIST post-quantum standards, that lets Caliptra sign firmware and protect keys against future quantum attacks. <b>I lead its architecture and development.</b> <b style="color:#C00000;">Best Paper Award</b>, IEEE PAINE 2026.</p>
    <p class="feature-links"><a href="https://github.com/chipsalliance/adams-bridge">GitHub</a> · <a href="/publication/2026-10-01-adams-bridge-paine">Paper</a> · <a href="https://youtu.be/j9tT2x9P3Kc">OCP 2026 talk</a></p>
  </div>
  <div class="feature-card">
    <h3><a href="/portfolio/3-tessera/">Tessera</a></h3>
    <p class="feature-tag">An open-source HSM inside the server</p>
    <p>HSM-grade key protection placed right next to the workload, announced by Microsoft at the 2026 OCP Global Summit with Marvell and Oracle. <b>I work on its cryptographic hardware.</b></p>
    <p class="feature-links"><a href="https://github.com/TesseraHSM/tessera-rtl">GitHub</a> · <a href="https://azure.microsoft.com/en-us/blog/advancing-hardware-security-with-open-source-integrated-hsm-technology/">Announcement</a></p>
  </div>
</div>

I also lead the technical strategy for aligning our cryptographic hardware with FIPS 140-3 (ACVP validation and CMVP certification), and I develop AI-assisted methods for RTL design, design review, and hardware security analysis.

I received my Ph.D. in Computer Engineering from <a href="https://www.fau.edu/" style="color:#0645AD;">Florida Atlantic University</a> in 2022, working on an NSF-funded project at I-SENSE. My dissertation, "<a href="https://www.proquest.com/openview/b5899faf165732344574958098ef1509/1?pq-origsite=gscholar&amp;cbl=18750&amp;diss=y" style="color:#0645AD;">Efficient and Secure Implementation of Classic and Post-Quantum Public-Key Cryptography</a>," was nominated for the Best Ph.D. Thesis at IEEE HOST 2022. I also hold an M.Sc. in Electronics Engineering and a B.Sc. in Electrical Engineering, and spent eight years building FPGA-based industrial controllers and real-time distributed control systems.

Outside of work, I love hiking, and I walk wherever I can. I enjoy playing volleyball and reading Persian poetry.

Highlights
------------------
* 25+ U.S. patents and patent applications on cryptographic architectures, PQC, masking, and side-channel security
* 15+ peer-reviewed publications (IEEE TCAS-I/II, TVLSI, HOST, ARITH, LATINCRYPT, INDOCRYPT, HASP, PAINE) and 1,000+ citations
* 10+ invited talks, panels, and technical presentations at ICMC, the OCP Global Summit, and other industry venues

Research Interests
------------------
* Secure silicon and root-of-trust architecture
* Secure boot, firmware attestation, and device identity
* Post-quantum cryptography hardware
* Side-channel analysis, fault injection, and countermeasures
* Efficient, side-channel-protected accelerators for symmetric, hash-based, ECC, and lattice-based cryptography
* AI-assisted hardware design and security verification

News
------------------
* **Dec 2026:** Received the Microsoft SPARC Star Award.
* **Oct 2026:** "Adams Bridge Accelerator: Bridging the Post-Quantum Transition" received the <b style="color:#C00000;">Best Paper Award</b> at IEEE PAINE 2026, Phoenix, AZ ([paper](https://doi.org/10.1109/PAINE71115.2026.11820003), [ePrint 2026/256](https://eprint.iacr.org/2026/256)).
* **Oct 2026:** Microsoft announced [Project Tessera](https://azure.microsoft.com/en-us/blog/advancing-hardware-security-with-open-source-integrated-hsm-technology/), an open-source integrated HSM, at the OCP Global Summit ([RTL](https://github.com/TesseraHSM/tessera-rtl)).
* **Oct 2026:** Talk on architectural masking in Adams Bridge 3.0 at the OCP Global Summit ([video](https://youtu.be/j9tT2x9P3Kc)).
* **Apr 2026:** Talk on Adams Bridge ML-KEM integration for post-quantum OCP LOCK in Caliptra at ICMC 2026, Arlington, VA ([session](https://icmconference.org/session/adams-bridge-ml-kem-integration-for-post-quantum-ocp-lock-in-caliptra/), [photo](https://icmconference.org/wp-content/gallery/icmc-26/PXL_20260422_184217630.jpg)).
* **Oct 2025:** Co-chair of WPQC'25, the 1st Workshop on Post-Quantum Cryptography at IEEE/ACM ICCAD 2025, Munich, where I gave an invited talk on how Adams Bridge connects classical and post-quantum cryptography in Caliptra ([talk](/talks/2025-10-iccad-wpqc-2025)).

See all [talks](/talks/) and [publications](/publications/).
