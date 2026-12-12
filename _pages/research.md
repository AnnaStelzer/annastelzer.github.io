---
layout: research
permalink: /research/
title: Research
subtitle: Publications &amp; scholarly work
description: Working papers, journal publications, conference presentations, and refereeing by Anna Stelzer.
nav: true
nav_order: 2
data_file: research
---

<nav class="profiles" aria-label="Research profiles">
  {% if site.data.socials.scholar_userid %}
    <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}">Google Scholar</a>
  {% endif %}
  {% if site.data.socials.orcid_id %}
    <a href="https://orcid.org/{{ site.data.socials.orcid_id }}">ORCID</a>
  {% endif %}
  {% if site.data.socials.github_username %}
    <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
  {% endif %}
</nav>
