---
layout: about
title: About
permalink: /
description: "Arash Akbari — PhD student in Computer Engineering at Northeastern University, advised by Prof. Yanzhi Wang. Research on vision-language-action (VLA) models, world action models, and efficient physical AI."
keywords: "Arash Akbari, Northeastern University, Yanzhi Wang, PhD Computer Engineering, VLA, vision-language-action, world action models, world models, efficient deep learning, physical AI, foundation models, model compression, quantization, robotics"
subtitle: "PhD Student at Northeastern University · akbari.ara@northeastern.edu"

profile:
  align: right
  image: prof_arash.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Palace of Fine Arts, San Francisco</p>

news: true # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
experience: true # includes the education and research experience section
social: true # includes social icons at the bottom of the page
---

I am a PhD student in Computer Engineering at [Northeastern University](https://www.northeastern.edu/), advised by Prof. [Yanzhi Wang](https://www.yanzhiwang.com/index.html). I work on **efficient physical AI**: making robot foundation models, such as **vision-language-action (VLA) models** and **world action models (WAMs)**, small and fast enough to run in real time on edge hardware and real robots without losing task success. My work follows three threads:

- **Action-aware compression.** Quantization guided by how much each part of the model affects the robot's actions. [ActQuant](https://actquant.github.io) (NeurIPS 2026) keeps VLAs accurate at or below 3 bits per weight, and [Q-WAM](https://arxiv.org/abs/2609.33269) brings world action models to 4-bit weights and activations.
- **Fast action generation.** Single-step distillation for world action models ([Flash-WAM](https://flashwam.github.io)) and parallel action decoding with ensemble voting for VLAs ([VOTE](https://arxiv.org/abs/2507.05116)).
- **Real-world deployment and evaluation.** Characterizing [how VLAs scale from edge to cloud GPUs](https://arxiv.org/abs/2509.11480), testing on UR3 arms and a Unitree G1 humanoid, and benchmarking whether generative world models obey physical laws ([PhyGround](https://phyground.github.io)).

I earned my M.S. in Computer Engineering from [Northeastern University](https://www.northeastern.edu/) and my B.Sc. in Computer Science from the [University of Tehran](https://en.wikipedia.org/wiki/University_of_Tehran). I have interned at [Honda Research Institute USA](https://usa.honda-ri.com), at [CNRS](https://www.cnrs.fr/) with Dr. [Timothée Masquelier](https://cerco.cnrs.fr/pagesp/tim/), and at [CISPA](https://cispa.de/) with [Xiao Zhang](https://xiao-zhang.net).

Feel free to reach out via email if you'd like to discuss research or potential collaborations.
