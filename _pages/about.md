---
permalink: /
title: "Jesudara Omidokun (Dara)"
excerpt: "Human-Centered AI, Human Factors, Automated Driving, and Intelligent Systems"
author_profile: true
hide_title: true
wide: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}
<link rel="stylesheet" href="{{ '/assets/css/home-portfolio-grid.css' | relative_url }}">

<section class="home-hero">
  <p class="home-hero__role">Ph.D. Researcher · University of Michigan–Dearborn</p>
  <h1 class="home-hero__title">Building intelligent systems that understand and support humans.</h1>
  <p class="home-hero__lead">Combining AI development, human-centered research, and intelligent engineering systems.</p>
  {% assign cv_url = site.author.resume_EN | default: '/files/JesudaraResume.pdf' %}
  {% unless cv_url contains '://' %}{% assign cv_url = cv_url | relative_url %}{% endunless %}
  <p class="home-hero__actions">
    <a class="cta cta--light" href="{{ '/portfolio/' | relative_url }}">View projects</a>
    <a class="cta cta--outline" href="{{ cv_url }}">View CV</a>
  </p>
  <p class="home-hero__availability">Open to Summer 2027 research and engineering internships.</p>
</section>

Hello, I'm **Jesudara Omidokun** — you can call me **Dara**. I am a Ph.D. student in **Industrial and Manufacturing Systems Engineering** at the University of Michigan–Dearborn, advised by Professor [**Bochen Jia**](https://experts.umich.edu/5456-bochen-jia/about) and Professor [**Areen Alsaid**](https://setlab.framer.website/). My research examines how people interact with automated and intelligent systems, including human digital twins and adaptive transparency for automated vehicles. I am also developing my capabilities in LLM systems and agentic AI. [More about my research]({{ '/research/' | relative_url }})

<section class="home-featured" aria-labelledby="featured-projects">
  <div class="home-featured__heading">
    <h2 id="featured-projects">Featured projects</h2>
    <a class="home-featured__all" href="{{ '/portfolio/' | relative_url }}">All projects <span aria-hidden="true">→</span></a>
  </div>
  {% assign featured = site.portfolio | where: "featured", true | sort: "order" %}
  {% if featured.size > 0 %}
  <div class="home-featured__grid">
    {% for project in featured limit:4 %}
      {% include home-project-card.html project=project %}
    {% endfor %}
  </div>
  {% endif %}
</section>

## Recent publications

{% include publication-list.html limit=3 compact=true %}

<p class="home-more"><a href="{{ '/publications/' | relative_url }}">All publications</a> <a href="{{ site.author.googlescholar }}">Google Scholar</a></p>

## Experience & technical capabilities

<div class="home-columns">
  <ul class="role-list">
    <li><strong>Graduate Research Assistant</strong><span>University of Michigan–Dearborn</span></li>
    <li><strong>Automotive R&amp;D Intern, Connected and Automated Vehicles</strong><span>Hitachi America, Ltd.</span></li>
    <li><strong>Graduate Student Instructor / Teaching Support</strong><span>Engineering probability and statistics</span></li>
    <li><strong>IEEE Student Branch Chair</strong><span>University of Michigan–Dearborn</span></li>
  </ul>
  <dl class="skill-list">
    <dt>AI and machine learning</dt>
    <dd>PyTorch, TensorFlow, OpenCV, pose estimation; developing expertise in LLM inference, evaluation and AI agents.</dd>
    <dt>Human-centered research</dt>
    <dd>Study design, trust and workload measurement, eye tracking, mixed-effects models, SEM</dd>
    <dt>Engineering</dt>
    <dd>Python, C++, MATLAB, CARLA, ROS, embedded vehicle control</dd>
  </dl>
</div>

<p class="home-more"><a href="{{ '/experience/' | relative_url }}">Full experience and skills</a> <a href="{{ '/contact/' | relative_url }}">Contact me</a></p>
