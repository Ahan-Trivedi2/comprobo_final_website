---
layout: page
title: milestones
permalink: /milestones/
description: The story of how we got to our final product, written for a general audience.
nav: true
nav_order: 2
---

<!-- COURSE REQUIREMENT: Milestone blog posts, suitable for a general audience.
     Edit the posts themselves in the _milestones/ folder. -->

<div class="projects">
  {%- assign sorted_milestones = site.milestones | sort: "importance" -%}
  <div class="projects-grid">
    {%- for project in sorted_milestones -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
</div>
