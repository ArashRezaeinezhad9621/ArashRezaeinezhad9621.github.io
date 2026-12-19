---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

**Robotics and Localisation Researcher**  
*Multi-Sensor Fusion · Visual-Inertial Odometry · SLAM*

I am a robotics researcher with an M.Sc. in Electronic Integrated Circuits (ranked 2nd in cohort) and a strong embedded-systems background. My work focuses on **visual-inertial odometry**, **SLAM**, and **multi-sensor fusion** (camera, IMU, wheel encoders, LiDAR, GPS).

I am the first author of one published journal paper and two manuscripts currently under review. I regularly benchmark real-time localisation pipelines (cuVSLAM, OKVIS2-X, ORB-SLAM3, RTAB-Map, VINS-Fusion, and others) on GPUs and NVIDIA Jetson platforms.

My research covers the full stack — from low-level sensor interfacing (SPI, I2C, USART) to ROS software in C++ and Python — with a strong focus on transferring systems from simulation to real robots.

### Selected Demonstrations

<style>
  .video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
    margin: 1.5em 0;
  }
  .video-item {
    display: flex;
    flex-direction: column;
  }
  .video-item h4 {
    margin: 0 0 8px 0;
    font-size: 1rem;
    line-height: 1.3;
  }
  .video-item p {
    margin: 0 0 10px 0;
    font-size: 0.9rem;
    line-height: 1.4;
  }
  .video-wrapper {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
    border-radius: 6px;
  }
  .video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
</style>

<div class="video-grid">

  <div class="video-item">
    <h4>Autonomous Disinfection Robot | Multi-Goal Mission</h4>
    <p>Robot explores the office, visits multiple goals, and returns to start using SLAM + ROS navigation stack.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/MgPIhyvqNBc" frameborder="0" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>CNN + RNN for 6-DoF Pose Estimation</h4>
    <p>End-to-end deep learning VIO (CNN + RNN) trained on a custom Gazebo tennis court dataset.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/dLFB3O0rpIU" frameborder="0" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>VL53L1X Sensors in Gazebo</h4>
    <p>Proximal ToF sensors detect table edges that low-mounted LiDAR misses, enabling proper obstacle avoidance.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/XFcRXFlvYjM" frameborder="0" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>Autonomous Disinfection Robot | SLAM + Obstacle Avoidance</h4>
    <p>Full ROS navigation stack with SLAM, path planning, and real-time obstacle avoidance (sim to real).</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/B02jFYfScdo" frameborder="0" allowfullscreen></iframe>
    </div>
  </div>

</div>

### Research Interests

- Visual-Inertial Odometry (VIO)
- SLAM (Visual, LiDAR, Multi-Sensor)
- Multi-Sensor Fusion & Sensor Calibration
- Learning-based Methods for Odometry and SLAM
- Sim-to-Real Transfer for Mobile Robots
- Embedded & Edge Deployment (Jetson, Luckfox, etc.)

### Education

**M.Sc. in Electronics**  
Iran University of Science and Technology (IUST), Tehran, Iran  
Sep 2019 – May 2022

- GPA: 3.56/4.0 (17.81/20) — Ranked **2nd** in cohort
- Thesis: *Vision and INS Sensor Fusion Based on AI*  
  Designed an end-to-end CNN/RNN visual-inertial odometry network for 6-DoF pose estimation. Built a custom Gazebo simulation, collected a new dataset, and evaluated the system with Absolute Trajectory Error (ATE).

**B.Sc. in Electrical Engineering (Electronics)**  
Ferdowsi University of Mashhad, Mashhad, Iran  
Sep 2014 – Feb 2019

- GPA: 3.03/4.0 (15.15/20)

### Current Positions

- **Robotics Engineer**, Autonomous Ground Robot Systems — Binafan, IUST (Apr 2026 – Present)
- **Research Assistant**, Computer Vision for Robotics — Intelligent GPS Receiver Research Laboratory, IUST (Sep 2025 – Present)
