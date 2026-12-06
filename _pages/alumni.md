---
layout: page
permalink: /alumni/
title: Alumni & Former Collaborators
nav_title: Alumni
nav: true
nav_order: 6
---

Former members of our group. Affiliations below are those recorded during their time with us.

{% assign former_members = site.members | where: "status", "former" %}

<section class="people-section">
  <h4>Research Assistants</h4>
  {% assign research_assistants = former_members | where: "role", "research_assistant" %}
  {% for member in research_assistants %}
    {% include member_info.liquid member=member %}
  {% endfor %}
</section>

<section class="people-section">
  <h4>Interns</h4>
  {% assign interns = former_members | where: "role", "intern" %}
  {% for member in interns %}
    {% include member_info.liquid member=member %}
  {% endfor %}
</section>

<section class="people-section">
  <h4>Collaborators</h4>
  {% assign collaborators = former_members | where: "role", "collaborator" %}
  {% for member in collaborators %}
    {% include member_info.liquid member=member %}
  {% endfor %}
</section>

<p><a href="{{ '/people/' | relative_url }}">Current members</a></p>
