---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I'm a Ph.D. student at Simon Fraser University, advised by [Yuepeng Wang](https://www.cs.sfu.ca/~yuepeng/). My research focuses on automated reasoning and program synthesis/verification. Currently, I am interested in using formal methods to systematically generate tests that expose discrepancies between LLM-generated Python programs and natural-language specifications. 


# 📖 Educations
- *2024.01 - present, Ph.D. in Computing Science, Simon Fraser University 
- *2020.09 - 2022.06*, Master of Science in Data Science, UW-Madison
- *2016.09 - 2020.06*, Bachelor of Science in Statistics, Hunan University

# 💻 Work Experience
- *2023.11 - 2024.01 (Left role for Ph.D. studies)*, Software Engineer, TikTok
- *2022.01 - 2023.08*, Software Engineer, DataChat 

# 📝 Publications 
*Equal contribution

<div class='paper-box'><div class='paper-box-image'><div><div class="badge"></div><img src='images/leanfinderv2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[Lean Finder V2: Semantic Search for Mathlib That Disambiguates User Queries (To Appear at ICLR 2027)](https://arxiv.org/pdf/2610.30843)
  
Jialin Lu*, **Xiaoyu Liu***, Hengrui Luo, Rodrigo Stehling, Linxi Liu, Weiran Sun, Yuepeng Wang, Wuyang Chen

- We introduce Lean Finder V2, a semantic search framework for Mathlib that disambiguates user queries through complementary model-level adversarial training and input-level query rewriting. 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge"></div><img src='images/wkfl.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Synthesizing graph queries from user demonstrations (OOPSLA 2026)](images/oopsla-published.pdf)

**Xiaoyu Liu**, Qikang Liu, Evan Dyce, Yuepeng Wang

- We designed and built **DMiner**, a program synthesis tool that generates reliable graph queries from user intent. DMiner uses a **graph-mining-based structural inference technique** to infer query sketches from user demonstrations, enabling synthesis from lightweight specifications. It then applies a **graph-specific deductive reasoning framework** to identify and prune families of incorrect queries, together with **constraint optimization** to generate correct and concise query logic.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge"></div><img src='images/biostat.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Single-cell network biology characterizes cell-type gene regulation for drug repurposing and phenotype prediction in Alzheimer's disease](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010287)

Chirag Gupta, Jielin Xu, Ting Jin, Saniya Khullar, **Xiaoyu Liu**, Sayali Alatkar, Feixiong Cheng, Daifeng Wang

</div>
</div>

<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->


# 💬 Blogs
- Out Soon! 🔥 
<!-- - *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
