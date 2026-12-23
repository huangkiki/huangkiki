<div align="center">
  <h1>
    <img src="assets/emoji/robot.gif" width="32" height="32" alt="Robot">
    Hi, I’m Kiki Huang
    <img src="assets/emoji/wave.gif" width="32" height="32" alt="Waving hand">
  </h1>
  <h3>Agentic Robotics &amp; Simulation</h3>
  <p>
    Robotics Simulation Platforms · Evaluation Harnesses<br>
    Physically Grounded World Models · Dexterous Manipulation
  </p>
  <p>
    <a href="mailto:huangyue0719@outlook.com" title="Email: huangyue0719@outlook.com"><img src="assets/icons/email.svg" width="28" height="28" alt="Email"></a>&nbsp;&nbsp;&nbsp;
    <a href="https://github.com/huangkiki" title="GitHub"><img src="assets/icons/github.svg" width="28" height="28" alt="GitHub"></a>&nbsp;&nbsp;&nbsp;
    <a href="https://www.linkedin.com/in/huangkiki" title="LinkedIn"><img src="assets/icons/linkedin.svg" width="28" height="28" alt="LinkedIn"></a>&nbsp;&nbsp;&nbsp;
    <a href="https://www.xiaohongshu.com/user/profile/62f72244000000001f0176ea" title="REDNOTE · 12K+ followers"><img src="assets/icons/rednote.svg" width="28" height="28" alt="REDNOTE"></a>
  </p>
  <p>
    <a href="https://www.xiaohongshu.com/user/profile/62f72244000000001f0176ea">REDNOTE · 12K+ followers</a>
  </p>
</div>

---

I’m a **Robotics Simulation Engineer in Beijing** working at the intersection of **Agentic Robotics & Simulation**, building simulation platforms and evaluation harnesses that bring together physics simulation, rendering, sensor models, and robot control. Previously, I worked on **production autonomous driving simulation for Baidu Apollo**.

My background is in **numerical modeling of physical systems**. I hold a master’s degree in Petroleum Engineering from China University of Petroleum, where I developed **physics-guided surrogate models for reservoir simulation**, combining neural networks with mass-balance principles to predict how fluid distributions evolve over time—work that shaped my focus on making **physical laws intrinsic to learned models**.

I’m currently focused on **physically grounded world models and Agentic Robotics**—exploring how embodied agents can internalize the physical structure and dynamics beneath observations, orchestrate skills in closed-loop interaction, and continuously test their plans and predictions against **physical evidence**, from **dexterous manipulation** to real-time simulation benchmarks.

## Open Source & Community

<h3><a href="https://github.com/huangkiki/dailypaper-skills">DailyPaper Skills</a> <a href="https://github.com/huangkiki/dailypaper-skills/stargazers"><img src="https://img.shields.io/github/stars/huangkiki/dailypaper-skills?style=flat&amp;logo=github&amp;label=Stars" alt="GitHub Stars"></a></h3>
<p>Turns new arXiv and Hugging Face papers into a <strong>prioritized reading queue</strong>, with critical reviews and linked Markdown notes in English or Chinese.</p>

<h3><a href="https://github.com/miao-org/awesome-supermimic">Awesome SuperMimic</a> <a href="https://github.com/miao-org/awesome-supermimic/stargazers"><img src="https://img.shields.io/github/stars/miao-org/awesome-supermimic?style=flat&amp;logo=github&amp;label=Stars" alt="GitHub Stars"></a></h3>
<p>A bilingual guide for <strong>finding and comparing community reproductions and extensions</strong> of SuperMimic, with direct links to code, reported results, and documented limitations.</p>

## Research & Engineering

### 1. Robot Simulation Platforms

<a href="https://raw.githubusercontent.com/zsibot/matrix/55ad3fec77deaf1b589d27fa6cc4bfca4553754e/demo_gif/Town10.gif"><img align="right" src="https://raw.githubusercontent.com/zsibot/matrix/55ad3fec77deaf1b589d27fa6cc4bfca4553754e/demo_gif/Town10.gif" width="360" alt="MATRiX quadruped navigation in the Town10 simulation"></a>

<h3><a href="https://github.com/zsibot/matrix">MATRiX</a> <a href="https://github.com/zsibot/matrix/stargazers"><img src="https://img.shields.io/github/stars/zsibot/matrix?style=flat&amp;logo=github&amp;label=Stars" alt="GitHub Stars"></a></h3>
<p>An integrated robotics simulation platform combining <strong>Unreal Engine 5 rendering and MuJoCo dynamics</strong>, configurable robot models, calibrated sensor simulation, motion control, and ROS 2-compatible communication for robot development and evaluation.</p>
<p><sub>MATRiX · Town10 navigation</sub></p>

<br clear="right">

### 2. World Model

<h3><a href="https://github.com/zsibot/gawm">GAWM: Geometry-Aware World Model</a> <a href="https://github.com/zsibot/gawm/stargazers"><img src="https://img.shields.io/github/stars/zsibot/gawm?style=flat&amp;logo=github&amp;label=Stars" alt="GitHub Stars"></a></h3>
<p>Our action-conditioned JEPA world model combines latent prediction with <strong>state alignment (SA) and inverse dynamics (IDM) losses</strong>. <strong>SA trains a head to predict measured physical states from consecutive latent representations</strong>, encouraging the encoder to retain physical configuration and motion. IDM provides complementary supervision by predicting executed actions from latent pairs. Physical states are used only for training supervision. At deployment, GAWM plans toward visual goals with CEM in latent space, without reconstructing future images.</p>
<p><strong>Toward Physically Grounded JEPA World Models for Goal-Conditioned Robotic Planning</strong><br>
<em>Accepted to the IROS 2026 Workshop on Physical World Models for Scaling Embodied AI.</em><br>
<a href="https://arxiv.org/abs/2609.03565">Paper</a> · <a href="https://github.com/zsibot/gawm">Code</a> · <a href="https://huggingface.co/kikihuang/GA-WM">Model Checkpoints</a></p>
<p align="center">
<a href="assets/projects/gawm-architecture.png"><img src="assets/projects/gawm-architecture.png" width="800" alt="GAWM model architecture from Figure 1: visual encoder E, action-conditioned predictor F, state-alignment head G (SA), inverse-dynamics head H (IDM), and their training losses"></a><br>
<sub>GAWM model architecture · <a href="https://arxiv.org/html/2609.03565v2#S0.F1">Figure 1 from the paper</a></sub>
</p>

---

I welcome discussions and collaboration on **Agentic Robotics & Simulation**, physically grounded world models, dexterous manipulation, and physics solvers.

<sub>[Project visuals](assets/projects/README.md)</sub>
