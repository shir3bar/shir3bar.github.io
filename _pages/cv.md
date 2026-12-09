---
layout: archive
title: "Shir Bar - CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}
[2026 CV (PDF)](/files/shirbar-cv-2026.pdf)

Current Research Experience
======
* **2026–present** — **Postdoctoral Fellow**, Beery Lab, MIT Computer Science and Artificial Intelligence Laboratory (CSAIL)
  * Develop methods to distinguish data errors from genuine rare behaviors in large-scale animal movement datasets with Prof. Sara Beery.

Education
======
* **Ph.D. in Zoology**, Tel Aviv University, 2020–2026. Co-advisors Prof. Roi Holzman (Zoology) and Prof. Shai Avidan (Electrical Engineering). GPA 97.
  * Investigated how computer vision can identify rare, fitness-determining behaviors in ecological video data.

* **M.Sc. in Ecology, Evolution and Behavior**, Hebrew University of Jerusalem, 2016–2018. Advisor Prof. Amatzia Genin. Magna cum laude, GPA 93.8.
  * Led a two-year field study of the harvesting cost of grouping in a site-attached reef fish (*Pseudoanthias squamipinnis*) and developed analysis pipelines in MATLAB and R.

* **B.Sc. in Biology and Cognitive Science**, Hebrew University of Jerusalem, 2013–2016. Magna cum laude, GPA 92.28.

Awards & Grants
======
* **2026–2027** — Postdoctoral Fellowship for Marine Sciences, Israeli Council of Higher Education (CHE / VATAT)
* **2026** — Best Talk, Mind-IL Ecology & Conservation Biology Conference
* **2025** — Best Talk, Israeli Association for Aquatic Sciences and Ruppin Academic Center Joint Meeting
* **2023** — Research fellowship by the Mediterranean Sea Research Center of Israel (MERCI)
* **2021** — IDSI - Access and Usage of Cloud Resources by Graduate Students
* **2021** — Microsoft AI for Earth Grant
* **2016–2018** — Faculty of Science Honors Scholarship 


Professional Experience
======

* **2020–Present**  **Volunteer Whale Shark Project Manager**, Sharks in Israel NGO  
  * Lead whale shark data management and individual re-identification via WildMe's Wildbook platform 
  * Contributing to new discoveries in the Red Sea region.

* **July–September 2020** — **Research Assistant**, Prof. Roi Holzman’s lab, School of Zoology, Tel Aviv University
  * Built a video preprocessing pipeline in Python and OpenCV and developed a graphical interface for preprocessing and labeling footage of larval fish behavior.

* **2019** **Marine Biologist**, Love the Oceans NGO, Mozambique  
  * Led the Conservation Adventure Program.
  * Instructed a diverse group of international volunteers and ensured program delivery in high-pressure settings.

* **2015–2018** **TA**, Courses at the Interuniversity Institute for Marine Sciences, Eilat  
  * Delivered field instruction and handled logistics on marine ecology in week-long intensive courses.

* **2014–2015** **Research assistant** at the Risk Management Ecology Lab of Prof. Dror Hawlena, at the department of Ecology, Evolution Behavior, Hebrew University of Jerusalem
  * Assisted a PhD student with research, both field and lab work, requiring creative problem solving.



Skills
======
- **Programming**: Python (PyTorch, scikit-learn, pandas, NumPy, TensorFlow), R (GLMs, Mixed Models, tidyverse)
- **Tools**: Git, Bash, Azure cloud (VMs, Storage)
- **Languages**: Hebrew (native), English (fluent), Spanish (conversational)


{% assign publications_by_date = site.publications | sort: "date" %}
{% assign published_work = publications_by_date | where_exp: "post", "post.category != 'preprints'" %}
{% assign preprints = publications_by_date | where: "category", "preprints" %}

Published Work
======
  <ul>{% for post in published_work reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

{% if preprints.size > 0 %}
Preprints
======
  <ul>{% for post in preprints reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endif %}

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>





