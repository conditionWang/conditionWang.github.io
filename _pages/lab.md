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
    </div>
  </header>

  <div class="lab-overview">
    <p class="lab-lead">Lixu's Lab at CUHK (SZ) focuses on <strong>Data-centric Responsible AI</strong>, aiming to build trustworthy, secure, and governable AI systems by addressing fundamental challenges surrounding data throughout the AI lifecycle.</p>
    <p>By integrating machine learning, optimization theory, information theory, and cryptography, we develop principled and practical solutions that enable AI systems to learn effectively from diverse, distributed, and evolving data while respecting data owners’ rights, ensuring regulatory compliance, and maintaining reliability in real-world applications, particularly for foundation models, autonomous agents, and embodied AI systems.</p>
  </div>

  <section class="lab-section" id="pi">
    <h2 class="lab-section__title">Principal Investigator</h2>
    <article class="lab-profile">
      <header class="lab-profile__identity">
        <img src="{{ '/images/profile.png' | relative_url }}" width="144" height="180" alt="Lixu Wang" class="lab-profile__photo">
        <h3>Lixu Wang</h3>
      </header>
      <div class="lab-profile__body">
        <p markdown="span">
          Lixu Wang is an assistant professor in the School of AI at [The Chinese University of Hong Kong (Shenzhen)](https://www.cuhk.edu.cn/en). His recent research interests lie in (1) regulating data usage in AI: IP protection, data valuation, machine unlearning, dual-use risk prevention; (2) protecting data privacy in AI: federated learning, multi-party computation, differential privacy; (3) enabling safe data utilization in special domains: AI for healthcare, AI for science, embodied AI safety.
        </p>
        <p markdown="span">
          Before joining CUHK (Shenzhen), he worked with [Prof. Wei Dong](https://weidong.hk/) as a research fellow at [Nanyang Technological University](https://www.ntu.edu.sg/). He earned his Ph.D. in computer science at [Northwestern University](https://www.northwestern.edu/) under [Prof. Xiao Wang](https://wangxiao1254.github.io/) and [Prof. Qi Zhu](https://scholar.google.com/citations?user=TN09YMcAAAAJ&hl=en), with support from an [IBM PhD Fellowship](https://research.ibm.com/university/awards/fellowships-awardees.html). He holds a B.E. from [Zhejiang University](https://www.zju.edu.cn/english/) under the supervision of [Prof. Xiaoyu Ji](https://sites.google.com/site/xiaoyuijh) and [Prof. Wenyuan Xu](https://scholar.google.com/citations?hl=en&user=FCsdj0YAAAAJ&view_op=list_works).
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
          <img src="{{ member.photo | relative_url }}" width="64" height="80" alt="{{ member.name | escape }}" class="lab-member-card__photo"{% if member.photo_position %} style="object-position: {{ member.photo_position | escape }}"{% endif %}>
          {% else %}
          <div class="lab-member-card__photo" aria-hidden="true"></div>
          {% endif %}
          <div class="lab-member-card__body">
            <h4>{{ member.name | escape }}</h4>
            <p class="lab-member-card__cohort">Cohort: {{ member.cohort | escape }}</p>
            <p class="lab-member-card__research">{{ member.research | escape }}</p>
            <p markdown="span">{{ member.degree | escape }}</p>
            {% if member.advising %}<p markdown="span">{{ member.advising | escape }}</p>{% endif %}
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
