---
permalink: /
title: "About Me"
author_profile: true
prompt_file: "about.md"
greeting: "Hi, I'm"
greeting_name: "Mridulla"
redirect_from:
  - /about/
  - /about.html
---

My name is Mridulla Ganesh and I'm a senior studying Computer Engineering at Purdue University. I love learning about complex systems and their interactions, all the way from silicon to software! I've worked on building test systems for CPUs at AMD, studied datacenter network congestion with Dr. Xiaoqi Chen, and emulators to understand hardware-software interactions. For more details about my work, check out my [Projects](/portfolio/).

{% include prompt.html file="currently.yml" label="Currently" %}

- **Studying:** Computer Engineering, Purdue University — B.S. 2027
- **Working:** Product Development Engineer @ AMD — Austin, TX
- **Researching:** AI network performance, with Dr. Xiaoqi Chen
- **Interested in:** networks · hardware design · embedded systems · test systems

{% if site.site_theme == "astro" %}
{% include prompt.html cmd="ls -l" dir="projects/" label="Projects" %}

{% include project-list.html %}
{% endif %}

{% include prompt.html file="outside_of_tech.txt" label="Outside of Tech" %}

I recently started running (thanks Austin) and aiming to run a half marathon by next year! I also want to get better at playing [Chess](https://www.chess.com/member/modulooo), which has been a long time goal of mine that I've only just gotten back into.

{% include prompt.html file="whats_next.txt" label="What's Next?" %}

I'm currently looking at Full Time Roles, Graduate School Opportunities or Research Collaborations in computer systems and architecture, after I graduate in **May 2027**.

Feel free to reach out via email or connect with me on [LinkedIn](https://www.linkedin.com/in/mridulla-ganesh/)!

