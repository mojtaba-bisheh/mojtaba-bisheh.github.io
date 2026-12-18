---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

15+ peer-reviewed publications and 1,000+ citations across IEEE journals and hardware-security and cryptography venues. For citation counts and the most up-to-date list, see <a href="https://scholar.google.com/citations?user=b3XxraUAAAAJ" style="color:#0645AD;">Google Scholar</a>.

Journals and Conferences
---------------
{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign current_year = "" %}
{% for post in pubs %}
  {% assign year = post.date | date: "%Y" %}
  {% if year != current_year %}
    {% unless forloop.first %}</ul>{% endunless %}
<h3>{{ year }}</h3>
<ul>
    {% assign current_year = year %}
  {% endif %}
  <li>{{ post.authors }}, "<a href="{{ base_path }}{{ post.url }}" style="color:#0645AD;">{{ post.title }}</a>," <i>{{ post.venue }}</i>.{% if post.award %} <b style="color:#C00000;">{{ post.award }}</b>.{% endif %} [<a href="{{ post.paperurl }}" style="color:#0645AD;">paper</a>]{% if post.preprinturl %} [<a href="{{ post.preprinturl }}" style="color:#0645AD;">preprint</a>]{% endif %}</li>
  {% if forloop.last %}</ul>{% endif %}
{% endfor %}

Posters
---------------
* E. Karabulut, <b>M. Bisheh-Niasar</b>, K. Upadhyayula, and M. Norris, "Low-Cost Side-Channel Protection for Adams Bridge Dilithium Accelerator," <i>Poster, Conference on Cryptographic Hardware and Embedded Systems (CHES 2024)</i>, Halifax, Canada, September 2024.
* <b>M. Bisheh-Niasar</b>, D. Lo, A. Parthasarathy, B. Pelton, B. Pillilli, and B. Kelly, "PQC Cloudization: Rapid Prototyping of Scalable NTT/INTT Architecture to Accelerate Kyber," <i>Poster, Conference on Cryptographic Hardware and Embedded Systems (CHES 2023)</i>, Prague, Czech Republic, September 2023. [<a href="https://ches.iacr.org/2023/acceptedposters.php" style="color:#0645AD;">CHES posters</a>]

Patents
---------------
25+ U.S. patents and patent applications on cryptographic architectures, post-quantum cryptography, masking, and side-channel security.

{% include patents.md %}

Thesis
---------------
* <b>Mojtaba Bisheh-Niasar</b>, "Efficient and Secure Implementation of Classic and Post-Quantum Public-Key Cryptography," <i>Ph.D. Dissertation, Florida Atlantic University</i>, August 2022. <b style="color:#C00000;">Nominated for Best Ph.D. Thesis, IEEE HOST 2022</b>. [<a href="https://www.proquest.com/openview/b5899faf165732344574958098ef1509/1?pq-origsite=gscholar&cbl=18750&diss=y" style="color:#0645AD;">link</a>] [<a href="https://www.youtube.com/watch?v=4Zf_isEdhzs" style="color:#0645AD;">defense video</a>]
