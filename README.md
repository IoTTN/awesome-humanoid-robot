<p align="center">
  <img src="https://raw.githubusercontent.com/IoTTN/awesome-humanoid-robot/main/assets/banner.png" alt="Awesome Humanoid Robot" width="800"/>
</p>

<h1 align="center">Awesome Humanoid Robot</h1>

<p align="center">
  <em>The most comprehensive curated list of humanoid robot resources — from open-source platforms to cutting-edge research.</em>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"/></a>
  <a href="http://creativecommons.org/publicdomain/zero/1.0/"><img src="https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg" alt="License: CC0"/></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"/></a>
  <a href="https://github.com/IoTTN/awesome-humanoid-robot/stargazers"><img src="https://img.shields.io/github/stars/IoTTN/awesome-humanoid-robot?style=social" alt="GitHub Stars"/></a>
  <a href="https://github.com/IoTTN/awesome-humanoid-robot/network/members"><img src="https://img.shields.io/github/forks/IoTTN/awesome-humanoid-robot?style=social" alt="GitHub Forks"/></a>
  <img src="https://img.shields.io/badge/resources-300%2B-blue" alt="Resources 300+"/>
  <img src="https://img.shields.io/badge/updated-2026-brightgreen" alt="Updated 2026"/>
</p>

<p align="center">
  <a href="#open-source-robot-platforms">Platforms</a> •
  <a href="#companies--commercial-products">Companies</a> •
  <a href="#simulation-environments">Simulation</a> •
  <a href="#reinforcement-learning--locomotion">RL & Locomotion</a> •
  <a href="#landmark-research-papers">Papers</a> •
  <a href="#roadmap">Roadmap</a> •
  <a href="#contributing">Contributing</a>
</p>

---

> **One-liner:** Everything you need to research, build, and deploy humanoid robots — papers, code, simulators, datasets, and more, all in one place.

---

## Demo

<p align="center">
  <img src="https://raw.githubusercontent.com/IoTTN/awesome-humanoid-robot/main/assets/demo.gif" alt="Humanoid robots demo — Boston Dynamics Atlas parkour, Unitree H1 walking, Figure 02 manipulation" width="700"/>
  <br/>
  <sub>Compilation of state-of-the-art humanoid robot demos (2024–2025)</sub>
</p>

> **Want to add your robot demo GIF?** Open a PR and add it to `assets/demo.gif` — we'll feature it here!

---

## Quick Start

**New to humanoid robotics?** Start here:

```text
1. Simulation  →  MuJoCo + Isaac Lab          (easiest way to experiment)
2. RL Training →  legged_gym + RSL_RL          (learn locomotion in minutes)
3. Hardware    →  Unitree G1 or Fourier GR-1   (most accessible open platforms)
4. Papers      →  See "Landmark Research Papers" section below
5. Community   →  ROS Discourse + Legged Robotics Discord
```

| Goal | Where to Start |
| ---- | -------------- |
| Learn robotics basics | [MIT 6.832 Underactuated Robotics](https://underactuated.csail.mit.edu/) |
| Run a humanoid in simulation | [Isaac Lab + Humanoid-Gym](https://github.com/roboterax/humanoid-gym) |
| Train a walking policy | [legged_gym (ETH)](https://github.com/leggedrobotics/legged_gym) |
| Manipulate objects | [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) |
| Read the key paper | [Learning to Walk in Minutes](https://arxiv.org/abs/2109.11978) |
| Buy a research robot | [Unitree G1](https://www.unitree.com/g1/) (~$16k) |

---

**[Contributions are welcome!](CONTRIBUTING.md)** Please read the contribution guidelines before submitting a pull request.

---

## Contents

- [Open-Source Robot Platforms](#open-source-robot-platforms)
- [Companies & Commercial Products](#companies--commercial-products)
- [Simulation Environments](#simulation-environments)
- [Software Frameworks & Libraries](#software-frameworks--libraries)
- [Whole-Body Control & Motion Planning](#whole-body-control--motion-planning)
- [Reinforcement Learning & Locomotion](#reinforcement-learning--locomotion)
- [Loco-Manipulation](#loco-manipulation)
- [Motion Capture & Retargeting](#motion-capture--retargeting)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Foundation Models for Robotics](#foundation-models-for-robotics)
- [Landmark Research Papers](#landmark-research-papers)
- [Research Labs & Groups](#research-labs--groups)
- [Courses & Books](#courses--books)
- [Talks & Videos](#talks--videos)
- [Conferences & Journals](#conferences--journals)
- [Communities & News](#communities--news)

---

## Open-Source Robot Platforms

Hardware platforms with open-source designs or SDKs.

### Full Humanoid

| Platform | Organization | DOF | Height | Notes |
|----------|-------------|-----|--------|-------|
| [iCub](https://icub.iit.it/) | IIT | 53 | 1.04 m | Fully open hardware & software |
| [ROBOTIS OP3](https://github.com/ROBOTIS-GIT/ROBOTIS-OP3) | ROBOTIS | 20 | 0.51 m | Research miniature humanoid |
| [THORMANG3](https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG3-MPC) | ROBOTIS | 29 | 1.37 m | Full-size open research platform |
| [Nao](https://www.aldebaran.com/en/nao) | SoftBank Robotics | 25 | 0.58 m | Widely used in RoboCup |
| [Pepper](https://www.aldebaran.com/en/pepper) | SoftBank Robotics | 20 | 1.21 m | Social & collaborative robot |
| [Unitree H1](https://github.com/unitreerobotics/unitree_sdk2) | Unitree Robotics | 19 | 1.8 m | Open SDK, real-time control |
| [Unitree G1](https://github.com/unitreerobotics/unitree_sdk2) | Unitree Robotics | 23-43 | 1.32 m | Dexterous hands, open SDK |
| [Booster T1](https://github.com/BoosterRobotics/booster_gym) | Booster Robotics | — | 1.3 m | Open training framework |
| [Fourier GR-1](https://github.com/FFTAI/fourier-grx) | Fourier Intelligence | 44 | 1.65 m | Open SDK & control stack |
| [Poppy Humanoid](https://github.com/poppy-project/poppy-humanoid) | Inria | 25 | 0.84 m | 3D-printable, fully open source |
| [HEBI Humanoid](https://docs.hebi.us/) | HEBI Robotics | — | — | Modular actuator-based |

### Lower Body / Bipedal

| Platform | Organization | Notes |
|----------|-------------|-------|
| [Cassie](https://github.com/osudrl/cassie-mujoco-sim) | Agility Robotics | Widely used bipedal research platform |
| [Digit](https://www.agilityrobotics.com/) | Agility Robotics | Full humanoid successor to Cassie |
| [MIT Mini Cheetah](https://github.com/mit-biomimetics/Cheetah-Software) | MIT | Quadruped, widely used locomotion testbed |

---

## Companies & Commercial Products

### Tier 1 — Full Deployment Scale

| Company | Robot | Key Feature | Status |
|---------|-------|-------------|--------|
| [Boston Dynamics](https://www.bostondynamics.com/atlas) | Atlas | Parkour, manipulation | Production R&D |
| [Tesla](https://www.tesla.com/we-robot) | Optimus Gen 2 | AI-native, mass production target | Pilot deployment |
| [Figure AI](https://www.figure.ai/) | Figure 02 | Dexterous manipulation, OpenAI partnership | Pilot (BMW) |
| [Agility Robotics](https://www.agilityrobotics.com/) | Digit | Logistics, AMZ Robotics partnership | Commercial |
| [1X Technologies](https://www.1x.tech/) | NEO / EVE | Learning from demonstration | Pilot |
| [Apptronik](https://apptronik.com/) | Apollo | NASA heritage, modular design | Pilot (Mercedes) |
| [Sanctuary AI](https://sanctuary.ai/) | Phoenix | Carbon dexterous hands, cognitive AI | Commercial |
| [Unitree Robotics](https://www.unitree.com/) | H1 / G1 | Affordable, open SDK | Commercial |

### Tier 2 — Emerging & Research-Stage

| Company | Robot | Country | Notes |
|---------|-------|---------|-------|
| [UBTECH Robotics](https://www.ubtrobot.com/) | Walker X | China | 41 DOF, AI-integrated |
| [Engineered Arts](https://www.engineeredarts.co.uk/) | Ameca | UK | Hyper-realistic facial expression |
| [Astribot](https://www.astribot.com/) | S1 | China | High-speed manipulation |
| [Zhiyuan Robot](https://www.agibot.com/) | A2 | China | Whole-body loco-manipulation |
| [Galaxy General Robot](https://www.galaxyrobot.cn/) | — | China | Stealth-stage general robot |
| [Kepler Robotics](https://kepler.team/) | Forerunner | China | Task-specific humanoid |
| [Mentee Robotics](https://www.menteebot.com/) | MenteeBot | Israel | Mobile manipulation |
| [Myomo](https://www.myomo.com/) | MyoPro | USA | Orthotic / medical exoskeleton |
| [Fourier Intelligence](https://www.fourierintelligence.com/) | GR-1 / GR-2 | China | Research & rehab focus |
| [PIBOT](https://pibot.org/) | — | South Korea | Cockpit-capable humanoid pilot |
| [PAL Robotics](https://pal-robotics.com/) | TALOS / TIAGo | Spain | Research & industrial |
| [HRP Series](https://unit.aist.go.jp/jrl-22022/) | HRP-5P | Japan (AIST) | Construction, collaboration |

---

## Simulation Environments

| Name | Backed By | Key Feature | Links |
|------|-----------|-------------|-------|
| [MuJoCo](https://mujoco.org/) | DeepMind | Fast, accurate contact physics | [GitHub](https://github.com/google-deepmind/mujoco) |
| [Isaac Lab](https://isaac-sim.github.io/IsaacLab/) | NVIDIA | GPU-accelerated, massive parallelism | [GitHub](https://github.com/isaac-sim/IsaacLab) |
| [Isaac Gym](https://developer.nvidia.com/isaac-gym) | NVIDIA | Predecessor to Isaac Lab, widely used | [Paper](https://arxiv.org/abs/2108.10470) |
| [Genesis](https://genesis-world.readthedocs.io/) | Genesis Team | Generative physics simulation | [GitHub](https://github.com/Genesis-Embodied-AI/Genesis) |
| [PyBullet](https://pybullet.org/) | Erwin Coumans | Python-friendly, easy prototyping | [GitHub](https://github.com/bulletphysics/bullet3) |
| [RaiSim](https://raisim.com/) | ETH/KAIST | Fast rigid-body simulation | [GitHub](https://github.com/raisimTech/raisimLib) |
| [Gazebo / Ignition](https://gazebosim.org/) | Open Robotics | ROS integration, large community | [GitHub](https://github.com/gazebosim/gz-sim) |
| [Webots](https://cyberbotics.com/) | Cyberbotics | Open-source, broad robot library | [GitHub](https://github.com/cyberbotics/webots) |
| [CoppeliaSim](https://www.coppeliarobotics.com/) | Coppelia | Cross-platform, API-rich | — |
| [DART](https://dartsim.github.io/) | Georgia Tech | Trajectory optimization support | [GitHub](https://github.com/dartsim/dart) |
| [Choreonoid](https://choreonoid.org/) | AIST | Motion choreography + physics | [GitHub](https://github.com/choreonoid/choreonoid) |
| [OpenSim](https://opensim.stanford.edu/) | Stanford | Musculoskeletal modeling | [GitHub](https://github.com/opensim-org/opensim-core) |

---

## Software Frameworks & Libraries

### Robotics Middleware

- [ROS 2](https://docs.ros.org/) — Robot Operating System 2; industry standard middleware. [GitHub](https://github.com/ros2/ros2)
- [micro-ROS](https://micro.ros.org/) — ROS 2 for microcontrollers. [GitHub](https://github.com/micro-ROS)
- [LCM](https://lcm-proj.github.io/) — Lightweight Communications and Marshalling; used in MIT Cheetah, Cassie.
- [YARP](https://yarp.it/) — Yet Another Robot Platform; used by iCub. [GitHub](https://github.com/robotology/yarp)
- [OpenRTM](https://openrtm.org/) — RT-Middleware standard in Japan.

### Kinematics & Dynamics

- [Pinocchio](https://github.com/stack-of-tasks/pinocchio) — Fast rigid-body dynamics library; gold standard for RL training pipelines.
- [RBDL](https://github.com/rbdl/rbdl) — Rigid Body Dynamics Library.
- [KDL](https://www.orocos.org/kdl.html) — Kinematics and Dynamics Library (Orocos).
- [Drake](https://drake.mit.edu/) — Model-based design & optimization; used by MIT, TRI. [GitHub](https://github.com/RobotLocomotion/drake)
- [eigenpy](https://github.com/stack-of-tasks/eigenpy) — Python bindings for Eigen and Pinocchio.

### Real-Time Control

- [ros2_control](https://github.com/ros-controls/ros2_control) — Hardware abstraction layer for ROS 2.
- [ODrive](https://github.com/odriverobotics/ODrive) — Open-source motor controller firmware.
- [SOEM](https://github.com/OpenEtherCATsociety/SOEM) — Simple Open EtherCAT Master; used in many humanoid actuators.
- [Moteus](https://github.com/mjbots/moteus) — High-performance brushless servo controller.
- [Legged SDK](https://github.com/unitreerobotics/unitree_legged_sdk) — Unitree low-level control SDK.

### Visualization & Debugging

- [Foxglove Studio](https://foxglove.dev/) — Modern robotics visualization & replay. [GitHub](https://github.com/foxglove/studio)
- [RViz2](https://github.com/ros2/rviz) — ROS 2 3D visualizer.
- [PlotJuggler](https://github.com/facontidavide/PlotJuggler) — Time-series data plotter for ROS/LCM.
- [Rerun](https://rerun.io/) — Multimodal data visualization SDK. [GitHub](https://github.com/rerun-io/rerun)
- [MeshCat](https://github.com/rdeits/meshcat-python) — Browser-based 3D visualizer.

---

## Whole-Body Control & Motion Planning

### Controllers

- [OCS2](https://github.com/leggedrobotics/ocs2) — Optimal Control for Switched Systems; ETH RSL's workhorse.
- [TSID](https://github.com/stack-of-tasks/tsid) — Task Space Inverse Dynamics; HQP-based WBC.
- [qpSWIFT](https://github.com/qpSWIFT/qpSWIFT) — Lightweight QP solver for embedded WBC.
- [pink](https://github.com/stephane-caron/pink) — Python Inverse Kinematics based on Pinocchio.
- [RBDL-casadi](https://github.com/adrn-cpp/rbdl-casadi) — RBDL with CasADi for trajectory optimization.
- [IHMC Open Robotics Software](https://github.com/ihmcrobotics/ihmc-open-robotics-software) — WBC stack powering Atlas & Valkyrie demos.
- [crocoddyl](https://github.com/loco-3d/crocoddyl) — Differential dynamic programming (DDP) library.

### Footstep & Gait Planning

- [LIPM Walking](https://github.com/stephane-caron/lipm_walking_controller) — Linear Inverted Pendulum Model walking controller.
- [Bipedal Locomotion Framework](https://github.com/ami-iit/bipedal-locomotion-framework) — IIT's comprehensive locomotion stack for iCub & ergoCub.
- [OpenWBC](https://github.com/bernhardpg/planning-through-contact) — Planning through contact for manipulation.

---

## Reinforcement Learning & Locomotion

### Landmark Projects

- [legged_gym](https://github.com/leggedrobotics/legged_gym) — ETH RSL's Isaac Gym environment; basis of many locomotion policies.
- [Humanoid-Gym](https://github.com/roboterax/humanoid-gym) — RobotEra's humanoid RL training framework.
- [HumanoidBench](https://github.com/carlosferrazza/humanoid-bench) — Benchmark suite for whole-body humanoid tasks.
- [walk-these-ways](https://github.com/Improbable-AI/walk-these-ways) — MIT's command-conditioned locomotion controller.
- [rl_games](https://github.com/Denys88/rl_games) — High-performance RL framework; widely used with Isaac Gym.
- [RSL_RL](https://github.com/leggedrobotics/rsl_rl) — ETH RSL's lean PPO implementation for legged robots.
- [locomotion_simulation](https://github.com/google-deepmind/dm_control/tree/main/dm_control/locomotion) — DeepMind locomotion tasks in dm_control.

### Key Algorithms & Methods

- [Learning to Walk in Minutes](https://github.com/leggedrobotics/legged_gym) — Rudin et al., 2021. Massively parallel RL for legged locomotion.
- [AMP](https://github.com/xbpeng/DeepMimic) — Adversarial Motion Priors for physics-based character animation.
- [PHC](https://github.com/ZhengyiLuo/PHC) — Perpetual Humanoid Controller; kinematic motion tracking.
- [ASAP](https://github.com/LeCAR-Lab/ASAP) — Sim-to-real humanoid locomotion with adaptation.
- [HOVER](https://github.com/NVlabs/HOVER) — Versatile humanoid whole-body controller (NVIDIA).
- [ExBody2](https://github.com/exbody2/exbody2) — Expressive whole-body control.
- [OmniH2O](https://github.com/LeCAR-Lab/OmniH2O) — Universal dexterous humanoid whole-body control.
- [CLoSD](https://github.com/GuyTevet/CLoSD) — Closing the loop between motion diffusion and full-body control.
- [Humanoid Locomotion as Next Token Prediction](https://github.com/nicklashansen/tdmpc2) — TD-MPC2 applied to humanoid.

### Training Infrastructure

- [Isaac Lab](https://github.com/isaac-sim/IsaacLab) — NVIDIA's next-gen massively parallel sim for robot learning.
- [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) — Generative simulation platform.
- [skrl](https://github.com/Toni-SM/skrl) — Modular RL library designed for robotics with Isaac Lab integration.
- [stable-baselines3](https://github.com/DLR-RM/stable-baselines3) — Reliable RL baseline implementations.

---

## Loco-Manipulation

Resources focused on combining locomotion with manipulation.

- [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) — Stanford's whole-body teleoperation & imitation learning system.
- [ALOHA](https://github.com/tonyzhaozh/aloha) — A Low-cost Open-source Hardware System for Bimanual Teleoperation.
- [ACT](https://github.com/tonyzhaozh/act) — Action Chunking with Transformers; imitation learning for fine manipulation.
- [RoboHive](https://github.com/vikashplus/robohive) — Unified framework for robot learning.
- [GELLO](https://github.com/wuphilipp/gello) — Low-cost teleoperation hardware for robot arms.
- [Dex-Net](https://github.com/BerkeleyAutomation/dex-net) — Berkeley's grasp planning dataset and toolkit.
- [AnyGrasp](https://github.com/graspnet/anygrasp_sdk) — Efficient and robust grasp detection.
- [OmniObject3D](https://omniobject3d.github.io/) — Large-scale 3D object dataset for embodied AI.

---

## Motion Capture & Retargeting

Converting human motion to robot motion.

- [SMPL](https://smpl.is.tue.mpg.de/) — Skinned Multi-Person Linear Model; standard body model.
- [SMPL-X](https://smpl-x.is.tue.mpg.de/) — Extended SMPL with hands & face.
- [AMASS](https://amass.is.tue.mpg.de/) — Archive of Motion Capture as Surface Shapes; 40+ hours of MoCap.
- [HumanML3D](https://github.com/EricGuo5513/HumanML3D) — Text-motion paired dataset.
- [MotionBert](https://github.com/Walter0807/MotionBERT) — Human motion representation learning.
- [PhysHOI](https://github.com/wyhuai/PhysHOI) — Physics-based human-object interaction imitation.
- [UHC](https://github.com/ZhengyiLuo/UniversalHumanoidControl) — Universal Humanoid Control via motion imitation.
- [MaskedMimic](https://research.nvidia.com/labs/toronto-ai/maskedmimic/) — Unified physics-based character control from masked motion.
- [Adam](https://github.com/robot-learning-freiburg/ADAM) — Automatic Differentiation for rigid body dynamics with MoCap retargeting.
- [OptiTrack](https://www.optitrack.com/) — Industry-standard passive marker MoCap system.
- [Vicon](https://www.vicon.com/) — Professional MoCap used in most robotics labs.

---

## Datasets & Benchmarks

### Motion & Pose

| Dataset | Size | Modality | Link |
|---------|------|----------|------|
| AMASS | 40+ hrs | MoCap (SMPL) | [Link](https://amass.is.tue.mpg.de/) |
| CMU MoCap | 2,500+ trials | MoCap | [Link](http://mocap.cs.cmu.edu/) |
| HumanML3D | 14,616 motions | Text + Motion | [GitHub](https://github.com/EricGuo5513/HumanML3D) |
| NTU RGB+D 120 | 114,480 clips | RGB-D + Skeleton | [Link](https://rose1.ntu.edu.sg/dataset/actionRecognition/) |
| Human3.6M | 3.6M frames | Video + 3D pose | [Link](http://vision.imar.ro/human3.6m/) |
| BABEL | 43 hrs | MoCap + Labels | [Link](https://babel.is.tue.mpg.de/) |

### Robot Learning & Manipulation

| Dataset | Type | Link |
|---------|------|-------|
| Open X-Embodiment | 1M+ robot trajectories, 22 robots | [GitHub](https://github.com/google-deepmind/open_x_embodiment) |
| RoboSet | Multi-task manipulation | [Link](https://robopen.github.io/) |
| DROID | In-the-wild robot manipulation | [Link](https://droid-dataset.github.io/) |
| BridgeData V2 | Low-cost robot manipulation | [GitHub](https://github.com/rail-berkeley/bridge_data_v2) |
| RT-2 Dataset | Vision-language-action | [Link](https://robotics-transformer2.github.io/) |

### Benchmarks

- [HumanoidBench](https://github.com/carlosferrazza/humanoid-bench) — Whole-body humanoid task suite in MuJoCo.
- [BEHAVIOR-1K](https://behavior.stanford.edu/) — 1,000 everyday household activities.
- [RLBench](https://github.com/stepjam/RLBench) — 100 manipulation tasks benchmark.
- [MetaWorld](https://meta-world.github.io/) — 50 manipulation tasks for meta/multi-task RL.

---

## Foundation Models for Robotics

### Vision-Language-Action (VLA)

- [RT-2](https://robotics-transformer2.github.io/) — Google DeepMind; VLM directly outputs robot actions.
- [Octo](https://github.com/octo-models/octo) — Open-source generalist robot policy.
- [OpenVLA](https://github.com/openvla/openvla) — Open-source VLA based on LLaVA.
- [π0 (pi-zero)](https://www.physicalintelligence.company/blog/pi0) — Physical Intelligence; flow-matching policy.
- [UniPi](https://github.com/flow-diffusion/UniPi) — Planning with Video Diffusion Models.
- [GR00T](https://developer.nvidia.com/isaac/groot) — NVIDIA's foundation model for humanoid robots.
- [GROOT N1](https://github.com/NVlabs/GROOT) — NVIDIA generalist robot policy.

### Large Language Models for Robotics

- [SayCan](https://say-can.github.io/) — Grounding LLMs in robotic affordances (Google).
- [Code as Policies](https://code-as-policies.github.io/) — Using LLMs to generate robot code.
- [ProgPrompt](https://github.com/NVlabs/progprompt-vh) — Programmatic prompting for robot task planning.
- [ChatGPT for Robotics](https://github.com/microsoft/PromptCraft-Robotics) — Microsoft's prompting guide for robotics.

---

## Landmark Research Papers

### Locomotion

| Paper | Venue | Year | Link |
|-------|-------|------|------|
| Learning to Walk in Minutes Using Massively Parallel Deep RL | CoRL | 2021 | [arXiv](https://arxiv.org/abs/2109.11978) |
| Robust Recovery Motion Control for Quadrupedal Robots | ICRA | 2022 | [arXiv](https://arxiv.org/abs/2208.09225) |
| Expressive Whole-Body Control for Humanoid Robots | RSS | 2024 | [arXiv](https://arxiv.org/abs/2402.16796) |
| HOVER: Versatile Neural Whole-Body Controller | CoRL | 2024 | [arXiv](https://arxiv.org/abs/2410.21229) |
| Humanoid Locomotion as Next Token Prediction | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2402.19469) |
| OmniH2O: Universal Dexterous Human-to-Humanoid WBC | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2406.08858) |
| ASAP: Adaptive Skill-and-Alignment Planner | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2401.12024) |
| Berkeley Humanoid: A Research Platform | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2407.21781) |

### Manipulation & Whole-Body

| Paper | Venue | Year | Link |
|-------|-------|------|------|
| Mobile ALOHA: Learning Bimanual Mobile Manipulation | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2401.02117) |
| Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware | RSS | 2023 | [arXiv](https://arxiv.org/abs/2304.13705) |
| UMI on Legs: Making Manipulation Policies Mobile | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2407.14294) |
| HumanPlus: Humanoid Shadowing and Imitation | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2406.10454) |
| OKAMI: Teaching Humanoid Robots Long-Horizon Tasks | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2410.11190) |

### Foundation & Generalist Models

| Paper | Venue | Year | Link |
|-------|-------|------|------|
| RT-2: Vision-Language-Action Models | CoRL | 2023 | [arXiv](https://arxiv.org/abs/2307.15818) |
| Open X-Embodiment | ICRA | 2024 | [arXiv](https://arxiv.org/abs/2310.08864) |
| Octo: An Open-Source Generalist Robot Policy | RSS | 2024 | [arXiv](https://arxiv.org/abs/2405.12213) |
| π0: A Vision-Language-Action Flow Model | arXiv | 2024 | [arXiv](https://arxiv.org/abs/2410.24164) |
| UniSim: Learning Interactive Real-World Simulators | ICLR | 2024 | [arXiv](https://arxiv.org/abs/2310.06114) |

### Sim-to-Real

| Paper | Venue | Year | Link |
|-------|-------|------|------|
| Sim-to-Real Transfer of Robotic Control with Dynamics Randomization | ICRA | 2018 | [arXiv](https://arxiv.org/abs/1710.06537) |
| RMA: Rapid Motor Adaptation for Legged Robots | RSS | 2021 | [arXiv](https://arxiv.org/abs/2107.04779) |
| Walk These Ways: Tuning Robot Walking for Generalization | CoRL | 2022 | [arXiv](https://arxiv.org/abs/2212.03238) |
| DreamWaq: Learning Robust Quadrupedal Locomotion | ICRA | 2023 | [arXiv](https://arxiv.org/abs/2301.03272) |

---

## Research Labs & Groups

| Lab | Institution | Country | Focus |
|-----|------------|---------|-------|
| [Robotic Systems Lab (RSL)](https://rsl.ethz.ch/) | ETH Zurich | Switzerland | Legged locomotion, RL |
| [Biomimetic Robotics Lab](https://biomimetics.mit.edu/) | MIT | USA | Cheetah, Atlas, hardware design |
| [RAIL](https://rail.eecs.berkeley.edu/) | UC Berkeley | USA | Robot learning, manipulation |
| [BAIR](https://bair.berkeley.edu/) | UC Berkeley | USA | Broad AI & robotics research |
| [Humanoid Robotics Group](https://www.cs.cmu.edu/~humanoids/) | CMU | USA | Biped dynamics, planning |
| [IHMC Robotics](https://www.ihmc.us/) | IHMC | USA | Atlas, Valkyrie control |
| [Dynamic Robot Systems](https://ori.ox.ac.uk/) | Oxford | UK | Legged robots in field |
| [Computational Robotics Lab](https://crl.ethz.ch/) | ETH Zurich | Switzerland | Motion synthesis, control |
| [JRL](https://unit.aist.go.jp/jrl-22022/) | AIST | Japan | HRP series, manipulation |
| [Humanoid Research](https://www.iit.it/research/lines/humanoid-sensing-perception) | IIT | Italy | iCub, ergoCub |
| [CLVR Lab](https://clvrai.com/) | USC | USA | Robot learning |
| [LeCAR Lab](https://lecar-lab.github.io/) | CMU | USA | Loco-manipulation |
| [Improbable AI](https://groups.csail.mit.edu/robotics-center/) | MIT CSAIL | USA | Agile locomotion |
| [Toyota Research Institute](https://www.tri.global/) | TRI | USA | Large behavior models |
| [DeepMind Robotics](https://www.deepmind.com/research/highlighted-research/robotics) | Google DeepMind | UK/USA | RL, simulation, foundation models |

---

## Courses & Books

### Online Courses

- [Modern Robotics](https://modernrobotics.northwestern.edu/) — Northwestern University; covers kinematics, dynamics, motion planning. [Coursera](https://www.coursera.org/specializations/modernrobotics)
- [Robotics Specialization](https://www.coursera.org/specializations/robotics) — University of Pennsylvania; Penn Engineering on Coursera.
- [Deep RL Bootcamp](https://sites.google.com/view/deep-rl-bootcamp/) — Berkeley; covers policy gradient, model-based RL.
- [CS287 Advanced Robotics](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa19/) — Pieter Abbeel's graduate robotics course at Berkeley.
- [MIT 6.832 Underactuated Robotics](https://underactuated.csail.mit.edu/) — Tedrake's canonical course on legged and underactuated systems. [YouTube](https://www.youtube.com/playlist?list=PLkx8KyIQkMfX1WpzjxzhRkEN5o4M4p4pU)
- [Humanoid Robotics](https://ocw.mit.edu/courses/6-832-underactuated-robotics-spring-2022/) — MIT OpenCourseWare.
- [Robot Academy](https://robotacademy.net.au/) — Peter Corke's free robotics video course.
- [Humanoid Comic](https://humanoidcomic.com/) — Free comic series teaching humanoid locomotion, dexterous hands and foundation models.
- [Humanoids.Training](https://humanoids.training/) — Humanoid crew training guides, robot manuals and courses for operators and technicians.

### Books

- **Modern Robotics** — Lynch & Park (2017). Free PDF available. [Web](https://modernrobotics.org/)
- **Probabilistic Robotics** — Thrun, Burgard & Fox (2005). Foundational text on state estimation.
- **Robotics: Modelling, Planning and Control** — Siciliano et al. (2009). Comprehensive reference.
- **A Mathematical Introduction to Robotic Manipulation** — Murray, Li & Sastry (1994). Free PDF. [PDF](http://www.cds.caltech.edu/~murray/mlswiki/)
- **Underactuated Robotics** — Russ Tedrake. Free online textbook. [Web](https://underactuated.csail.mit.edu/)
- **Deep Reinforcement Learning** — Pieter Abbeel et al. Algorithms and applications.
- **Springer Handbook of Robotics** — Siciliano & Khatib (2016). Encyclopedia-style reference.

---

## Talks & Videos

### Keynotes & Lectures

- [Marc Raibert — History of Boston Dynamics](https://www.youtube.com/watch?v=AO4In7d6X-c) — DARPA, 2013.
- [Russ Tedrake — Underactuated Robotics Lectures](https://www.youtube.com/playlist?list=PLkx8KyIQkMfX1WpzjxzhRkEN5o4M4p4pU) — MIT 6.832.
- [Pieter Abbeel — Deep Learning for Robotics](https://www.youtube.com/watch?v=TyOooJC_bLY) — NIPS 2017.
- [Sergey Levine — Offline RL](https://www.youtube.com/watch?v=k08N5a0gI0Y) — NeurIPS 2020 tutorial.
- [Chelsea Finn — Meta-Learning](https://www.youtube.com/watch?v=0rZtSwNOTQo) — ICML 2019.
- [Ilya Sutskever — Sequence to Sequence Learning](https://www.youtube.com/watch?v=rTawFwUvnLE) — Google Brain talk.

### Demo Highlights

- [Atlas | Partners in Parkour](https://www.youtube.com/watch?v=tF4DML7FIWk) — Boston Dynamics, 2023.
- [Figure 02 + OpenAI Demo](https://www.youtube.com/watch?v=Sq1QZB5baNw) — Figure AI, 2024.
- [Tesla Optimus Gen 2](https://www.youtube.com/watch?v=cpraXaw7dyc) — Tesla AI Day 2023.
- [1X Technologies NEO Beta](https://www.youtube.com/watch?v=bUrLuUxv9gI) — 1X Technologies, 2024.
- [Unitree H1 Backflip](https://www.youtube.com/watch?v=b8Gd4M3TpbA) — Unitree, 2024.

### Podcasts & Interviews

- [Lex Fridman × Marc Raibert](https://www.youtube.com/watch?v=_sBBaNYex3E) — Boston Dynamics deep dive.
- [Lex Fridman × Pieter Abbeel](https://www.youtube.com/watch?v=l-mYLq6eZPY) — Robot learning.
- [The Robot Brains Podcast](https://www.therobotbrains.ai/) — Weekly podcast on robot intelligence.
- [My Climate Journey: Robots](https://www.mcjcollective.com/) — Robotics for climate applications.

---

## Conferences & Journals

### Top Conferences

| Acronym | Full Name | Frequency |
|---------|-----------|-----------|
| ICRA | IEEE International Conference on Robotics and Automation | Annual |
| IROS | IEEE/RSJ International Conference on Intelligent Robots and Systems | Annual |
| RSS | Robotics: Science and Systems | Annual |
| CoRL | Conference on Robot Learning | Annual |
| HRI | ACM/IEEE International Conference on Human-Robot Interaction | Annual |
| Humanoids | IEEE-RAS International Conference on Humanoid Robots | Annual |
| NeurIPS | Conference on Neural Information Processing Systems | Annual |
| ICML | International Conference on Machine Learning | Annual |
| ICLR | International Conference on Learning Representations | Annual |

### Journals

- [IEEE Transactions on Robotics (T-RO)](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=8860) — Premier robotics journal.
- [International Journal of Robotics Research (IJRR)](https://journals.sagepub.com/home/ijr) — SAGE; broad robotics coverage.
- [Robotics and Autonomous Systems](https://www.sciencedirect.com/journal/robotics-and-autonomous-systems) — Elsevier.
- [IEEE Robotics and Automation Letters (RA-L)](https://www.ieee-ras.org/publications/ra-l) — Fast-track letter venue.
- [Science Robotics](https://www.science.org/journal/scirobotics) — High-impact broad audience.

---

## Communities & News

### Online Communities

- [r/robotics](https://www.reddit.com/r/robotics/) — Reddit community for general robotics.
- [r/MachineLearning](https://www.reddit.com/r/MachineLearning/) — ML research discussion.
- [ROS Discourse](https://discourse.ros.org/) — Official ROS community forum.
- [Robotics Stack Exchange](https://robotics.stackexchange.com/) — Q&A for robotics engineers.
- [Legged Robotics Discord](https://discord.gg/legged-robotics) — Community for legged robot enthusiasts.

### Newsletters & Blogs

- [The Robot Report](https://www.therobotreport.com/) — Industry news and analysis.
- [IEEE Spectrum Robotics](https://spectrum.ieee.org/robotics) — Research and industry coverage.
- [Robohub](https://robohub.org/) — Academic robotics news.
- [Last Week in AI](https://lastweekin.ai/) — Weekly AI & robotics digest.
- [Hugging Face Robotics Blog](https://huggingface.co/blog?tag=robotics) — Open-source robot model releases.

### Social Media & Key Accounts

- [@BostonDynamics](https://twitter.com/BostonDynamics) — Demo videos and announcements.
- [@RussTedrake](https://twitter.com/RussTedrake) — MIT robotics professor, underactuated robotics.
- [@pabbeel](https://twitter.com/pabbeel) — Pieter Abbeel, UC Berkeley / Covariant.
- [@svlevine](https://twitter.com/svlevine) — Sergey Levine, robot learning research.
- [@hausman_k](https://twitter.com/hausman_k) — Karol Hausman, Google DeepMind robotics.

---

## Roadmap

This list is actively maintained. Here's what's planned:

### In Progress

- [ ] **Teleoperation & Data Collection** — dedicated section for hardware teleoperation systems (AlohaS, UMI, GELLO, SpaceMouse setups)
- [ ] **Actuator & Hardware Design** — quasi-direct-drive motors, series elastic actuators, hydraulic systems used in humanoids
- [ ] **Perception for Humanoids** — depth cameras, IMU fusion, tactile sensing, egocentric vision stacks

### Planned

- [ ] **Chinese Ecosystem Deep-Dive** — comprehensive coverage of the rapidly growing Chinese humanoid industry (Zhiyuan, Astribot, AgiBot, Kepler, Booster, Galaxy, etc.)
- [ ] **Legged Robot Competitions** — DARPA Robotics Challenge, RoboCup Humanoid, NIST ARIAC
- [ ] **Safety & Human-Robot Interaction** — collision avoidance, force limiting, cobot standards (ISO/TS 15066)
- [ ] **Exoskeletons & Wearables** — assistive and augmentation exoskeletons (ReWalk, Ekso, SuitX)
- [ ] **Neuromorphic & Embedded Control** — edge AI chips for onboard inference (Jetson, Qualcomm RB5, custom ASICs)
- [ ] **Multi-Robot Coordination** — swarm control, cooperative lifting, shared autonomy

### Long-Term

- [ ] Multilingual translations (Chinese, Japanese, Korean) given significant research in Asia
- [ ] Interactive web version with filtering by category, license, and recency
- [ ] Monthly "Pulse" digest — new papers, releases, and funding rounds

---

> **Have a suggestion?** [Open an issue](https://github.com/IoTTN/awesome-humanoid-robot/issues/new) with the label `roadmap` — community votes shape what gets added next.

---

## Contributing

Contributions are very welcome! Please follow the guidelines in [CONTRIBUTING.md](CONTRIBUTING.md).

- Make sure the resource you're adding is high quality and relevant to humanoid robotics.
- Add new items to the end of the appropriate section.
- Use the format: `[Name](link) — Short description.`
- Check your spelling and grammar.
- Submit a pull request!

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [IoTTN](https://github.com/IoTTN) has waived all copyright and related or neighboring rights to this work.

---

<p align="center">
  <sub>If this list helped you, please give it a ⭐ — it helps others discover it!</sub>
</p>
