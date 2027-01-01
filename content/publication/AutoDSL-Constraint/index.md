---
title: 'Automated Constraint Specification for Job Scheduling by Regulating Generative Model With Domain-Specific Representation'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Yu-Zhe Shi
  - Qiao Xu
  - Yanjia Li
  - admin
  - Huamin Qu
  - Lecheng Ruan
  - Qining Wang

# Author notes (optional)
author_notes:
  - 'Equal contribution'
  - 'Equal contribution'
  - ''
  - ''
  - ''
  - 'Corresponding author'
  - ''

date: '2025-08-06T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2025-10-03T02:34:11Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['article-journal']

# Publication name and optional abbreviated publication name.
publication: In *IEEE Transactions on Automation Science and Engineering*
publication_short: In *IEEE T-ASE'25*

abstract: >-
  Advanced Planning and Scheduling (APS) systems have become indispensable for modern manufacturing operations, enabling optimized resource allocation and production efficiency in increasingly complex and dynamic environments.
  While algorithms for solving abstracted scheduling problems have been extensively investigated, the critical prerequisite of specifying manufacturing requirements into formal constraints remains manual and labor-intensive.
  Although recent advances of generative models, particularly Large Language Models (LLMs), show promise in automating constraint specification from heterogeneous raw manufacturing data, their direct application faces challenges due to natural language ambiguity, non-deterministic outputs, and limited domain-specific knowledge.
  This paper presents a constraint-centric architecture that regulates LLMs to perform reliable automated constraint specification for production scheduling.
  The architecture defines a hierarchical structural space organized across three levels, implemented through domain-specific representation to ensure precision and reliability while maintaining flexibility.
  Furthermore, an automated production scenario adaptation algorithm is designed and deployed to efficiently customize the architecture for specific manufacturing configurations.
  Experimental results demonstrate that the proposed approach successfully balances the generative capabilities of LLMs with the reliability requirements of manufacturing systems, significantly outperforming pure LLM-based approaches in constraint specification tasks.

# Summary. An optional shortened abstract.
summary: >-
  This paper presents a practical solution for automating the conversion of raw manufacturing information into job scheduling specifications, addressing a common challenge in implementing APS systems.
  The proposed architecture can process diverse manufacturing documentation formats, from semi-structured route sheets to natural language instructions, while ensuring reliability through domain-specific representations.

tags:
- Smart Manufacturing
- Constraint Specification
- Domain-Specific Representation

# Display this page in the Featured widget?
featured: false

url_pdf: 'https://ieeexplore.ieee.org/document/11115108'
# url_code: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_dataset: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_poster: ''
# url_project: ''
# url_slides: ''
# url_source: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_video: 'https://youtube.com'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: 'System architecture and end-to-end workflow for the automated generation of constraint specifications for job scheduling in smart manufacturing.'
  alt_text: 'A domain-specific language translates production instructions and route sheets into scheduling constraints and converts the resulting schedule into a production plan.'
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
  # - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
# slides: example
slides: ""
---

This paper received the [2026 IEEE Transactions on Automation Science and Engineering Best Paper Award](https://www.ieee-ras.org/awards-recognition/publications-awards/ieee-transactions-on-automation-science-and-engineering-best-paper-award/).

<!-- Keep the caption below the diagram so it doesn't cover panel B. -->
<style>
  .pub .featured-image-wrapper {
    max-height: none !important;
  }
  .pub .featured-image-wrapper .article-header-caption {
    position: static;
    display: block;
    background: transparent;
    color: inherit;
    text-align: center;
  }
</style>
