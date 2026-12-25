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

<section class="home-hero">
  <p class="home-hero__role">Ph.D. Researcher · University of Michigan–Dearborn</p>
  <h1 class="home-hero__title">Building intelligent systems that understand and support humans.</h1>
  <p class="home-hero__lead">Combining AI development, human-centered research, and intelligent engineering systems.</p>
  <p class="home-hero__actions">
    <a class="cta cta--light" href="{{ base_path }}/portfolio/">View projects</a>
    <a class="cta cta--outline" href="{{ site.author.resume_EN }}">Download CV</a>
  </p>
</section>

Hello, I'm **Jesudara Omidokun** — you can call me **Dara**. I am a Ph.D. student in **Industrial and Manufacturing Systems Engineering**, advised by Professor [**Bochen Jia**](https://experts.umich.edu/5456-bochen-jia/about) and Professor [**Areen Alsaid**](https://setlab.framer.website/). I study how people interact with automated and intelligent systems, with a current focus on Human Digital Twins and adaptive transparency for automated vehicles. [More about my research](/research/)

## Featured projects

{% assign featured = site.portfolio | where: "featured", true | sort: "order" %}
<div class="project-grid">
{% for project in featured limit:4 %}{% include project-card.html project=project %}{% endfor %}
</div>

<p class="home-more"><a href="{{ base_path }}/portfolio/">All projects</a></p>

## Recent publications

{% include publication-list.html limit=3 compact=true %}

<p class="home-more"><a href="{{ base_path }}/publications/">All publications</a> <a href="{{ site.author.googlescholar }}">Google Scholar</a></p>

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
    <dd>PyTorch, TensorFlow, OpenCV, pose estimation, LLMs and AI agents</dd>
    <dt>Human-centered research</dt>
    <dd>Study design, trust and workload measurement, eye tracking, mixed-effects models, SEM</dd>
    <dt>Engineering</dt>
    <dd>Python, C++, MATLAB, CARLA, ROS, embedded vehicle control</dd>
  </dl>
</div>

<p class="home-more"><a href="{{ base_path }}/experience/">Full experience and skills</a> <a href="{{ base_path }}/contact/">Contact me</a></p>
