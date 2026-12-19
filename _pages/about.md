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
  /* ===== Single videos (the first 3) ===== */
  .video-single {
    width: 85%;
    max-width: 860px;
    margin: 0 auto 2.8em;
  }
  .video-single .video-wrapper {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
    border-radius: 8px;
    box-shadow: 0 6px 20px rgba(0,0,0,0.12);
  }
  .video-single .video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: none;
  }

  /* ===== Video grids (4 videos) ===== */
  .video-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 28px 24px;
    margin: 2em 0 2.5em;
  }

  .video-item {
    display: flex;
    flex-direction: column;
    height: 100%;
  }

  .video-item h4 {
    margin: 0 0 6px 0;
    font-size: 1.05rem;
    line-height: 1.35;
  }

  .video-item p {
    margin: 0 0 14px 0;
    font-size: 0.92rem;
    line-height: 1.45;
    color: #444;
    flex-grow: 1;
  }

  .video-item .video-wrapper {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
    border-radius: 8px;
    box-shadow: 0 4px 14px rgba(0,0,0,0.10);
    margin-top: auto;
  }

  .video-item .video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: none;
  }

  /* Mobile */
  @media (max-width: 700px) {
    .video-grid {
      grid-template-columns: 1fr;
    }
    .video-single {
      width: 100%;
    }
  }
</style>

**RTK Ground Truth Evaluation of Handheld SLAM on Jetson Orin**

Handheld SLAM evaluation on Jetson Orin Nano using high-accuracy RTK GPS as ground truth. Trajectories with and without loop closure are compared against RTK, and Absolute Trajectory Error (ATE) is calculated.

<div class="video-single">
  <div class="video-wrapper">
    <iframe 
      src="https://www.youtube.com/embed/sQ2Ds7-5M2A" 
      title="RTK Ground Truth Evaluation"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
      allowfullscreen>
    </iframe>
  </div>
</div>

**Enhanced RTAB-Map for Challenging Indoor Environments**

Our improved RTAB-Map with Intel RealSense D435i handles low-texture surfaces, fast motion, and sudden lighting changes more robustly than the standard version in indoor environments.

<div class="video-single">
  <div class="video-wrapper">
    <iframe 
      src="https://www.youtube.com/embed/OAKWw2TJYkc" 
      title="Enhanced RTAB-Map"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
      allowfullscreen>
    </iframe>
  </div>
</div>

**Handheld D435i SLAM: Two-Storey Building with Robust Loop Closure**

Handheld SLAM with Intel RealSense D435i in a two-storey building. Handles stairs, dynamic people, fast motion, rapid rotations, lighting changes, low-texture surfaces, and long corridors, with strong loop closure.

<div class="video-single">
  <div class="video-wrapper">
    <iframe 
      src="https://www.youtube.com/embed/SHjywFZ9H-c" 
      title="Handheld D435i SLAM"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
      allowfullscreen>
    </iframe>
  </div>
</div>

---

**Additional Demonstrations**

<div class="video-grid">

  <div class="video-item">
    <h4>Autonomous Disinfection Robot | Multi-Goal Mission</h4>
    <p>Robot explores the office, visits multiple goals, and returns to start using SLAM + ROS navigation stack.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/MgPIhyvqNBc" title="Multi-Goal Mission" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>CNN + RNN for 6-DoF Pose Estimation</h4>
    <p>End-to-end deep learning VIO (CNN + RNN) trained on a custom Gazebo tennis court dataset.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/dLFB3O0rpIU" title="CNN + RNN VIO" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>VL53L1X Sensors in Gazebo</h4>
    <p>Proximal ToF sensors detect table edges that low-mounted LiDAR misses, enabling proper obstacle avoidance.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/XFcRXFlvYjM" title="VL53L1X Sensors" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>Autonomous Disinfection Robot | SLAM + Obstacle Avoidance</h4>
    <p>Full ROS navigation stack with SLAM, path planning, and real-time obstacle avoidance (sim to real).</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/B02jFYfScdo" title="SLAM + Obstacle Avoidance" allowfullscreen></iframe>
    </div>
  </div>

</div>

---

**More Recent Tests**

<div class="video-grid">

  <div class="video-item">
    <h4>Implementing GeoFlow-SLAM | One Door + Different Speeds</h4>
    <p>Testing GeoFlow-SLAM on a custom one-door dataset recorded at different speeds to evaluate tracking stability and robustness during fast motion.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/Yjke8rf04xU" title="GeoFlow-SLAM One Door Test" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>Testing NVIDIA cuVSLAM v4.5 (ROS 2 Jazzy)</h4>
    <p>cuVSLAM v4.5 on ROS 2 Jazzy using a custom one-room dataset with repeated square paths and turns at different speeds.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/hj_jnOUcWBg" title="cuVSLAM v4.5 Test" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>Custom Indoor SLAM with ORB-SLAM3 on ROS 2 Jazzy</h4>
    <p>ORB-SLAM3 running on ROS 2 Jazzy with Intel RealSense D435i on a custom two-room indoor dataset.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/AGztCg9usP4" title="ORB-SLAM3 on ROS 2 Jazzy" allowfullscreen></iframe>
    </div>
  </div>

  <div class="video-item">
    <h4>OKVIS2-X on Custom D435i Dataset</h4>
    <p>OKVIS2-X tested on a challenging two-storey building dataset with long corridors, fast motion, heavy blur, and loop closure.</p>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/wOsjwAYM-j0" title="OKVIS2-X Test" allowfullscreen></iframe>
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
