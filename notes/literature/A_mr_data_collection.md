# A. MR / AR / VR headsets for robot data collection, teleoperation, robot-free demonstrations and in-headset correction

Search date: 2026-12-15. Every entry below was checked against a real page (arXiv abs page fetched unless noted).
Venues are given only where the fetched page states them; otherwise the entry is cited as an arXiv preprint (several
of these appeared later at RSS / CoRL / ICRA, but that was not verified here, so check before camera-ready).

Groups: (1) in-headset / in-situ correction of a running policy (closest), (2) AR/XR robot-free demonstration capture,
(3) headset teleoperation for data collection, (4) egocentric headset / glasses human data, (5) non-headset data
collection baselines, (6) interactive imitation learning background, (7) AR for robot intent and plan feedback,
(8) AR interfaces for collecting labelled vision data.

---

## 1. Correcting a running model from a headset / AR view (closest group)

```bibtex
@article{fang2026arise,
  title   = {ARISE: Augmented-Reality Intervention with Action Preview and Spatial Editing for Robot Policy Adaptation},
  author  = {Fang, Yuan and Xue, Han and Lu, Cewu and Wen, Chuan},
  journal = {arXiv preprint arXiv:2612.00146},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.00146}
}
```
Verified: arXiv abs page and HTML full text fetched (submitted 30 Nov 2026; Meta Quest 3 stated in the text).
Summary: After each inference, a diffusion policy's next 16-waypoint action chunk is shown as a trajectory in AR on a
Meta Quest 3; the operator pauses and drags future waypoints (pose, gripper width) before execution. Original/edited
chunk pairs are stored and used to fine-tune the policy or train a residual; mean success rose from 10.6% to 91.9%
within two update rounds on three real tasks.
Relation: **Closest competitor** (same headset, same "preview the model's output in AR, edit it, record the edit as
training data" loop). Differs: low-level robot action chunks of a diffusion policy, a robot executes; no VLM, no
language plan, no pointing/segmentation, no human acting as the executor.

```bibtex
@article{fang2026robopocket,
  title   = {RoboPocket: Improve Robot Policies Instantly with Your Phone},
  author  = {Fang, Junjie and Chen, Wendi and Xue, Han and Zhou, Fangyuan and Le, Tian and Wang, Yi and Zhang, Yuting and Lv, Jun and Wen, Chuan and Lu, Cewu},
  journal = {arXiv preprint arXiv:2603.05504},
  note    = {Accepted to CoRL 2026},
  year    = {2026},
  url     = {https://arxiv.org/abs/2603.05504}
}
```
Verified: arXiv abs page fetched (v1 5 Mar 2026, v3 19 Oct 2026, "Accepted to CoRL 2026").
Summary: A smartphone shows a cloud-hosted policy's predicted trajectory in AR while the user holds a handheld
gripper, without a robot; users follow it when right and record a corrective demonstration when it is wrong, and an
asynchronous fine-tuning loop folds corrections in within minutes (up to 2x sample efficiency vs. offline scaling).
Relation: **Closest competitor** (robot-free, the model's prediction is shown in AR, a human acts and corrects, the
corrections are training data: "DAgger with a human executor"). Differs: phone not headset; low-level gripper
trajectories, not a VLM's subtask plan + affordance point; no language goal.

```bibtex
@article{xu2026steerumi,
  title   = {SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices},
  author  = {Xu, Jiafeng and Li, Qi and Chai, Xinke and Guo, Xiurui and Li, Xiaoqi and Cheng, Xuanming and Li, Xiang and He, Shaowen and Niu, Hongfei and Chen, Bingye and Zhang, Songpeng and Yang, Yifan and Zhu, Qian and Cheng, Ran and Dong, Hao},
  journal = {arXiv preprint arXiv:2611.35507},
  year    = {2026},
  url     = {https://arxiv.org/abs/2611.35507}
}
```
Verified: arXiv abs page fetched (v1 26 Nov 2026, v2 8 Dec 2026). The abstract says "augmented reality guidance";
a search snippet said the predicted trajectories are shown on a PICO 4 headset, not confirmed on the abs page.
Summary: Cloud-edge framework in which distributed handheld UMI devices collect policy-guided post-training data
without robots; human-policy disagreement flags failure regions and AR guidance elicits locally compatible corrective
demonstrations that feed DAgger-style aggregation (28.6% relative task-progress gain over plain UMI collection).
Relation: **Closest competitor** (robot-free, on-policy, human corrects a running policy, DAgger-style). Differs:
low-level visuomotor policy; corrections are new demonstrations, not edits of a plan / point.

```bibtex
@article{zurbrugg2026vrdagger,
  title   = {VR-DAgger: Immersive VR for Dexterous Data Collection and Uncertainty-Guided On-Policy Correction},
  author  = {Zurbr{\"u}gg, Ren{\'e} and Portela, Tifanny and Bhardwaj, Arjun and Vijayan, Aravind Elanjimattathil and Wilder-Smith, Maximum and Hutter, Marco},
  journal = {arXiv preprint arXiv:2605.27114},
  year    = {2026},
  url     = {https://arxiv.org/abs/2605.27114}
}
```
Verified: arXiv abs page fetched (v1 26 May 2026).
Summary: Immersive VR app for dexterous teleoperation and demonstration collection; MC-dropout uncertainty over Isaac
Lab rollouts of a diffusion policy selects failure snippets that the operator reviews and corrects in VR (+23 pp over
BC, ~40% less time per sample than reviewing full rollouts).
Relation: Support / contrast (headset-based DAgger corrections, ETH; uncertainty-selected review is a possible
extension for us). Differs: simulation, low-level dexterous actions, VR not passthrough MR.

```bibtex
@article{li2026handitl,
  title   = {Hand-in-the-Loop: Improving VLA Policies for Dexterous Manipulation via Seamless Hand-Arm Intervention},
  author  = {Li, Zhuohang and Huang, Liqun and Xu, Wei and Zhu, Zhengming and Lin, Nie and Ma, Xiao and Sheng, Xinjun and Wen, Ruoshi},
  journal = {arXiv preprint arXiv:2605.15157},
  year    = {2026},
  url     = {https://arxiv.org/abs/2605.15157}
}
```
Verified: arXiv abs page fetched (v1 14 May 2026). A search snippet said the interface uses a Meta Quest headset for
tracking plus gloves and foot pedals; the abs page itself does not name the hardware.
Summary: Human-in-the-loop intervention for a bimanual dexterous VLA that blends the person's corrective input with
the policy to avoid abrupt hand reconfiguration at takeover; policies trained on its correction data beat those
trained on standard teleop data by 19% on average.
Relation: Background for our **future-work** VLA extension (teleoperation takeover when the VLA is wrong). Contrast:
low-level takeover, no plan/point display.

```bibtex
@inproceedings{wozniak2023whatyousee,
  title     = {What You See Is (not) What You Get: A {VR} Framework for Correcting Robot Errors},
  author    = {Wozniak, Maciej K. and Stower, Rebecca and Jensfelt, Patric and Pereira, Andre},
  booktitle = {Companion of the 2023 ACM/IEEE International Conference on Human-Robot Interaction (HRI '23)},
  year      = {2023},
  doi       = {10.1145/3568294.3580081},
  url       = {https://arxiv.org/abs/2301.04919}
}
```
Verified: arXiv abs page fetched (venue and DOI listed there).
Summary: VR framework in which users catch a robot's perception and planning errors (missed objects, unsafe paths),
fix them, adjust planned trajectories and deploy the fixed behaviour on the real robot; a user study is outlined.
Relation: Support (headset correction of a robot's perception/plan); contrast: corrections are not used as training data.

---

## 2. AR / XR robot-free demonstration capture

```bibtex
@article{chen2024arcap,
  title   = {ARCap: Collecting High-quality Human Demonstrations for Robot Learning with Augmented Reality Feedback},
  author  = {Chen, Sirui and Wang, Chen and Nguyen, Kaden and Fei-Fei, Li and Liu, C. Karen},
  journal = {arXiv preprint arXiv:2410.08464},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.08464}
}
```
Verified: arXiv abs page fetched (comment: "submitted to ICRA 2025").
Summary: Portable robot-free collection system that gives AR visual feedback (virtual robot) and haptic warnings so
that even novices record demonstrations that respect robot kinematics and avoid collisions.
Relation: Background / contrast (AR feedback improves demonstration quality, but the feedback is a virtual robot
following the human, not a model's prediction to correct).

```bibtex
@article{duan2023ar2d2,
  title   = {AR2-D2: Training a Robot Without a Robot},
  author  = {Duan, Jiafei and Wang, Yi Ru and Shridhar, Mohit and Fox, Dieter and Krishna, Ranjay},
  journal = {arXiv preprint arXiv:2306.13818},
  year    = {2023},
  url     = {https://arxiv.org/abs/2306.13818}
}
```
Verified: arXiv abs page fetched (project site ar2d2.site).
Summary: iOS AR app in which people manipulate objects while a virtual robot is projected, producing demonstrations
for behaviour cloning that perform comparably to real-robot demonstrations.
Relation: Background (robot-free AR collection; phone, no model in the loop).

```bibtex
@article{nechyporenko2024armada,
  title   = {ARMADA: Augmented Reality for Robot Manipulation and Robot-Free Data Acquisition},
  author  = {Nechyporenko, Nataliya and Hoque, Ryan and Webb, Christopher and Sivapurapu, Mouli and Zhang, Jian},
  journal = {arXiv preprint arXiv:2412.10631},
  year    = {2024},
  url     = {https://arxiv.org/abs/2412.10631}
}
```
Verified: arXiv abs page fetched.
Summary: Apple Vision Pro shows a virtual robot driven by the user's bare hands in real time, so people collect
robot-free demonstrations; live robot feedback strongly improves data quality.
Relation: Background / contrast (headset, passthrough, robot-free; no learned model predicting anything to the user).

```bibtex
@article{walia2025armimic,
  title   = {ARMimic: Learning Robotic Manipulation from Passive Human Demonstrations in Augmented Reality},
  author  = {Walia, Rohan and Wang, Yusheng and R{\"o}mer, Ralf and Nishio, Masahiro and Schoellig, Angela P. and Ota, Jun},
  journal = {arXiv preprint arXiv:2509.22914},
  year    = {2025},
  url     = {https://arxiv.org/abs/2509.22914}
}
```
Verified: arXiv abs page fetched (6 authors listed; the PDF link text says "and 15 other authors", inconsistent, so
re-check the author list in the PDF before citing).
Summary: Robot-free collection with a consumer XR headset's hand tracking, a virtual robot overlay and a fixed
workplace camera; halves demonstration time vs. teleoperation and beats ACT trained on teleop data on bowl stacking.
Relation: Background (headset, robot-free).

```bibtex
@article{yang2024arcade,
  title   = {ARCADE: Scalable Demonstration Collection and Generation via Augmented Reality for Imitation Learning},
  author  = {Yang, Yue and Ikeda, Bryce and Bertasius, Gedas and Szafir, Daniel},
  journal = {arXiv preprint arXiv:2410.15994},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.15994}
}
```
Verified: arXiv abs page fetched.
Summary: A user records one demonstration with their hands in an AR headset (robot digital twin overlaid) and the
system generates many more from it; reported on a Fetch robot incl. an 80% household pouring task.
Relation: Background (AR headset, robot-free, household; human-led, no model in the loop).

```bibtex
@article{yang2024augmented,
  title   = {Augmented Reality Demonstrations for Scalable Robot Imitation Learning},
  author  = {Yang, Yue and Ikeda, Bryce and Bertasius, Gedas and Szafir, Daniel},
  journal = {arXiv preprint arXiv:2403.13910},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.13910}
}
```
Verified: arXiv abs page fetched.
Summary: HoloLens 2 framework that lets non-roboticists record demonstrations for imitation learning; a real robot
completes reach, push and pick-and-place by replaying AR-collected demonstrations.
Relation: Background (precursor of ARCADE; can be cited together).

```bibtex
@article{park2024dexhub,
  title   = {DexHub and DART: Towards Internet Scale Robot Data Collection},
  author  = {Park, Younghyo and Bhatia, Jagdeep Singh and Ankile, Lars and Agrawal, Pulkit},
  journal = {arXiv preprint arXiv:2411.02214},
  year    = {2024},
  url     = {https://arxiv.org/abs/2411.02214}
}
```
Verified: arXiv abs page fetched; content per search summary of the abstract.
Summary: DART is a crowdsourcing teleoperation platform in which people control simulated robots through a game-like
AR interface (headset model not checked) with one-click reset; demonstrations go into the DexHub cloud database, with higher
throughput and less fatigue than real teleop and sim-to-real transfer.
Relation: Background (AR headset at scale for data; simulation, no correction of a model).

```bibtex
@article{yu2026vrego,
  title   = {VREgo: Consumer VR Headsets for Learning Robot Manipulation from Egocentric Demonstrations},
  author  = {Yu, Liuchuan},
  journal = {arXiv preprint arXiv:2611.07272},
  year    = {2026},
  url     = {https://arxiv.org/abs/2611.07272}
}
```
Verified: arXiv abs page fetched (single author; PICO 4 Ultra).
Summary: Learns manipulation policies from demonstrations recorded with a consumer VR headset (on-device hand/head
tracking, stereo object localisation); PICO-based data beat Project Aria recordings on a simulated placement task.
Relation: Support (consumer headsets as data-collection devices).

```bibtex
@article{wang2026xrzero,
  title   = {XRZero-G0: Pushing the Frontier of Dexterous Robotic Manipulation with Interfaces, Quality and Ratios},
  author  = {Wang, James and Pu, Primo and Fung, Zephyr and Wang, Alex and Wang, Sam and others},
  journal = {arXiv preprint arXiv:2604.13001},
  note    = {Technical report},
  year    = {2026},
  url     = {https://arxiv.org/abs/2604.13001}
}
```
Verified: arXiv abs page fetched (22 authors).
Summary: VR-interface + handheld gripper system for robot-free dexterous demonstrations with a closed-loop
collection/inspection pipeline (85% valid data); a 10:1 robot-free:real mix matches real-only data at ~1/20 the cost.
Relation: Background (scale and cost argument for robot-free headset data; quality-check loop).

---

## 3. Headset teleoperation for data collection

```bibtex
@article{cheng2024opentelevision,
  title   = {Open-TeleVision: Teleoperation with Immersive Active Visual Feedback},
  author  = {Cheng, Xuxin and Li, Jialong and Yang, Shiqi and Yang, Ge and Wang, Xiaolong},
  journal = {arXiv preprint arXiv:2407.01512},
  year    = {2024},
  url     = {https://arxiv.org/abs/2407.01512}
}
```
Verified: arXiv abs page fetched.
Summary: Immersive stereo teleoperation (VR/AR headset) that mirrors arm and hand motion onto humanoids; collected
data trains imitation policies for four long-horizon precise tasks.
Relation: Background (headset as the standard teleop/data device; relevant to the future takeover extension).

```bibtex
@article{iyer2024openteach,
  title   = {OPEN TEACH: A Versatile Teleoperation System for Robotic Manipulation},
  author  = {Iyer, Aadhithya and Peng, Zhuoran and Dai, Yinlong and Guzey, Irmak and Haldar, Siddhant and Chintala, Soumith and Pinto, Lerrel},
  journal = {arXiv preprint arXiv:2403.07870},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.07870}
}
```
Verified: arXiv abs page fetched.
Summary: Mixed-reality teleoperation on a Meta Quest 3 across several robots and 38 tasks; beats AnyTeleop in a user
study and its data supports policy learning on 10 dexterous tasks.
Relation: Support (same headset, Quest 3 MR for data collection) / background.

```bibtex
@article{ding2024bunnyvisionpro,
  title   = {Bunny-VisionPro: Real-Time Bimanual Dexterous Teleoperation for Imitation Learning},
  author  = {Ding, Runyu and Qin, Yuzhe and Zhu, Jiyue and Jia, Chengzhe and Yang, Shiqi and Yang, Ruihan and Qi, Xiaojuan and Wang, Xiaolong},
  journal = {arXiv preprint arXiv:2407.03162},
  year    = {2024},
  url     = {https://arxiv.org/abs/2407.03162}
}
```
Verified: arXiv abs page fetched.
Summary: Vision Pro-based real-time bimanual dexterous teleoperation with low-cost haptics and collision/singularity
safeguards; its demonstrations improve imitation learning on long multi-stage tasks.
Relation: Background.

```bibtex
@article{arunachalam2022holodex,
  title   = {Holo-Dex: Teaching Dexterity with Immersive Mixed Reality},
  author  = {Arunachalam, Sridhar Pandian and G{\"u}zey, Irmak and Chintala, Soumith and Pinto, Lerrel},
  journal = {arXiv preprint arXiv:2210.06463},
  year    = {2022},
  url     = {https://arxiv.org/abs/2210.06463}
}
```
Verified: arXiv abs page fetched.
Summary: Commodity VR headset hand tracking for dexterous teleoperation and demonstration collection, with
non-parametric imitation learning trained in hours.
Relation: Background (early Quest-class MR teleop for data).

```bibtex
@inproceedings{qin2023anyteleop,
  title     = {AnyTeleop: A General Vision-Based Dexterous Robot Arm-Hand Teleoperation System},
  author    = {Qin, Yuzhe and Yang, Wei and Huang, Binghao and Van Wyk, Karl and Su, Hao and Wang, Xiaolong and Chao, Yu-Wei and Fox, Dieter},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2307.04577}
}
```
Verified: arXiv abs page fetched (comment: "Robotics: Science and Systems 2023").
Summary: Single vision-based teleoperation system for many arms, hands, simulators and cameras.
Relation: Background.

```bibtex
@article{jiang2025iris,
  title   = {IRIS: An Immersive Robot Interaction System},
  author  = {Jiang, Xinkai and Yuan, Qihao and Dincer, Enes Ulas and Zhou, Hongyi and Li, Ge and Li, Xueyin and Jia, Xiaogang and Schnizer, Timo and Schreiber, Nicolas and Liao, Weiran and Haag, Julius and Li, Kailai and Neumann, Gerhard and Lioutikov, Rudolf},
  journal = {arXiv preprint arXiv:2502.03297},
  year    = {2025},
  url     = {https://arxiv.org/abs/2502.03297}
}
```
Verified: arXiv abs page fetched.
Summary: Extended-reality system for immersive robot data collection that works across simulators and real setups.
Relation: Background.

```bibtex
@article{zhao2025xrobotoolkit,
  title   = {XRoboToolkit: A Cross-Platform Framework for Robot Teleoperation},
  author  = {Zhao, Zhigen and Yu, Liuchuan and Jing, Ke and Yang, Ning},
  journal = {arXiv preprint arXiv:2508.00097},
  note    = {Accepted at IEEE/SICE SII 2026},
  year    = {2025},
  url     = {https://arxiv.org/abs/2508.00097}
}
```
Verified: arXiv abs page fetched (comment: accepted at 2026 IEEE/SICE International Symposium on System Integration).
Summary: Cross-platform XR (Quest / PICO) teleoperation framework for robot data collection.
Relation: Background.

```bibtex
@article{zhang2017deep,
  title   = {Deep Imitation Learning for Complex Manipulation Tasks from Virtual Reality Teleoperation},
  author  = {Zhang, Tianhao and McCarthy, Zoe and Jow, Owen and Lee, Dennis and Chen, Xi and Goldberg, Ken and Abbeel, Pieter},
  journal = {arXiv preprint arXiv:1710.04615},
  year    = {2017},
  url     = {https://arxiv.org/abs/1710.04615}
}
```
Verified: arXiv abs page fetched (published at ICRA 2018 per common knowledge, not on the abs page).
Summary: Consumer VR teleoperation produces demonstrations used to train pixel-to-action visuomotor policies.
Relation: Background (origin of consumer-VR demonstration collection).

---

## 4. Egocentric headset / glasses human data

```bibtex
@article{kareer2024egomimic,
  title   = {EgoMimic: Scaling Imitation Learning via Egocentric Video},
  author  = {Kareer, Simar and Patel, Dhruv and Punamiya, Ryan and Mathur, Pranay and Cheng, Shuo and Wang, Chen and Hoffman, Judy and Xu, Danfei},
  journal = {arXiv preprint arXiv:2410.24221},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.24221}
}
```
Verified: arXiv abs page fetched.
Summary: Co-trains one policy on Project Aria egocentric human video with 3D hand tracking plus robot data, improving
long-horizon tasks and scene generalisation.
Relation: Background (head-worn capture of human data as robot training data).

```bibtex
@article{liu2025egozero,
  title   = {EgoZero: Robot Learning from Smart Glasses},
  author  = {Liu, Vincent and Adeniji, Ademi and Zhan, Haotian and Haldar, Siddhant and Bhirangi, Raunaq and Abbeel, Pieter and Pinto, Lerrel},
  journal = {arXiv preprint arXiv:2505.20290},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.20290}
}
```
Verified: arXiv abs page fetched; results from search summary of the abstract.
Summary: Trains Franka policies purely from Project Aria human demonstrations via embodiment-agnostic 3D point
representations (70% zero-shot over 7 tasks with ~20 min of data each).
Relation: Background.

```bibtex
@inproceedings{hoque2026egodex,
  title     = {EgoDex: Learning Dexterous Manipulation from Large-Scale Egocentric Video},
  author    = {Hoque, Ryan and Huang, Peide and Yoon, David J. and Sivapurapu, Mouli and Zhang, Jian},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2505.11709}
}
```
Verified: arXiv abs page fetched (comment: "ICLR 2026").
Summary: ~800+ hours of Apple Vision Pro egocentric video with tracked hand joints over 194 tabletop tasks, with
hand-trajectory prediction benchmarks.
Relation: Background (headset-captured human data at scale; passive, no model in the loop, no corrections).

```bibtex
@article{qiu2025humanoid,
  title   = {Humanoid Policy {\textasciitilde} Human Policy},
  author  = {Qiu, Ri-Zhao and Yang, Shiqi and Cheng, Xuxin and Chawla, Chaitanya and Li, Jialong and He, Tairan and Yan, Ge and Yoon, David J. and Hoque, Ryan and Paulsen, Lars and Yang, Ge and Zhang, Jian and Yi, Sha and Shi, Guanya and Wang, Xiaolong},
  journal = {arXiv preprint arXiv:2503.13441},
  year    = {2025},
  url     = {https://arxiv.org/abs/2503.13441}
}
```
Verified: arXiv abs page fetched; a search result lists it in CoRL 2025, PMLR 305:2888-2906 (not opened).
Summary: PH2D egocentric human demonstrations collected with an Apple Vision Pro app (and a Quest 3 + ZED mount as a
cheaper option) train HAT, which treats humans as another humanoid embodiment.
Relation: Background (consumer headsets, incl. Quest 3, as human-data collectors).

```bibtex
@inproceedings{wang2023holoassist,
  title     = {HoloAssist: an Egocentric Human Interaction Dataset for Interactive AI Assistants in the Real World},
  author    = {Wang, Xin and Kwon, Taein and Rad, Mahdi and Pan, Bowen and Chakraborty, Ishani and Andrist, Sean and Bohus, Dan and Feniello, Ashley and Tekin, Bugra and Frujeri, Felipe Vieira and Joshi, Neel and Pollefeys, Marc},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2309.17024}
}
```
Verified: arXiv abs page fetched (comment: ICCV 2023).
Summary: 166 h of HoloLens 2 egocentric video in which a remote instructor guides and corrects a performer, with
benchmarks for mistake detection and intervention-type prediction.
Relation: Support / contrast (MR headset + corrections, but the corrections come from a human instructor to a human,
not to a model, and are annotated offline).

---

## 5. Non-headset data-collection baselines (for the "other labelling methods" comparison)

```bibtex
@article{chi2024umi,
  title   = {Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots},
  author  = {Chi, Cheng and Xu, Zhenjia and Pan, Chuer and Cousineau, Eric and Burchfiel, Benjamin and Feng, Siyuan and Tedrake, Russ and Song, Shuran},
  journal = {arXiv preprint arXiv:2402.10329},
  year    = {2024},
  url     = {https://arxiv.org/abs/2402.10329}
}
```
Verified: arXiv abs page fetched.
Summary: Handheld grippers collect in-the-wild demonstrations that transfer to robots without robot data.
Relation: Background (robot-free; basis of SteerUMI).

```bibtex
@article{wang2024dexcap,
  title   = {DexCap: Scalable and Portable Mocap Data Collection System for Dexterous Manipulation},
  author  = {Wang, Chen and Shi, Haochen and Wang, Weizhuo and Zhang, Ruohan and Fei-Fei, Li and Liu, C. Karen},
  journal = {arXiv preprint arXiv:2403.07788},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.07788}
}
```
Verified: arXiv abs page fetched.
Summary: Portable mocap gloves + cameras record human hand motion for DexIL imitation learning, with an optional
human-in-the-loop correction step during policy execution.
Relation: Background (also an example of human correction during rollout, but no headset display of the prediction).

```bibtex
@article{fu2024mobilealoha,
  title   = {Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation},
  author  = {Fu, Zipeng and Zhao, Tony Z. and Finn, Chelsea},
  journal = {arXiv preprint arXiv:2401.02117},
  year    = {2024},
  url     = {https://arxiv.org/abs/2401.02117}
}
```
Verified: arXiv abs page fetched.
Summary: Low-cost whole-body teleoperation for bimanual mobile manipulation; co-training with static ALOHA data
improves household tasks.
Relation: Background (non-headset teleop baseline).

```bibtex
@article{wu2023gello,
  title   = {GELLO: A General, Low-Cost, and Intuitive Teleoperation Framework for Robot Manipulators},
  author  = {Wu, Philipp and Shentu, Yide and Yi, Zhongke and Lin, Xingyu and Abbeel, Pieter},
  journal = {arXiv preprint arXiv:2309.13037},
  year    = {2023},
  url     = {https://arxiv.org/abs/2309.13037}
}
```
Verified: arXiv abs page fetched.
Summary: 3D-printed kinematic replica controllers; a user study finds them more reliable and efficient than VR
controllers and spacemice.
Relation: Contrast (evidence that VR controllers are not always the best teleop device).

```bibtex
@inproceedings{mandlekar2018roboturk,
  title     = {RoboTurk: A Crowdsourcing Platform for Robotic Skill Learning through Imitation},
  author    = {Mandlekar, Ajay and Zhu, Yuke and Garg, Animesh and Booher, Jonathan and Spero, Max and Tung, Albert and Gao, Julian and Emmons, John and Gupta, Anchit and Orbay, Emre and Savarese, Silvio and Fei-Fei, Li},
  booktitle = {Conference on Robot Learning (CoRL)},
  year      = {2018},
  url       = {https://arxiv.org/abs/1811.02790}
}
```
Verified: arXiv abs page fetched (comment: CoRL 2018).
Summary: Crowdsourced phone-based teleoperation for large-scale demonstration collection, comparable to VR controllers.
Relation: Background (crowdsourced data collection).

```bibtex
@article{dass2024telemoma,
  title   = {TeleMoMa: A Modular and Versatile Teleoperation System for Mobile Manipulation},
  author  = {Dass, Shivin and Ai, Wensi and Jiang, Yuqian and Singh, Samik and Hu, Jiaheng and Zhang, Ruohan and Stone, Peter and Abbatematteo, Ben and Mart{\'i}n-Mart{\'i}n, Roberto},
  journal = {arXiv preprint arXiv:2403.07869},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.07869}
}
```
Verified: arXiv abs page fetched.
Summary: Modular whole-body teleop for mobile manipulators accepting many input devices incl. VR controllers.
Relation: Background.

```bibtex
@article{tang2024kalie,
  title   = {KALIE: Fine-Tuning Vision-Language Models for Open-World Manipulation without Robot Data},
  author  = {Tang, Grace and Rajkumar, Swetha and Zhou, Yifei and Walke, Homer Rich and Levine, Sergey and Fang, Kuan},
  journal = {arXiv preprint arXiv:2409.14066},
  year    = {2024},
  url     = {https://arxiv.org/abs/2409.14066}
}
```
Verified: arXiv abs page fetched.
Summary: Fine-tunes a VLM to predict point-based affordances from ~50 human-labelled 2D images (desktop GUI) plus
synthetic data, without robot data.
Relation: **Close in output format** (VLM point affordances learned from human labels, no robot); contrast: labels
from offline GUI annotation, not from in-situ correction of the running model. Natural "other labelling method"
baseline. (Probably also covered by the VLM-pointing literature group.)

---

## 6. Interactive imitation learning background (the DAgger side)

```bibtex
@article{kelly2018hgdagger,
  title   = {HG-DAgger: Interactive Imitation Learning with Human Experts},
  author  = {Kelly, Michael and Sidrane, Chelsea and Driggs-Campbell, Katherine and Kochenderfer, Mykel J.},
  journal = {arXiv preprint arXiv:1810.02890},
  year    = {2018},
  url     = {https://arxiv.org/abs/1810.02890}
}
```
Verified: arXiv abs page fetched (published at ICRA 2019 per common knowledge, not on the abs page).
Summary: DAgger variant where a human expert takes over only when needed; corrections are aggregated for training.
Relation: Background (the "DAgger-like" framing of our data collection mode).

```bibtex
@inproceedings{liu2023sirius,
  title     = {Robot Learning on the Job: Human-in-the-Loop Autonomy and Learning During Deployment},
  author    = {Liu, Huihan and Nasiriany, Soroush and Zhang, Lance and Bao, Zhiyao and Zhu, Yuke},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2211.08416}
}
```
Verified: arXiv abs page fetched (comment: accepted to RSS 2023).
Summary: Sirius: robots act, humans intervene in hard cases, and intervention data is reweighted for continual
policy learning during deployment.
Relation: Background ("learning during deployment" from human interventions).

---

## 7. AR for robot intent and plan feedback (relevant to the future VLA extension and to "show the plan, let the person correct it")

```bibtex
@inproceedings{walker2018communicating,
  title     = {Communicating Robot Motion Intent with Augmented Reality},
  author    = {Walker, Michael and Hedayati, Hooman and Lee, Jennifer and Szafir, Daniel},
  booktitle = {Proceedings of the 2018 ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
  pages     = {316--324},
  year      = {2018},
  doi       = {10.1145/3171221.3171253}
}
```
Verified: Semantic Scholar API record for the DOI fetched (title, authors, HRI 2018); pages from search results
(ACM DL returned 403).
Summary: Explicit and implicit AR designs to show an aerial robot's motion intent; several improved task efficiency.
Relation: Background (AR display of robot intent; foundation for showing a VLA's intended motion).

```bibtex
@article{rosen2017communicating,
  title   = {Communicating Robot Arm Motion Intent Through Mixed Reality Head-mounted Displays},
  author  = {Rosen, Eric and Whitney, David and Phillips, Elizabeth and Chien, Gary and Tompkin, James and Konidaris, George and Tellex, Stefanie},
  journal = {arXiv preprint arXiv:1708.03655},
  year    = {2017},
  url     = {https://arxiv.org/abs/1708.03655}
}
```
Verified: arXiv abs page fetched.
Summary: HoloLens shows a robot arm's planned motion over the real robot; users judged collisions ~16% more accurately
and 62% faster than with a 2D display.
Relation: Background (headset preview of planned motion; our arcs are the human-side analogue).

```bibtex
@article{chandan2021arroch,
  title   = {ARROCH: Augmented Reality for Robots Collaborating with a Human},
  author  = {Chandan, Kishan and Kudalkar, Vidisha and Li, Xiang and Zhang, Shiqi},
  journal = {arXiv preprint arXiv:2109.10400},
  year    = {2021},
  url     = {https://arxiv.org/abs/2109.10400}
}
```
Verified: arXiv abs page fetched.
Summary: AR shows several robots' states and plans; human feedback in AR becomes constraints for replanning.
Relation: Support (AR feedback on a plan), contrast (feedback changes the current plan, not training data).

```bibtex
@article{wanna2023multimodal,
  title   = {Multimodal Grounding for Embodied AI via Augmented Reality Headsets for Natural Language Driven Task Planning},
  author  = {Wanna, Selma and Parra, Fabian and Valner, Robert and Kruus{\"a}mae, Karl and Pryor, Mitch},
  journal = {arXiv preprint arXiv:2304.13676},
  year    = {2023},
  url     = {https://arxiv.org/abs/2304.13676}
}
```
Verified: arXiv abs page fetched.
Summary: An AR headset mediates between an LLM-driven embodied agent and a human operator in industrial inspection;
the operator grounds commands with markers and voice and sees the task plan.
Relation: **Close in interaction** (headset + language-model task plan + user grounding by placing markers); contrast:
robot is the executor, no VLM pointing, no data collection / fine-tuning.

```bibtex
@inproceedings{fang2024enabling,
  title     = {Enabling Waypoint Generation for Collaborative Robots using {LLMs} and Mixed Reality},
  author    = {Fang, Cathy Mengying and Zieli{\'n}ski, Krzysztof and Maes, Pattie and Paradiso, Joe and Blumberg, Bruce and Kj{\ae}rgaard, Mikkel Baun},
  booktitle = {VLMNM Workshop at ICRA 2024},
  year      = {2024},
  url       = {https://arxiv.org/abs/2403.09308}
}
```
Verified: arXiv abs page fetched (comment: VLMNM 2024 workshop at ICRA 2024).
Summary: Spoken instructions to an LLM produce robot waypoints that are previewed in mixed reality (HoloLens 2)
before the user approves execution.
Relation: Support (preview-then-approve of a language model's spatial output in MR); contrast: no correction data
recorded, robot executes.

```bibtex
@article{walker2022vamhri,
  title   = {Virtual, Augmented, and Mixed Reality for Human-Robot Interaction: A Survey and Virtual Design Element Taxonomy},
  author  = {Walker, Michael and Phung, Thao and Chakraborti, Tathagata and Williams, Tom and Szafir, Daniel},
  journal = {arXiv preprint arXiv:2202.11249},
  year    = {2022},
  url     = {https://arxiv.org/abs/2202.11249}
}
```
Verified: arXiv abs page fetched; journal version (ACM THRI 12(4), 2023, DOI 10.1145/3597623) per search results only.
Summary: Survey of 175 VAM-HRI papers with a taxonomy of virtual design elements.
Relation: Background survey.

```bibtex
@inproceedings{suzuki2022augmented,
  title     = {Augmented Reality and Robotics: A Survey and Taxonomy for AR-enhanced Human-Robot Interaction and Robotic Interfaces},
  author    = {Suzuki, Ryo and Karim, Adnan and Xia, Tian and Hedayati, Hooman and Marquardt, Nicolai},
  booktitle = {CHI Conference on Human Factors in Computing Systems},
  year      = {2022},
  doi       = {10.1145/3491102.3517719},
  url       = {https://arxiv.org/abs/2203.03254}
}
```
Verified: arXiv abs page fetched (comment: CHI 2022, DOI listed).
Summary: Survey of 460 AR-robotics papers across eight design dimensions.
Relation: Background survey.

---

## 8. AR interfaces for collecting labelled vision training data

```bibtex
@inproceedings{qian2022arnnotate,
  title     = {ARnnotate: An Augmented Reality Interface for Collecting Custom Dataset of 3D Hand-Object Interaction Pose Estimation},
  author    = {Qian, Xun and He, Fengming and Hu, Xiyun and Wang, Tianyi and Ramani, Karthik},
  booktitle = {Proceedings of the 35th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2022},
  doi       = {10.1145/3526113.3545663}
}
```
Verified: Purdue C Design Lab project page fetched (title, authors, UIST, DOI).
Summary: AR headset interface where users place a virtual box and follow an animation while handling the object; box
pose and hand joints are recorded as labels for egocentric images, so no post-hoc labelling is needed.
Relation: Support (headset as an in-situ labelling tool that yields a training set); contrast: labels come from a
guided protocol, not from correcting a model's predictions.

```bibtex
@techreport{smith2019labelar,
  title       = {LabelAR: A spatial guidance interface for fast computer vision image collection},
  author      = {Smith, James and Laielli, Michael and Biamby, Giscard and Darrell, Trevor and Hartmann, Bj{\"o}rn},
  institution = {EECS Department, University of California, Berkeley},
  number      = {UCB/EECS-2019-58},
  year        = {2019},
  url         = {https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-58.html}
}
```
Verified: Berkeley EECS tech-report page fetched. (A UIST 2019 version, "LabelAR: A Spatial Guidance Interface for
Fast Computer Vision Image Collection", likely exists but was not verified; cite the tech report or check ACM DL.)
Summary: AR-tracked persistent 3D boxes and viewpoint guidance on an AR camera produce auto-labelled detector training
images; beats existing approaches on detection-performance vs. collection-time trade-off (12 users).
Relation: Support (AR in-situ labelling for training data).

---

## Unverified / not included in the main list

- **SAID** (Cui et al., arXiv 2511.00139, 2025): reported in a search snippet as shared autonomy combining VR
  teleoperation with an autonomous hand VLA policy for data collection. Abs page not fetched.
- **ProcAgent** (arXiv 2607.24770): headset procedural assistant that revises guidance from user feedback; only seen
  in a search snippet, not opened; unclear whether corrections are used for training.
- **EgoVoice** (arXiv 2610.12248): fine-tunes an omni-modal LLM on HoloAssist with DPO; only seen in a snippet.
- **Leviosa** (Yu and Jin, arXiv 2612.14808, cs.HC, Dec 2026): abs page fetched; XR (Vision Pro) robot tasking with
  familiar symbols. Verified but only loosely related (tasking, not data collection), so left out of the main list.
- **HEIR** (arXiv 2611.17238): abs page fetched; egocentric speech/gaze/video intent dataset paired with robot
  trajectories for household tasks; device not named; fine-tunes planners on subtask progression. Verified but not a
  headset-correction work; may belong to the planning group.
- **DexWild** (2505.07813), **DexUMI** (2505.21864), **AirExo-2** (2503.03081): glove / exoskeleton robot-free data
  systems; only seen in search snippets, not opened.
- Venue upgrades not verified for: Open-TeleVision, UMI, DexCap, Mobile ALOHA, GELLO, ARCap, Bunny-VisionPro, OPEN
  TEACH, EgoMimic, Zhang 2017, HG-DAgger. Check before camera-ready.

---

## Synthesis

### What is established

1. **Headsets are a standard data-collection device for robot learning.** Quest 3 / Vision Pro / HoloLens / PICO are
   used for immersive teleoperation (Holo-Dex, OPEN TEACH, Open-TeleVision, Bunny-VisionPro, IRIS, XRoboToolkit) and,
   increasingly, for **robot-free** demonstration capture with a virtual robot overlay (AR2-D2 on a phone, ARCap,
   ARMADA, ARMimic, ARCADE, DART in simulation) or plain egocentric recording (EgoMimic, EgoZero, EgoDex, PH2D, VREgo).
   AR feedback is shown to raise demonstration quality (ARCap, ARMADA).
2. **Human corrections of a running policy are better training data than more offline demonstrations**
   (HG-DAgger, Sirius, and in 2026 with displays: RoboPocket up to 2x sample efficiency, ARISE 10.6% -> 91.9%,
   SteerUMI +28.6%, VR-DAgger +23 pp, HandITL +19%).
3. **AR preview of a robot's intended motion / plan before execution** helps people judge and fix it (Rosen 2017,
   Walker 2018, ARROCH, Wozniak 2023, Fang 2024 LLM waypoints, Wanna 2023 LLM task plan in AR).
4. **AR in-situ labelling** of vision data exists in HCI (LabelAR, ARnnotate), but driven by a protocol, not by
   correcting a model's outputs.

### The closest works and how we differ

1. **ARISE (Fang et al., 2026)**: same headset (Meta Quest 3), same loop shape (preview the model's output in AR ->
   person edits -> original/edited pairs become fine-tuning data). Differences: ARISE corrects **low-level 16-step
   action chunks of a diffusion policy executed by a robot**; we correct a **VLM's high-level subtask plan and its
   image-space affordance point (with SAM mask)**, the **human is the executor**, no robot is needed, and the samples
   are (photo, subtask-list JSON) pairs for VLM fine-tuning. Our planned VLA extension (headset shows the VLA's
   intended subtask and motion, takeover when wrong) overlaps ARISE more and must cite it.
2. **RoboPocket (Fang et al., CoRL 2026)**: robot-free, the policy's prediction is shown in AR, a human acts and gives
   corrections that fine-tune the model online: conceptually the closest "DAgger with a human executor". Differences:
   phone not headset; trajectory policy, not language plan + pointing; corrections are demonstrations.
3. **SteerUMI (Xu et al., 2026)**: robot-free, on-policy, AR guidance, DAgger-style aggregation of human corrective
   demonstrations. Same differences as RoboPocket (low-level visuomotor policy, handheld gripper).
4. **Wanna et al. 2023 / Fang et al. 2024 (LLM + AR headset task plans / waypoints)**: closest on the *plan* side
   (language model's plan or spatial output shown in a headset, the user grounds / approves). Differences: a robot
   executes, and nothing is recorded as training data or fed back to the model.
5. **VR-DAgger (Zurbrügg et al., 2026)** and **KALIE (Tang et al., 2024)** as flanking works: VR-DAgger is
   headset-based DAgger for low-level actions in simulation; KALIE fine-tunes a VLM on human-labelled affordance points
   but labels offline in a GUI, which is a natural "other labelling method" comparison.

### Is the gap open?

Mostly yes, but narrower than it was a year ago. The general idea "show the running model's prediction in AR, let a
person correct it, and train on the corrections" now exists in at least three 2026 preprints (ARISE on Quest 3,
RoboPocket on a phone, SteerUMI with AR guidance), all for **low-level robot action policies**. I found **no** work
that does this for a **VLM's high-level task plan and pointing/affordance output** in a passthrough MR headset with a
**human as the executor**, recording the verified (image, subtask list + point) pairs as VLM fine-tuning data and
evaluating against the base model and other labelling methods. The claim should be phrased precisely as
"in-headset correction of a running VLM's high-level plan and pointing, recorded as training data", and the paper
should explicitly position itself against ARISE / RoboPocket / SteerUMI ("these correct low-level robot actions; we
correct the high-level plan and grounding that a VLA or planner would consume, and need no robot"). Caveat: the
search covered the robotics / MR data-collection area; AR task-assistant work (e.g. headset procedural guidance with
VLMs) is adjacent and should be checked by the assistant-literature search for any "user feedback -> fine-tune" loop.
