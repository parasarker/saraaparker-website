---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<a class="sp-button" href="{{ site.baseurl }}/files/Parker_CV.pdf">Download full CV (PDF)</a>

Education
======
* **Ph.D., Ecology, Behavior & Evolution**, Boston University, 2029 (expected)
  * Graduate Certificate in Civic Science Communication (in progress)
  * Advisor: Dr. Lynette Strickland
* **B.S., Sustainability** (Natural Resource Management), Chatham University, 2024
  * Minor: Food Studies

Research experience
======
* **2024–present: Doctoral research**, Boston University
  * Genomic, developmental, and reproductive mechanisms of color variation in tortoise beetles
* **[Years]: Research technician**, University of Pittsburgh
  * *Mimulus* resurrection study of plant responses to megadrought
* **[Summer]: SOARE summer research program**, [Institution]
  * Gustatory receptor annotation in *Culex* mosquitoes
* **2022: Field research**, Allegheny National Forest
  * Dragonfly diversity surveys

Awards & fellowships
======
* NSF Graduate Research Fellowship Program, Honorable Mention, [Year]
* [Other awards and grants]

Publications
======
  <ul>{% for post in site.publications reversed %}{% if post.category == "manuscripts" %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>

Presentations
======
  <ul>{% for post in site.publications reversed %}{% if post.category == "posters" %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>

Teaching & mentoring
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Service & community
======
* Co-Treasurer, oSTEM at Boston University
* Graduate student food pantry coordinator, BGSA
