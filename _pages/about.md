---
permalink: /
title: "Yukun Zhou（周宇坤/Ethan）"
seo_title: "Yukun Zhou（周宇坤/Ethan） - Physics-Based Simulation & Robotics"
description: "Yukun Zhou（周宇坤/Ethan） researches physics-based simulation, computer graphics, deformable objects, and robotics."
hide_title: true
author_profile: true
sidebar:
  nav: "home_sections"
redirect_from:
  - /about/
  - /about.html
---



> 🚧 **Work in Progress:** This website is still under development and being updated.

About Me
======

I am **Yukun Zhou（周宇坤/Ethan）**. My background combines physics-based simulation research, graphics engineering, game development, HCI, and applied machine learning.

I am especially interested in developing physics-based simulation algorithms and systems that are physically meaningful, computationally efficient, and useful for interactive applications, and in applying them to robotics.

Previously, I worked on rod insertion, soft-body Projective Dynamics, cutting simulation, and VBD-based optimization methods under the supervision of Dr. [Zhongkai Zhang](https://scholar.google.com/citations?hl=zh-CN&user=IsXcUo4AAAAJ&view_op=list_works&sortby=pubdate). I also worked on fluid simulation during a summer research internship with Dr. [Bo Zhu](https://faculty.cc.gatech.edu/~bozhu/). I am currently a research assistant at [UCLA](https://www.ucla.edu/), advised by Dr. [Chenfanfu Jiang](https://www.math.ucla.edu/~cffjiang/index.html). <span style="color: #8B5A2B;">My current work focuses on robotics and physics-based simulation.</span>

Education
======

- **[University of Southern California](https://www.usc.edu/)**, M.S. in Computer Science - Game Development, 2023 - 2025. CGPA: 3.87 / 4.0.
- **[City University of Hong Kong](https://www.cityu.edu.hk/en)**, B.S. in Computer Science, Minor in Creative Media, 2019 - 2023. First Class Honors; CGPA: 3.8 / 4.3; top 10%

<span id="research-output"></span>

Publications & Manuscripts
======
{: #publications-manuscripts}

- Yuxiong Qin, <u>Yukun Zhou</u>, Qinfu Zhang, and Zhongkai Zhang. **SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation.** Accepted by ACM Transactions on Graphics (TOG), 2026.
- (Under review) <u>Yukun Zhou</u>\*, Shiwei Hong\*, and Zhicong Lu. **I Was Playing Anyway: Consumption, Labor, Guilt, and Self-Discipline in Mobile Game Economies among Low Resource Chinese College Students.** ACM CHI Conference on Human Factors in Computing Systems, 2027.

Ongoing Work
======
{: #ongoing-work}

- (Manuscript in preparation) <u>Yukun Zhou</u>\*, Yumeng He\*, Fanlian Zeng, Yu Fang, Chun Yuan, Yanjia Huang, Yin Yang, Yunuo Chen, and Chenfanfu Jiang. **RealCable: A Real2Sim2Real Pipeline for Elastoplastic Cable Manipulation.**
- (Manuscript in preparation) <u>Yukun Zhou</u>, Yuxiong Qin, and Zhongkai Zhang. **Rod Insertion into Deformable Materials.**

\* Equal contribution.

Research
======

<div class="research-entry" markdown="1">
**Research Assistant**<br>
University of California, Los Angeles, Los Angeles, USA<br>
Advised by Dr. [Chenfanfu Jiang](https://www.math.ucla.edu/~cffjiang/index.html), June 2026 - Present.

- Working on robot-learning policy training, real-to-sim-to-real workflows, and real-robot perception and control experiments.
- **Co-first-author manuscript in preparation**: *RealCable: A Real2Sim2Real Pipeline for Elastoplastic Cable Manipulation.*

*Demos and further details are not publicly available prior to publication, but I am happy to discuss the work.*
</div>

<div class="research-entry" markdown="1">
**Joint RA-PhD Program - Physics-Based Simulation**<br>
Chinese Academy of Sciences (Hong Kong Institute of Science and Innovation) and The Chinese University of Hong Kong, Hong Kong<br>
Advised by Dr. [Zhongkai Zhang](https://scholar.google.com/citations?hl=zh-CN&user=IsXcUo4AAAAJ&view_op=list_works&sortby=pubdate) and Dr. [Hongbin Liu](https://www.cair-cas.org.hk/article/29), July 2025 - June 2026.

- **First-author manuscript in preparation**: *Rod Insertion into Deformable Materials.* Research on accurate rod-insertion simulation algorithms based on Projective Dynamics and Cosserat rods using Lagrangian constraint-based methods, including rod contact pressure and rotational friction.
- Contributed to the formulation, implementation, and experiments for **SchurVBD**, accepted for publication in **ACM Transactions on Graphics (TOG), 2026**.
- Developed and reproduced SDF soft-body contact, DiSect differentiable cutting, FEM, Projective Dynamics cutting with low-rank update methods, and lung puncturing simulation with Warp.
- Completed human brain 3D reconstruction from MRI images using neural networks.

{% include media-row.html label="CAS and CUHK research" accent="blue" media_key="research_cas_cuhk_preview" limit=2 %}

<p class="detail-link"><a href="/projects/cas-cuhk-ra/" target="_blank" rel="noopener noreferrer" data-new-tab="true">View CAS and CUHK RA-PhD project <span aria-hidden="true">&rarr;</span></a></p>
</div>

<div class="research-entry" markdown="1">
**Summer Research Intern - Fluid Simulation about Neural and Particle Flow Map**<br>
Georgia Institute of Technology, Atlanta, USA<br>
Advised by Dr. [Bo Zhu](https://faculty.cc.gatech.edu/~bozhu/), June 2024 - September 2024.

- Replicated the Neural Flow Map algorithm in Taichi and developed a real-time 3D stable fluid simulation using OpenGL compute shaders.
- Accelerated Particle Flow Map simulation with long-range mapping and short-range projection, achieving an 80% speed improvement.

{% include media-row.html label="Georgia Tech research" accent="violet" media_key="research_georgia_tech" limit=2 %}
</div>

<div class="research-entry" markdown="1">
**Part-time Research Assistant - HCI Research on Games and Players**<br>
City University of Hong Kong, Hong Kong<br>
Advised by Dr. [Zhicong Lu](https://www.cs.toronto.edu/~luzhc/), June 2022 - September 2023.

- **Co-first-author manuscript under review at ACM CHI 2027**: *I Was Playing Anyway: Consumption, Labor, Guilt, and Self-Discipline in Mobile Game Economies among Low Resource Chinese College Students.*
- Completed an HCI research project on games and ICT4D, leading 13 interviews, thematic analysis, and discussion of the findings to identify design implications and further application scenarios for enhancing player well-being.
</div>

Projects
======

{% assign projects = site.portfolio | sort: "order" %}
<div class="project-list">
{% for project in projects %}
  {% include project-card.html project=project %}
{% endfor %}
</div>

Work Experience
======

- **Grader for [CSCI 520: Computer Animation and Simulation](https://viterbi-web.usc.edu/~jbarbic/cs520-s25/)**<br>
  University of Southern California, Los Angeles, USA<br>
  Course taught by Dr. [Jernej Barbic](https://viterbi-web.usc.edu/~jbarbic/), January 2025 - May 2025.
- **Data Science Intern (Full-time, Four Days a Week)**<br>
  Siemens Mobility, Hong Kong, June 2021 - March 2022.
  - Designed and developed map matching, route matching, traffic flow prediction algorithms, and machine-learning time-series models including bi-LSTM, encoder-decoder LSTM, and ARIMA.
  - Manipulated databases and processed data in Python to support database development and maintenance.

Awards
======

- **Entrance Full Tuition Scholarship**, City University of Hong Kong, 2019 - 2023.
- **Dean's List Awards for Outstanding Academic Performance**, City University of Hong Kong, 2019 - 2023.
