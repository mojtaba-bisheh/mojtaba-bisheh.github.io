---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p style="font-size:0.85em;color:#666;"><i>Last updated: {{ site.time | date: "%B %-d, %Y" }}</i></p>

Summary
---------------
Principal Security Architect specializing in secure silicon, cryptographic hardware, and post-quantum cryptography. Technical leader with hands-on expertise spanning system and microarchitecture, RTL implementation, security analysis, countermeasure design, verification, and silicon security validation.

**Core expertise:** Secure Silicon & SoC Architecture · Cryptographic Hardware · RTL & Microarchitecture · Hardware Security · AI-Assisted RTL & Security · Side-Channel Analysis · SCA Countermeasures · Fault Injection · Formal Verification

Professional Experience
---------------
* <b>Microsoft</b>, US (2022 – present)
  * <i>Principal Security Architect (2025 – present) · Senior Security Engineer (2023 – 2025) · Hardware Engineer II (2022 – 2023)</i>
  * Architected security-critical hardware including <a href="https://github.com/chipsalliance/Caliptra" style="color:#0645AD;">Caliptra</a>, an open-source silicon root of trust, and <a href="https://github.com/chipsalliance/adams-bridge" style="color:#0645AD;">Adams Bridge</a>, a post-quantum cryptography accelerator.
  * Work on the cryptographic hardware of <a href="https://github.com/TesseraHSM/tessera-rtl" style="color:#0645AD;">Tessera</a>, an open-source integrated hardware security module (HSM).
  * Led the architecture and development of hardware acceleration for ML-DSA and ML-KEM, optimizing security, performance, area, and power.
  * Led technical strategy for aligning cryptographic hardware with FIPS 140-3, including ACVP validation and CMVP certification.
  * Defined security architectures and threat-mitigation strategies, translating requirements into microarchitecture, RTL, countermeasures, and verification plans.
  * Developed power, EM, and fault-injection analysis methodologies, including pre-silicon security assessment and attack modeling.
  * Developed masking, blinding, and fault-injection countermeasures for symmetric, ECC, and PQC; performed security-focused RTL and code reviews.
  * Led formal verification and contributed to functional and security validation (CDC, RDC, lint, and design integrity).
  * Developed AI-assisted methodologies for RTL development, design review, and vulnerability identification.
  * Provided technical direction across cross-functional teams and mentored engineers and interns.
* <b>Hardware Security Engineer Intern</b>, Microsoft, US (Fall 2021)
  * Rapid prototyping methodologies for PQC through hardware/software co-design.
* <b>Hardware Cryptographic Engineer Intern</b>, PQSecure Technologies, LLC, Boca Raton, FL (Summer 2021)
  * ECC and PQC cryptographic accelerators for IoT security applications.
* <b>Graduate Research Assistant</b>, Florida Atlantic University, Boca Raton, FL (2019 – 2022)
  * Efficient, side-channel-protected elliptic curve and post-quantum cryptography.
  * NSF-funded research project at the Institute for Sensing and Embedded Network Systems Engineering (I-SENSE).
* <b>Senior Hardware Engineer</b>, Institute for Research in Fundamental Sciences (IPM) (2017 – 2019)
  * FPGA-based real-time distributed control hardware.
* <b>Hardware Engineer</b>, FT Automation Co. (2011 – 2017)
  * FPGA-based computing architectures and embedded controllers.

Education
---------------
* <b>Florida Atlantic University</b>, Boca Raton, FL (2019 – 2022)
  * Ph.D. in Computer Engineering
  * Thesis: "<a href="https://www.proquest.com/openview/b5899faf165732344574958098ef1509/1?pq-origsite=gscholar&amp;cbl=18750&amp;diss=y" style="color:#0645AD;">Efficient and Secure Implementation of Classic and Post-Quantum Public-Key Cryptography</a>"
* <b>M.Sc. in Electronics Engineering</b> (2013 – 2015)
* <b>B.Sc. in Electrical Engineering</b>, minor in Digital Electronics (2007 – 2011)

Honors and Awards
---------------
* Microsoft SPARC Star Award, Dec 2026
* <b style="color:#C00000;">Best Paper Award</b>, IEEE PAINE, for "Adams Bridge Accelerator: Bridging the Post-Quantum Transition", 2026
* Azure Hardware System and Infrastructure Impact Award, 2025
* Microsoft Special Recognition Award, 2023
* <b style="color:#C00000;">Best Paper Recognition</b>, DAC SSH-SoC Workshop, for "Efficient and Side-Channel Resistant Ed25519 on ARM Cortex-M4", 2023
* Honorable Mention, Research Assistant of the Year, FAU College of Engineering, 2022
* Best Ph.D. Thesis Nominee, IEEE International Symposium on Hardware Oriented Security and Trust (HOST), 2022
* FAU Provost Fellowship Award, 2020

Selected Talks and Panels
---------------
10+ invited talks, panels, and technical presentations at ICMC, the OCP Global Summit, and other venues. Co-chair of WPQC'25 at IEEE/ACM ICCAD 2025. Full list: <a href="/talks/" style="color:#0645AD;">Talks</a> and <a href="/lectures/" style="color:#0645AD;">Lectures</a>.

{% assign talks = site.talks | where: "cv_selected", true | sort: "date" | reverse %}
{% for t in talks %}* "{{ t.title }}," {{ t.type }}, <i>{{ t.venue }}</i>, {{ t.location }}, {{ t.date | date: "%b %Y" }}.{% if t.link %} [<a href="{{ t.link }}" style="color:#0645AD;">{% if t.link contains "youtu" %}video{% elsif t.link contains "doi.org" %}paper{% else %}session{% endif %}</a>]{% endif %}{% if t.slides %} [<a href="{{ t.slides }}" style="color:#0645AD;">slides</a>]{% endif %}
{% endfor %}

Selected Patents
---------------
25+ U.S. patents and patent applications on cryptographic architectures, post-quantum cryptography, masking, and side-channel security. Full list: <a href="/publications/#patents" style="color:#0645AD;">Publications</a>.

* <b>M. Bisheh-Niasar</b>, N. K. Upadhyayula, E. Karabulut, and B. S. Pillilli, "Secure NTT and INTT," U.S. Patent 12,632,609, May 2026. [<a href="https://patents.justia.com/patent/12632609" style="color:#0645AD;">link</a>]
* <b>M. Bisheh-Niasar</b> and B. S. Pillilli, "Architecture for number theoretic transform and inverse number theoretic transform," U.S. Patent 12,531,723, Jan. 2026. [<a href="https://patents.justia.com/patent/12531723" style="color:#0645AD;">link</a>]
* <b>M. Bisheh-Niasar</b>, E. Karabulut, and B. S. Pillilli, "Simplified masking for signed cryptography operations," U.S. Patent 12,273,446, Apr. 2025. [<a href="https://patents.justia.com/patent/12273446" style="color:#0645AD;">link</a>]
* L. Beckwith and <b>M. Bisheh-Niasar</b>, "Area efficient architecture for lattice based key encapsulation and digital signature generation," U.S. Patent 11,804,968, Oct. 2023. [<a href="https://patents.justia.com/patent/11804968" style="color:#0645AD;">link</a>]

Selected Publications
---------------
15+ peer-reviewed publications and 1,000+ citations (<a href="https://scholar.google.com/citations?user=b3XxraUAAAAJ" style="color:#0645AD;">Google Scholar</a>). Full list: <a href="/publications/" style="color:#0645AD;">Publications</a>.

{% assign pubs = site.publications | where: "cv_selected", true | sort: "date" | reverse %}
{% for post in pubs %}* {{ post.authors }}, "{{ post.title }}," <i>{{ post.venue }}</i>{% if post.award %}. <b style="color:#C00000;">{{ post.award }}</b>{% endif %}. [<a href="{{ post.paperurl }}" style="color:#0645AD;">paper</a>]{% if post.preprinturl %} [<a href="{{ post.preprinturl }}" style="color:#0645AD;">preprint</a>]{% endif %}
{% endfor %}

<!-- Service: reviewer for many journals and conferences; list to be added.
Service
---------------
* External reviewer, 28th IEEE Symposium on Computer Arithmetic (ARITH 2021)
-->
