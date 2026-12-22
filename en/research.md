---
layout: page
title: Research
lang: en
permalink: /en/research/
---

<p>Explore our research themes below. Available detail pages are currently in Japanese.</p>

<div class="research-grid">

  <!-- factory_amr -->
  {% assign ready_factory = true %}
  {% if ready_factory %}
  <a href="{{ '/research/factory_amr/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_factory %}disabled{% endunless %}">
    {% unless ready_factory %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/SCANinHamanaE.png' | relative_url }}" alt="Factory AMR">
    <h3>Autonomous Mobile Robots for Reconfigurable Factories</h3>
    <p><small>Details in Japanese</small></p>
    <p>
      We use VGM localization to automate material transport in factories where equipment layouts change frequently.
    </p>
    <div class="tags">
      <span class="tag tech">AMR</span>
      <span class="tag industry">Factory Automation</span>
    </div>
  </div>
  {% if ready_factory %}
  </a>
  {% endif %}

  <!-- vgm_core -->
  {% assign ready_vgm = true %}
  {% if ready_vgm %}
  <a href="{{ '/research/vgm_core/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_vgm %}disabled{% endunless %}">
    {% unless ready_vgm %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/vmg_flow2025.png' | relative_url }}" alt="VGM localization">
    <h3>Advancing VGM Localization</h3>
    <p><small>Details in Japanese</small></p>
    <p>
      We develop variants such as Ceiling-VGM and Panorama-VGM, integrating NDT and optimization to improve localization.
    </p>
    <div class="tags">
      <span class="tag tech">AI</span>
      <span class="tag tech">VGM</span>
      <span class="tag tech">Optimization</span>
    </div>
  </div>
  {% if ready_vgm %}
  </a>
  {% endif %}

  <!-- library -->
  {% assign ready_library = false %}
  {% if ready_library %}
  <a href="{{ '/research/library/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_library %}disabled{% endunless %}">
    {% unless ready_library %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/AMRinTCL.png' | relative_url }}" alt="Library Robotics">
    <h3>Detecting Misshelved Library Books</h3>
    <p>
      We detect misshelved books and visualize their locations on a map to support efficient library operations.
    </p>
    <div class="tags">
      <span class="tag tech">AI</span>
      <span class="tag tech">Digital Twin</span>
      <span class="tag life">Service Robotics</span>
    </div>
  </div>
  {% if ready_library %}
  </a>
  {% endif %}

  <!-- custodial -->
  {% assign ready_custodial = false %}
  {% if ready_custodial %}
  <a href="{{ '/research/custodial/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_custodial %}disabled{% endunless %}">
    {% unless ready_custodial %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/dirt_monitoring.png' | relative_url }}" alt="Custodial Robotics">
    <h3>Cleanliness Monitoring for Facility Maintenance</h3>
    <p>
      We quantify the spatial distribution of dirt to support detailed cleaning plans.
    </p>
    <div class="tags">
      <span class="tag tech">AI</span>
      <span class="tag tech">Digital Twin</span>
      <span class="tag life">Smart Living</span>
    </div>
  </div>
  {% if ready_custodial %}
  </a>
  {% endif %}

  <!-- agritech_amr -->
  {% assign ready_agri = false %}
  {% if ready_agri %}
  <a href="{{ '/research/agritech_amr/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_agri %}disabled{% endunless %}">
    {% unless ready_agri %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/Field_of_AgliTech2.jpg' | relative_url }}" alt="Agritech AMR">
    <h3>Autonomous Navigation for Agricultural Robots</h3>
    <p>
      We work toward autonomous navigation and robotic assistance for agricultural tasks in outdoor environments.
    </p>
    <div class="tags">
      <span class="tag tech">AMR</span>
      <span class="tag industry">AgriTech</span>
    </div>
  </div>
  {% if ready_agri %}
  </a>
  {% endif %}

  <!-- map_generation -->
  {% assign ready_map = false %}
  {% if ready_map %}
  <a href="{{ '/research/map_generation/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_map %}disabled{% endunless %}">
    {% unless ready_map %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/scans.png' | relative_url }}" alt="Map Generation">
    <h3>Efficient Reference Map Generation</h3>
    <p>
      We automate and streamline the construction of 3D reference models.
    </p>
    <div class="tags">
      <span class="tag tech">VGM</span>
      <span class="tag tech">Optimization</span>
    </div>
  </div>
  {% if ready_map %}
  </a>
  {% endif %}

  <!-- multi_amr -->
  {% assign ready_multi = false %}
  {% if ready_multi %}
  <a href="{{ '/research/multi_amr/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_multi %}disabled{% endunless %}">
    {% unless ready_multi %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/MAPD-withVGM.png' | relative_url }}" alt="Multi AMR">
    <h3>Coordination of Multiple AMRs</h3>
    <p>
      We develop cooperative transport systems that combine scalability and stable operation.
    </p>
    <div class="tags">
      <span class="tag tech">AMR</span>
      <span class="tag industry">Factory Automation</span>
    </div>
  </div>
  {% if ready_multi %}
  </a>
  {% endif %}

  <!-- autonomy -->
  {% assign ready_autonomy = false %}
  {% if ready_autonomy %}
  <a href="{{ '/research/autonomy/' | relative_url }}" class="research-card-link">
  {% endif %}
  <div class="research-card {% unless ready_autonomy %}disabled{% endunless %}">
    {% unless ready_autonomy %}<span class="card-arrow">Coming soon</span>{% else %}<span class="card-arrow">→</span>{% endunless %}
    <img src="{{ '/assets/images/research/autonomy.svg' | relative_url }}" alt="Autonomy">
    <h3>Autonomous Systems</h3>
    <p>
      We investigate the theoretical foundations of autonomy through the relationship between information and action.
    </p>
  </div>
  {% if ready_autonomy %}
  </a>
  {% endif %}

</div>
