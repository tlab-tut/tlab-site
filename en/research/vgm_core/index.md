---
layout: research_en
title: VGM Core
show_title: false
permalink: /en/research/vgm_core/
translation_url: /research/vgm_core/
lang: en
---

[← Research]({{ '/en/research/' | relative_url }})

# VGM Core

**Keywords:** Visual-Geometric Matching, localization, monocular camera, 6DoF<br>
**Category:** Core technology research

---

## 1. Background

Localization is a fundamental capability for autonomous mobile robots operating indoors. This research advances Visual-Geometric Matching (VGM), which combines geometric and visual information to achieve accurate localization with low-cost sensors.

---

## 2. Technical Approach

![Visual-Geometric Matching workflow]({{ '/assets/vmg_flow2025.png' | relative_url }})

- 6DoF pose estimation using a monocular RGB camera
- Direct matching between 3D maps and images
- Integration of PnP, EKF, and NDT
- A distributed architecture based on ROS 2

---

## 3. Achievements

<div class="youtube-wrapper">
  <iframe src="https://www.youtube.com/embed/Xupyi6MbwEs" title="Visual-Geometric Matching demonstration" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

- [Selected papers]({{ "/en/publications/" | relative_url }})
- Construction of experimental environments
- Evaluation of localization in real environments

---

## 4. Ongoing Work

- Further development of Ceiling-VGM
- Development of Panorama-VGM applications
- Improved computational efficiency
