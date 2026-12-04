---
permalink: /lab/
layout: lab
title: "Lixu's Lab"
excerpt: "Research group of Lixu Wang."
author_profile: false
---

<div class="lab-page">
  <header class="lab-header">
    <img src="{{ '/images/lab_logo.png' | relative_url }}" width="2172" height="724" alt="Let AI X TRUST" class="lab-wordmark">
    <div class="lab-masthead">
      <h1>Lixu's Lab</h1>
      <p>School of AI <span aria-hidden="true">&middot;</span> CUHK (Shenzhen)</p>
    </div>
  </header>

  <div class="lab-overview">
    <p class="lab-lead">Lixu's Lab at CUHK (SZ) focuses on <strong>Data-centric Responsible AI</strong>, aiming to build trustworthy, secure, and governable AI systems by addressing fundamental challenges surrounding data throughout the AI lifecycle.</p>
    <div class="lab-overview__columns">
      <p>Our research spans data privacy and ownership protection, data usage authorization and verification, data valuation, robust and collaborative learning, machine unlearning, and AI agent safety.</p>
      <p>By integrating machine learning, optimization theory, information theory, and cryptography, we develop principled and practical solutions that enable AI systems to learn effectively from diverse, distributed, and evolving data while respecting data owners’ rights, ensuring regulatory compliance, and maintaining reliability in real-world applications, particularly for foundation models, autonomous agents, and embodied AI systems.</p>
    </div>
  </div>

  <section class="lab-section" id="pi">
    <h2 class="lab-section__title">Principal Investigator</h2>
    <article class="lab-profile">
      <header class="lab-profile__identity">
        <img src="{{ '/images/profile.png' | relative_url }}" width="72" height="90" alt="Lixu Wang" class="lab-profile__photo">
        <div>
          <h3>Lixu Wang</h3>
          <p class="lab-profile__role">Assistant Professor, School of AI, CUHK (Shenzhen)</p>
        </div>
      </header>
      <div class="lab-profile__body">
        <p>
          Lixu Wang is an assistant professor in the School of AI at The Chinese University of Hong Kong (Shenzhen). Previously, he was a research fellow at Nanyang Technological University (NTU) and worked with Prof. Wei Dong. He received his Ph.D. in Computer Science at Northwestern University (NU), advised by Prof. Xiao Wang and Prof. Qi Zhu, and supported by the IBM PhD Fellowship. Before Northwestern, he obtained his B.E. from Zhejiang University (ZJU) in July 2020 under the supervision of Prof. Xiaoyu Ji and Prof. Wenyuan Xu.
        </p>
        <p>
          His research is dedicated to building responsible AI by addressing real-world data concerns. By enabling AI to learn effectively from broader datasets at lower cost, we empower the creation of useful models capable of transforming multiple domains. At the same time, policymakers worldwide are raising the bar for data governance. AI systems built with these data concerns addressed can support lawful data use, protect data owners’ rights, and maintain compliance across their full lifecycle. To this end, he develops novel methods in domain generalization, federated learning, continual learning, machine unlearning, and multi-party computation, drawing on optimization theory, information theory, and cryptography.
        </p>
        <div class="lab-profile__links">
          <a href="/#about-me" target="_self">Homepage</a>
          <a href="mailto:{{ site.author.email | escape }}">Email</a>
          <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a>
          <a href="https://github.com/{{ site.author.github | escape }}">GitHub</a>
        </div>
      </div>
    </article>
  </section>

  <section class="lab-section" id="students">
    <h2 class="lab-section__title">Group Members</h2>

    <div class="lab-roster-group">
      <h3>PhD Students</h3>
      <div class="lab-roster">
        {% for member in site.data.lab_members.phd %}
        <article class="lab-member-card">
          {% if member.photo %}
          <img src="{{ member.photo | relative_url }}" alt="{{ member.name | escape }}" class="lab-member-card__photo">
          {% else %}
          <div class="lab-member-card__photo" aria-hidden="true"></div>
          {% endif %}
          <div class="lab-member-card__body">
            <h4>{{ member.name | escape }}</h4>
            <p class="lab-member-card__cohort">Cohort: {{ member.cohort | escape }}</p>
            <p class="lab-member-card__research">{{ member.research | escape }}</p>
            <p>{{ member.degree | escape }}</p>
            {% if member.advising %}<p>{{ member.advising | escape }}</p>{% endif %}
          </div>
        </article>
        {% endfor %}
      </div>
    </div>

    <div class="lab-roster-group">
      <h3>MPhil Students</h3>
    </div>

    <div class="lab-roster-group">
      <h3>Research Assistants</h3>
      <dl class="lab-assistants">
        {% for member in site.data.lab_members.research_assistants %}
        <div><dt>{{ member.name | escape }}</dt><dd>{{ member.affiliation | escape }}</dd></div>
        {% endfor %}
      </dl>
    </div>
  </section>
</div>
