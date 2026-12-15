# E. Robot intent in AR/MR, hierarchical VLAs, VLA internals, action-chunk previews

Literature check for the future-work claim: "showing a VLA's intent live in the room (subtask text, probed subtask
probabilities, predicted action chunk as gripper path) and using it to time corrections during data collection is open."

Checked on 2026-12-15. "Verified" names the page(s) actually read: arXiv abs pages and the arXiv API
(export.arxiv.org) for author lists, Crossref (api.crossref.org) for DOIs/pages, GitHub for openpi. Summaries are
from abstracts (and, where stated, the HTML full text). Venues marked "per arXiv comment" are the authors' own
statement on arXiv.

---

## 1. Communicating robot intent and state in AR/MR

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
Verified: Crossref record for the DOI (title, 4 authors, pages); researchr/IEEE Spectrum pages in search.
Summary: Designs AR cues (e.g. NavPoints, arrows, gaze, a virtual surrogate of the robot) that show where a
collocated aerial robot will fly next. Several designs made the task faster than a baseline with only physical
orientation cues; the designs traded clarity of intent against how people saw the robot as a teammate.
Relation: The founding HMD intent paper and the origin of the "virtual surrogate" idea. It shows the *motion*
intent of a classical planner. We would show a learned policy's subtask and action chunk, and use them to time
corrections.

```bibtex
@article{rosen2019communicating,
  title   = {Communicating and controlling robot arm motion intent through mixed-reality head-mounted displays},
  author  = {Rosen, Eric and Whitney, David and Phillips, Elizabeth and Chien, Gary and Tompkin, James and Konidaris, George and Tellex, Stefanie},
  journal = {The International Journal of Robotics Research},
  volume  = {38},
  number  = {12-13},
  pages   = {1513--1526},
  year    = {2019},
  doi     = {10.1177/0278364919842925}
}
```
Verified: Crossref record (all 7 authors, volume/issue/pages); arXiv 1708.03655 (earlier ISRR version).
Summary: HoloLens overlay of a Baxter arm's MoveIt-planned motion on the real robot. In a 32-person study people
judged "will this plan collide?" faster and more accurately than with a 2D display or no visualization.
Relation: The closest classical precedent for drawing a robot arm's next motion in the room before it moves. The
motion there comes from a motion planner. Ours would be a VLA's sampled action chunk, together with its subtask.

```bibtex
@inproceedings{hedayati2018improving,
  title     = {Improving Collocated Robot Teleoperation with Augmented Reality},
  author    = {Hedayati, Hooman and Walker, Michael and Szafir, Daniel},
  booktitle = {Proceedings of the 2018 ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
  pages     = {78--86},
  year      = {2018},
  doi       = {10.1145/3171221.3171251}
}
```
Verified: Crossref record for the DOI.
Summary: AR interfaces for collocated teleoperation of an aerial robot. They put the robot's camera view and state
in the user's view of the world, so the user's attention no longer switches between a screen and the robot.
Relation: Background for the "take over by teleoperation" half of our proposal. AR can carry both the robot's
intent and the teleoperation interface.

```bibtex
@inproceedings{andersen2016projecting,
  title     = {Projecting robot intentions into human environments},
  author    = {Andersen, Rasmus S. and Madsen, Ole and Moeslund, Thomas B. and Ben Amor, Heni},
  booktitle = {2016 25th IEEE International Symposium on Robot and Human Interactive Communication (RO-MAN)},
  pages     = {294--301},
  year      = {2016},
  doi       = {10.1109/ROMAN.2016.7745145}
}
```
Verified: Crossref record for the DOI (abstract not read).
Summary: Projector-based (spatial AR) display of a robot's intended actions onto the shared workspace.
Relation: An early "intent in the room" work that uses a projector, not an HMD. Cite it as background only.

```bibtex
@inproceedings{chakraborti2018projection,
  title     = {Projection-Aware Task Planning and Execution for Human-in-the-Loop Operation of Robots in a Mixed-Reality Workspace},
  author    = {Chakraborti, Tathagata and Sreedharan, Sarath and Kulkarni, Anagha and Kambhampati, Subbarao},
  booktitle = {2018 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  pages     = {4476--4482},
  year      = {2018},
  doi       = {10.1109/IROS.2018.8593830}
}
```
Verified: Crossref record; IEEE Xplore page and author PDF in search.
Summary: Treats projecting intentions into a mixed-reality workspace as actions in the planner, and trades plan
cost against how well the plan's intent can be shown.
Relation: Shows *task-level* (symbolic plan) intent in MR, which is close to our "subtask" layer. It uses a
symbolic planner, not a learned VLA.

```bibtex
@inproceedings{quintero2018robot,
  title     = {Robot Programming Through Augmented Trajectories in Augmented Reality},
  author    = {Quintero, Camilo Perez and Li, Sarah and Pan, Matthew KXJ and Chan, Wesley P. and Van der Loos, H.F. Machiel and Croft, Elizabeth},
  booktitle = {2018 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  pages     = {1838--1844},
  year      = {2018},
  doi       = {10.1109/IROS.2018.8593700}
}
```
Verified: Crossref record for the DOI.
Summary: HoloLens interface to specify, preview and edit 7-DoF arm trajectories in AR before execution.
Relation: Precedent for previewing and editing a trajectory in the room before the robot executes it. The
trajectories are programmed by the user, not predicted by a policy.

```bibtex
@inproceedings{gruenefeld2020mind,
  title     = {Mind the ARm: Realtime Visualization of Robot Motion Intent in Head-mounted Augmented Reality},
  author    = {Gruenefeld, Uwe and Pr{\"a}del, Lars and Illing, Jannike and Stratmann, Tim and Drolshagen, Sandra and Pfingsthorn, Max},
  booktitle = {Proceedings of Mensch und Computer 2020},
  pages     = {259--266},
  year      = {2020},
  doi       = {10.1145/3404983.3405509}
}
```
Verified: Crossref record (Crossref title is the short "Mind the ARm"; full title from the GI digital library / OFFIS page).
Summary: Compares three HMD visualizations of an industrial arm's upcoming motion (Path, Preview, Volume). Volume
needed the least head rotation and felt safest.
Relation: Design evidence on *how* to draw an upcoming arm motion (path vs ghost arm vs swept volume). This is
directly useful when choosing how to draw a VLA action chunk.

```bibtex
@inproceedings{newbury2022visualizing,
  title     = {Visualizing Robot Intent for Object Handovers with Augmented Reality},
  author    = {Newbury, Rhys and Cosgun, Akansel and Crowley-Davis, Tysha and Chan, Wesley P. and Drummond, Tom and Croft, Elizabeth A.},
  booktitle = {2022 31st IEEE International Conference on Robot and Human Interactive Communication (RO-MAN)},
  pages     = {1264--1270},
  year      = {2022},
  doi       = {10.1109/RO-MAN53752.2022.9900524},
  note      = {arXiv:2103.04055}
}
```
Verified: Crossref record; arXiv 2103.04055 listing.
Summary: In handovers, AR shows the robot's estimated object pose (wireframe) and planned grasp (ghost gripper).
Handovers became faster and better liked, even when the robot mislocalized the object.
Relation: Shows a robot's *perception and grasp prediction* in the room, close to our "point at what to act on"
plus gripper ghost. The benefit held up when the prediction was wrong, which supports showing imperfect model
output so that a person can catch it.

```bibtex
@inproceedings{szafir2021connecting,
  title     = {Connecting Human-Robot Interaction and Data Visualization},
  author    = {Szafir, Daniel and Szafir, Danielle Albers},
  booktitle = {Proceedings of the 2021 ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
  pages     = {281--292},
  year      = {2021},
  doi       = {10.1145/3434073.3444683}
}
```
Verified: Crossref record for the DOI.
Summary: A position paper that frames HRI tasks (data collection, analysis, human decision-making) as data
visualization problems and proposes visualization design concepts for them.
Relation: Framing for treating VLA internals (subtask probabilities, chunks) as data to visualize for a decision
(when to correct).

```bibtex
@inproceedings{ikeda2022advancing,
  title     = {Advancing the Design of Visual Debugging Tools for Roboticists},
  author    = {Ikeda, Bryce and Szafir, Daniel},
  booktitle = {2022 17th ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
  pages     = {195--204},
  year      = {2022},
  doi       = {10.1109/HRI53351.2022.9889392}
}
```
Verified: Crossref bibliographic search (DOI, authors, pages); author page in search.
Summary: Qualitative study with 24 roboticists comparing RViz, a 2D GUI and in-situ AR for debugging robot state
and intentions, followed by design guidelines.
Relation: Supports AR as a way to inspect a robot's *internal* state, not only its motion. Our probe readout is
that kind of internal state.

```bibtex
@article{walker2023virtual,
  title   = {Virtual, Augmented, and Mixed Reality for Human-Robot Interaction: A Survey and Virtual Design Element Taxonomy},
  author  = {Walker, Michael and Phung, Thao and Chakraborti, Tathagata and Williams, Tom and Szafir, Daniel},
  journal = {ACM Transactions on Human-Robot Interaction},
  volume  = {12},
  number  = {4},
  pages   = {1--39},
  year    = {2023},
  doi     = {10.1145/3597623},
  note    = {arXiv:2202.11249}
}
```
Verified: Crossref bibliographic search (DOI, volume, issue); arXiv 2202.11249 in search.
Summary: Survey of 175 VAM-HRI papers with a taxonomy of Virtual Design Elements (e.g. virtual entities and
surrogates, annotations, trajectories) and 3D command-sequencing paradigms.
Relation: The standard taxonomy for placing our design. It has the VDE vocabulary to name "subtask label",
"probability bar" and "chunk path" in the room.

```bibtex
@inproceedings{suzuki2022augmented,
  title     = {Augmented Reality and Robotics: A Survey and Taxonomy for AR-enhanced Human-Robot Interaction and Robotic Interfaces},
  author    = {Suzuki, Ryo and Karim, Adnan and Xia, Tian and Hedayati, Hooman and Marquardt, Nicolai},
  booktitle = {Proceedings of the 2022 CHI Conference on Human Factors in Computing Systems},
  pages     = {1--33},
  year      = {2022},
  doi       = {10.1145/3491102.3517719},
  note      = {arXiv:2203.03254}
}
```
Verified: Crossref record; arXiv 2203.03254.
Summary: Survey of 460 AR-and-robotics papers, organized along eight dimensions (including what is augmented,
robot type, interaction, and purposes such as "intent" and "state" visualization).
Relation: Second standard survey. Use it to support "AR intent display is well studied for planners".

```bibtex
@inproceedings{belsare2026what,
  title     = {What Is My Robot Thinking? Design Considerations for Transparent and Trustworthy Shared Autonomy},
  author    = {Belsare, Atharv and Karimi, Zohre and Mattson, Connor and Nakka, Rushiil and Brown, Daniel S.},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2026},
  note      = {arXiv:2606.06870; accepted at IROS 2026 per arXiv comment},
  url       = {https://arxiv.org/abs/2606.06870}
}
```
Verified: arXiv abs page 2606.06870.
Summary: 25-person study in assistive shared autonomy. Showing the robot's inferred goal (visual or auditory)
improved goal alignment and reduced corrections, and users preferred visual feedback.
Relation: Recent evidence that showing a learned system's *inferred intent* reduces corrections. It uses goal
inference in shared autonomy, not VLA subtasks, and the abstract does not say the display is AR.

```bibtex
@inproceedings{snegirev2026orcestra,
  title     = {ORCESTRA: VLM-driven Visual Robot programming in Mixed Reality},
  author    = {Snegirev, Ivan and Semenyakina, Elizaveta and Konenkov, Mikhail and Lykov, Artem and Cabrera, Miguel Altamirano and Tsetserukou, Dzmitry},
  booktitle = {IEEE International Symposium on Mixed and Augmented Reality (ISMAR)},
  year      = {2026},
  note      = {arXiv:2608.00775; 4 pages, listed for ISMAR 2026 per arXiv comment},
  url       = {https://arxiv.org/abs/2608.00775}
}
```
Verified: arXiv abs page 2608.00775.
Summary: A VLM turns spoken or typed commands into structured plans for a robot digital twin. The plan is
previewed in passthrough MR, validated and then executed.
Relation: Close to our *current* system (VLM plan previewed in MR). It uses a VLM planner plus a digital twin,
not a VLA's own intent, and does not collect corrections as training data.

---

## 2. AR/XR for robot data collection and for previewing a learned policy's actions

```bibtex
@article{chen2024arcap,
  title   = {ARCap: Collecting High-quality Human Demonstrations for Robot Learning with Augmented Reality Feedback},
  author  = {Chen, Sirui and Wang, Chen and Nguyen, Kaden and Fei-Fei, Li and Liu, C. Karen},
  journal = {arXiv preprint arXiv:2410.08464},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.08464}
}
```
Verified: arXiv abs page 2410.08464 (comment: "submitted to ICRA 2025"; acceptance not checked).
Summary: Portable, robot-free demonstration capture in which AR shows a retargeted virtual robot and gives
visual and haptic warnings (joint limits, collisions), so novices collect robot-executable data.
Relation: AR feedback during data collection. It shows the *robot's kinematic feasibility*, not a policy's prediction.

```bibtex
@article{nechyporenko2024armada,
  title   = {ARMADA: Augmented Reality for Robot Manipulation and Robot-Free Data Acquisition},
  author  = {Nechyporenko, Nataliya and Hoque, Ryan and Webb, Christopher and Sivapurapu, Mouli and Zhang, Jian},
  journal = {arXiv preprint arXiv:2412.10631},
  year    = {2024},
  url     = {https://arxiv.org/abs/2412.10631}
}
```
Verified: arXiv abs page 2412.10631.
Summary: Apple Vision Pro shows a robot digital twin that follows the user's bare hands during demonstration
collection. Live feedback greatly improved the replayability of the collected data (675 demos, 15 users).
Relation: Same as ARCap: an MR headset in the data-collection loop, but for demonstrations and without a policy.

```bibtex
@inproceedings{jiang2025iris,
  title     = {IRIS: An Immersive Robot Interaction System},
  author    = {Jiang, Xinkai and Yuan, Qihao and Dincer, Enes Ulas and Zhou, Hongyi and Li, Ge and Li, Xueyin and Jia, Xiaogang and Schnizer, Timo and Schreiber, Nicolas and Liao, Weiran and Haag, Julius and Li, Kailai and Neumann, Gerhard and Lioutikov, Rudolf},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {305},
  year      = {2025},
  note      = {arXiv:2502.03297},
  url       = {https://arxiv.org/abs/2502.03297}
}
```
Verified: arXiv API record (14 authors, v3); PMLR v305 entry and project page in search.
Summary: An XR framework (Meta Quest 3, HoloLens 2) for immersive robot data collection and interaction across
simulators and real robots, evaluated on LIBERO data collection.
Relation: The infrastructure under PHIL (below). It shows that Quest 3 is already a standard platform for this.

```bibtex
@inproceedings{fang2026robopocket,
  title     = {RoboPocket: Improve Robot Policies Instantly with Your Phone},
  author    = {Fang, Junjie and Chen, Wendi and Xue, Han and Zhou, Fangyuan and Le, Tian and Wang, Yi and Zhang, Yuting and Lv, Jun and Wen, Chuan and Lu, Cewu},
  booktitle = {Conference on Robot Learning (CoRL)},
  year      = {2026},
  note      = {arXiv:2603.05504; accepted to CoRL 2026 per arXiv comment},
  url       = {https://arxiv.org/abs/2603.05504}
}
```
Verified: arXiv abs page 2603.05504 (v3).
Summary: A smartphone AR "Visual Foresight" overlays the policy's predicted trajectory, so collectors see where
the policy would fail and record targeted corrective demonstrations without a robot.
Relation: Policy-prediction preview for timing and targeting data collection. Uses a phone, no robot, no subtask
layer.

```bibtex
@article{jiang2026correct,
  title   = {Correct Robots Before They Make Mistakes: Proactive Human-in-the-Loop Intervention via Preference Learning},
  author  = {Jiang, Xinkai and Jiang, Jing and Zhou, Hongyi and Vanjani, Pankhuri and Baki, Ahmad and Suliga, Jakub and Li, Ge and Li, Zhuoyue and Neumann, Gerhard and Lioutikov, Rudolf},
  journal = {arXiv preprint arXiv:2611.05667},
  year    = {2026},
  url     = {https://arxiv.org/abs/2611.05667}
}
```
Verified: arXiv abs page and API record (10 authors, submitted 2026-11-03); HTML full text read for the
interface (Sec. IV).
Summary: PHIL. On a **Meta Quest 3**, a virtual Franka synchronized with the real robot, plus the policy's predicted
action chunk drawn as two gripper-tip traces that darken toward later actions. The operator holds a controller
trigger to take over by teleoperation, and the policy keeps predicting and displaying during takeover. Rejected
chunks paired with the human's corrective chunk drive preference post-training. Results: diffusion policy 44.0 to
70.3 % and **X-VLA** 57.8 to 76.9 % mean success vs HG-DAgger.
Relation: **The closest work found.** It already does "show the VLA's predicted action chunk in the room on a
Quest 3, take over by teleoperation, turn corrections into training data". The paper does not show subtask text,
probe outputs or failure scores, and does not correct at the subtask (language) level.

```bibtex
@article{fang2026arise,
  title   = {ARISE: Augmented-Reality Intervention with Action Preview and Spatial Editing for Robot Policy Adaptation},
  author  = {Fang, Yuan and Xue, Han and Lu, Cewu and Wen, Chuan},
  journal = {arXiv preprint arXiv:2612.00146},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.00146}
}
```
Verified: arXiv abs page and API record (submitted 2026-11-30); HTML full text read for the interface.
Summary: On a **Meta Quest 3**, after each inference the active action chunk is rendered as a spatially registered
end-effector path with virtual grippers. Execution pauses, the operator edits future waypoints by pinch, and the
edited suffix runs. The edits train a fine-tuned policy or a residual over a frozen base (10.6 to 91.9 % success).
Relation: Second closest. It covers action-chunk preview plus *partial* correction (edit only the wrong part,
analogous to our "correct only the wrong subtask"), but at the waypoint level. The base policy is a Diffusion
Policy (DINOv2), not a VLA. No subtask text and no uncertainty display.

---

## 3. Hierarchical / reasoning VLAs (language subtasks)

```bibtex
@article{black2024pi0,
  title   = {$\pi_0$: A Vision-Language-Action Flow Model for General Robot Control},
  author  = {Black, Kevin and Brown, Noah and Driess, Danny and Esmail, Adnan and Equi, Michael and Finn, Chelsea and Fusai, Niccolo and Groom, Lachy and Hausman, Karol and Ichter, Brian and Jakubczak, Szymon and Jones, Tim and Ke, Liyiming and Levine, Sergey and Li-Bell, Adrian and Mothukuri, Mohith and Nair, Suraj and Pertsch, Karl and Shi, Lucy Xiaoyang and Tanner, James and Vuong, Quan and Walling, Anna and Wang, Haohuan and Zhilinsky, Ury},
  journal = {arXiv preprint arXiv:2410.24164},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.24164}
}
```
Verified: arXiv abs page 2410.24164 (24 authors).
Summary: A flow-matching action expert on a PaliGemma VLM, pre-trained on multi-robot data. It outputs continuous
action chunks.
Relation: The base model in openpi. It has no subtask output, so it falls under the "probe" branch of our proposal.

```bibtex
@article{intelligence2025pi05,
  title   = {$\pi_{0.5}$: a Vision-Language-Action Model with Open-World Generalization},
  author  = {{Physical Intelligence} and Black, Kevin and Brown, Noah and Darpinian, James and Dhabalia, Karan and Driess, Danny and Esmail, Adnan and Equi, Michael and Finn, Chelsea and Fusai, Niccolo and Galliker, Manuel Y. and Ghosh, Dibya and Groom, Lachy and Hausman, Karol and Ichter, Brian and Jakubczak, Szymon and Jones, Tim and Ke, Liyiming and LeBlanc, Devin and Levine, Sergey and Li-Bell, Adrian and Mothukuri, Mohith and Nair, Suraj and Pertsch, Karl and Ren, Allen Z. and Shi, Lucy Xiaoyang and Smith, Laura and Springenberg, Jost Tobias and Stachowicz, Kyle and Tanner, James and Vuong, Quan and Walke, Homer and Walling, Anna and Wang, Haohuan and Yu, Lili and Zhilinsky, Ury},
  journal = {arXiv preprint arXiv:2504.16054},
  year    = {2025},
  url     = {https://arxiv.org/abs/2504.16054}
}
```
Verified: arXiv abs page (author list as listed, "Physical Intelligence" first); HTML full text read for the
inference procedure and ablations.
Summary: Co-trained VLA in which "during each step of inference, the model first predicts the semantic subtask"
as text and then decodes the action chunk conditioned on it. Ablations: "implicit HL" (subtask data in training,
no subtask inference at runtime) is second best. A human "oracle" giving the subtasks did *worse* than the full
model, and GPT-4 as the high-level policy did worst.
Relation: The model our proposal names for the "readable subtask" branch. The human-oracle ablation shows that the
low-level part accepts externally supplied subtask text. That is the mechanism "correct only the wrong subtask"
would use. See the closing section for what the open release exposes.

```bibtex
@article{driess2025knowledge,
  title   = {Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better},
  author  = {Driess, Danny and Springenberg, Jost Tobias and Ichter, Brian and Yu, Lili and Li-Bell, Adrian and Pertsch, Karl and Ren, Allen Z. and Walke, Homer and Vuong, Quan and Shi, Lucy Xiaoyang and Levine, Sergey},
  journal = {arXiv preprint arXiv:2505.23705},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.23705}
}
```
Verified: arXiv abs page 2505.23705 (11 authors).
Summary: Insulates the VLM backbone from the action expert's gradients (with discrete FAST tokens as a
co-training target) to keep pre-trained knowledge and train faster.
Relation: The openpi README says the released pi0.5 checkpoints were "trained with knowledge insulation". This is
needed to describe exactly what the open pi0.5 is.

```bibtex
@inproceedings{shi2025hi,
  title     = {Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models},
  author    = {Shi, Lucy Xiaoyang and Ichter, Brian and Equi, Michael and Ke, Liyiming and Pertsch, Karl and Vuong, Quan and Tanner, James and Walling, Anna and Wang, Haohuan and Fusai, Niccolo and Li-Bell, Adrian and Driess, Danny and Groom, Lachy and Levine, Sergey and Finn, Chelsea},
  booktitle = {International Conference on Machine Learning (ICML)},
  year      = {2025},
  note      = {arXiv:2502.19417},
  url       = {https://arxiv.org/abs/2502.19417}
}
```
Verified: arXiv abs page (15 authors, comment "ICML 2025"); HTML full text for the runtime loop.
Summary: A high-level VLM writes language commands (and optional spoken replies) for a pi0 low-level policy. It
reruns every second or immediately when the user interjects by speech or text, so mid-task corrections change the
command.
Relation: The closest precedent for *language-level correction of a VLA's subtask*. Corrections are spoken or
typed, with no spatial display of the subtask or the action chunk, and they are not timed by any intent display.

```bibtex
@article{belkhale2024rth,
  title   = {RT-H: Action Hierarchies Using Language},
  author  = {Belkhale, Suneel and Ding, Tianli and Xiao, Ted and Sermanet, Pierre and Vuong, Quan and Tompson, Jonathan and Chebotar, Yevgen and Dwibedi, Debidatta and Sadigh, Dorsa},
  journal = {arXiv preprint arXiv:2403.01823},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.01823}
}
```
Verified: arXiv abs page and API record (9 authors; the arXiv metadata spells the fifth author "Quon Vuong", a typo for Quan Vuong).
Summary: Predicts a fine-grained "language motion" (e.g. "move arm forward") before the action. Humans can correct
the language motion during execution, and training on these language interventions beats training on teleoperated
interventions.
Relation: Direct evidence that correcting at the intermediate-language level is a cheaper and better data source
than teleoperation. This supports our "correct only the wrong subtask, teleoperate only when needed" split.

```bibtex
@article{zawalski2024robotic,
  title   = {Robotic Control via Embodied Chain-of-Thought Reasoning},
  author  = {Zawalski, Micha{\l} and Chen, William and Pertsch, Karl and Mees, Oier and Finn, Chelsea and Levine, Sergey},
  journal = {arXiv preprint arXiv:2407.08693},
  year    = {2024},
  url     = {https://arxiv.org/abs/2407.08693}
}
```
Verified: arXiv abs page 2407.08693.
Summary: ECoT trains an OpenVLA to write plan, subtask, motion and grounded features (boxes, gripper position)
before acting. This gives +28 % on generalization tasks and lets humans "interpret a policy's failures and correct
its behavior using natural language".
Relation: A VLA that writes its subtask *and* grounded 2D points, which map directly onto our headset display.
Its interpretation and correction happen on a 2D screen and by text, not in the room.

```bibtex
@article{lin2025onetwovla,
  title   = {OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning},
  author  = {Lin, Fanqi and Nai, Ruiqian and Hu, Yingdong and You, Jiacheng and Zhao, Junming and Gao, Yang},
  journal = {arXiv preprint arXiv:2505.11917},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.11917}
}
```
Verified: arXiv abs page 2505.11917.
Summary: A single VLA that switches between reasoning (language plans, error recovery, interaction) and acting,
co-trained on synthetic embodied-reasoning data.
Relation: Another subtask-writing VLA whose reasoning text could be shown. It reasons only at switch points, so its
subtask readout is sparse.

```bibtex
@article{bjorck2025gr00t,
  title   = {GR00T N1: An Open Foundation Model for Generalist Humanoid Robots},
  author  = {{NVIDIA} and Bjorck, Johan and Casta{\~n}eda, Fernando and Cherniadev, Nikita and Da, Xingye and Ding, Runyu and Fan, Linxi "Jim" and others},
  journal = {arXiv preprint arXiv:2503.14734},
  year    = {2025},
  url     = {https://arxiv.org/abs/2503.14734}
}
```
Verified: arXiv abs page and API record (authors alphabetical, project leads Fan and Zhu); HTML full text for the
architecture.
Summary: A dual-system VLA. System 2 (VLM, 10 Hz) passes middle-layer embeddings to a System 1 diffusion
transformer (120 Hz) that outputs 16-step action chunks. The paper describes no language-subtask output.
Relation: An example of a "hierarchical but silent" VLA. Its intent can only be read by probing (our probe
branch), not as text.

```bibtex
@article{team2025gemini,
  title   = {Gemini Robotics: Bringing AI into the Physical World},
  author  = {{Gemini Robotics Team} and Abeyruwan, Saminda and Ainslie, Joshua and Alayrac, Jean-Baptiste and others},
  journal = {arXiv preprint arXiv:2503.20020},
  year    = {2025},
  url     = {https://arxiv.org/abs/2503.20020}
}
```
Verified: arXiv abs page and API record (118 authors).
Summary: A Gemini 2.0-based VLA plus Gemini Robotics-ER (embodied reasoning: pointing, 3D boxes, grasps).
Relation: The ER model's pointing is the same "point at what to act on" output our VLM produces. Closed model, so
it cannot be probed.

```bibtex
@article{team2025gemini15,
  title   = {Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer},
  author  = {{Gemini Robotics Team} and Abdolmaleki, Abbas and Abeyruwan, Saminda and Ainslie, Joshua and others},
  journal = {arXiv preprint arXiv:2510.03342},
  year    = {2025},
  url     = {https://arxiv.org/abs/2510.03342}
}
```
Verified: arXiv abs page and API record (172 authors).
Summary: The VLA "interleaves actions with a multi-level internal reasoning process in natural language" ("think
before acting"), which the abstract says "makes the robot's behavior more interpretable to the user".
Relation: Industry already treats VLA thinking text as a transparency channel for users. Shown how and where is not
specified in the abstract (no AR display claimed).

```bibtex
@inproceedings{shi2024yell,
  title     = {Yell At Your Robot: Improving On-the-Fly from Language Corrections},
  author    = {Shi, Lucy Xiaoyang and Hu, Zheyuan and Zhao, Tony Z. and Sharma, Archit and Pertsch, Karl and Luo, Jianlan and Levine, Sergey and Finn, Chelsea},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2024},
  note      = {arXiv:2403.12910},
  url       = {https://arxiv.org/abs/2403.12910}
}
```
Verified: arXiv abs page (8 authors); RSS 2024 proceedings page (rss20/p025) in search.
Summary: Spoken corrections override a high-level language policy's instruction to a language-conditioned
low-level policy, and the high-level policy is fine-tuned on these interventions.
Relation: "Corrections at the subtask level become training data" for a hierarchical policy. This is our
subtask-correction branch, done by voice and without any display of the policy's intent.

```bibtex
@inproceedings{intelligence2025pistar06,
  title     = {$\pi^{*}_{0.6}$: a VLA That Learns From Experience},
  author    = {{Physical Intelligence} and Amin, Ali and Aniceto, Raichelle and Balakrishna, Ashwin and others},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2026},
  note      = {arXiv:2511.14759},
  url       = {https://arxiv.org/abs/2511.14759}
}
```
Verified: arXiv API record (56 authors); RSS 2026 proceedings page (rss22/p087) and PI blog in search.
Summary: RECAP trains a VLA with advantage conditioning on demonstrations, autonomous rollouts and expert
teleoperated interventions ("coaching with corrections"), and roughly halves failure rates on long tasks.
Relation: Shows that interventions on a deployed VLA are a first-class training signal for frontier VLAs. Our
interface targets *when* and *at what level* those interventions are made.

---

## 4. Probing, interpreting and monitoring VLA internals

```bibtex
@inproceedings{gu2025safe,
  title     = {SAFE: Multitask Failure Detection for Vision-Language-Action Models},
  author    = {Gu, Qiao and Ju, Yuanliang and Sun, Shengxiang and Gilitschenski, Igor and Nishimura, Haruki and Itkina, Masha and Shkurti, Florian},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2025},
  note      = {arXiv:2506.09937},
  url       = {https://arxiv.org/abs/2506.09937}
}
```
Verified: arXiv API record (comment "NeurIPS 2025 camera ready"); NeurIPS proceedings page in search.
Summary: A small model on a VLA's internal features (OpenVLA, pi0, pi0-FAST) outputs a scalar failure score that
generalizes to unseen tasks. A threshold set by functional conformal prediction decides when to raise an alarm.
Relation: The best precedent for "a small probe on VLA activations gives a live signal". It predicts *failure*,
not *which subtask*, and the signal goes to an alarm, not to a person in the room.

```bibtex
@inproceedings{romer2025failure,
  title     = {Failure Prediction at Runtime for Generative Robot Policies},
  author    = {R{\"o}mer, Ralf and Kobras, Adrian and Worbis, Luca and Schoellig, Angela P.},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2025},
  note      = {arXiv:2510.09459},
  url       = {https://arxiv.org/abs/2510.09459}
}
```
Verified: arXiv API record (comment "Accepted to NeurIPS 2025").
Summary: FIPER combines OOD detection in the policy's embedding space with the entropy of sampled action chunks,
both calibrated by conformal prediction on successful rollouts, to predict failures early. Tested on single-task
policies, with extension to VLAs left as future work.
Relation: Action-chunk *spread* as an uncertainty signal. This argues for drawing several sampled chunks (or their
spread) in the headset, not just one.

```bibtex
@inproceedings{lin2025failsafe,
  title     = {FailSafe: Reasoning and Recovery from Failures in Vision-Language-Action Models},
  author    = {Lin, Zijun and Duan, Jiafei and Fang, Haoquan and Fox, Dieter and Krishna, Ranjay and Tan, Cheston and Wen, Bihan},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2026},
  note      = {arXiv:2510.01642; IROS 2026 per arXiv comment},
  url       = {https://arxiv.org/abs/2510.01642}
}
```
Verified: arXiv abs page 2510.01642 (7 authors, v4).
Summary: Generates failure scenarios and verified recovery actions in simulation, and fine-tunes an external VLM
(FailSafe-VLM) that detects failures and proposes recoveries for pi0-FAST, OpenVLA and OpenVLA-OFT.
Relation: An *external* VLM monitor, the alternative to reading the VLA's own activations. Our current system is
also an external VLM. Contrast it with the probe idea.

```bibtex
@inproceedings{agia2024unpacking,
  title     = {Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress},
  author    = {Agia, Christopher and Sinha, Rohan and Yang, Jingyun and Cao, Zi-ang and Antonova, Rika and Pavone, Marco and Bohg, Jeannette},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {270},
  year      = {2024},
  note      = {arXiv:2410.04640},
  url       = {https://arxiv.org/abs/2410.04640}
}
```
Verified: arXiv API record (comment "Accepted to CoRL 2024"); PMLR v270 page in search.
Summary: Sentinel detects erratic failures from temporal inconsistency of a diffusion policy's action-chunk
distributions, and task-progress failures with a VLM video QA monitor.
Relation: Uses the consistency of predicted action chunks over time as a failure cue. The same cue is visible to a
person if successive chunks are drawn in the room.

```bibtex
@inproceedings{haon2025mechanistic,
  title     = {Mechanistic Interpretability for Steering Vision-Language-Action Models},
  author    = {H{\"a}on, Bear and Stocking, Kaylene and Chuang, Ian and Tomlin, Claire},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {305},
  year      = {2025},
  note      = {arXiv:2509.00328},
  url       = {https://arxiv.org/abs/2509.00328}
}
```
Verified: arXiv API record (comment "CoRL 2025"); PMLR v305 page in search.
Summary: Projects FFN value vectors of OpenVLA and pi0 into token space, finds semantically aligned directions
(e.g. speed, direction), and steers behavior in real time by activation intervention, including on a UR5.
Relation: Shows VLA internals hold readable, causally relevant semantic directions. This supports the claim that a
small probe can read subtask-like information.

```bibtex
@inproceedings{lu2025probing,
  title     = {Probing a Vision-Language-Action Model for Symbolic States and Integration into a Cognitive Architecture},
  author    = {Lu, Hong and Li, Hengxu and Shahani, Prithviraj Singh and Herbers, Stephanie and Scheutz, Matthias},
  year      = {2025},
  journal   = {arXiv preprint arXiv:2502.04558},
  url       = {https://arxiv.org/abs/2502.04558}
}
```
Verified: arXiv API record (5 authors). The Tufts HRI lab page in search says ICAD 2025, which was not checked further, so it is cited as arXiv.
Summary: Linear probes on all 33 layers of OpenVLA decode object states and action states (e.g. grasped,
moving-toward) with accuracy above 0.90, and are wired into the DIARC architecture for real-time monitoring.
Relation: **The closest precedent for our "subtask probabilities from a linear probe".** Action-state probes are
close to subtask identity. Their readout goes to a cognitive architecture, not to a human display.

```bibtex
@article{buurmeijer2026observing,
  title   = {Observing and Controlling Features in Vision-Language-Action Models},
  author  = {Buurmeijer, Hugo and Alonso, Carmen Amo and Swann, Aiden and Pavone, Marco},
  journal = {arXiv preprint arXiv:2603.05487},
  year    = {2026},
  url     = {https://arxiv.org/abs/2603.05487}
}
```
Verified: arXiv abs page 2603.05487.
Summary: Linear "observers" read state and action information from four VLAs, and a minimal linear representation
controller keeps observer outputs within targets (closed loop with pi0.5 in LIBERO and on DROID hardware, about
1 % overhead).
Relation: Linear readouts of pi0.5 internals run live at low cost. This is a feasibility argument for a live probe
feeding a headset.

```bibtex
@article{swann2026sparse,
  title   = {Sparse Autoencoders Reveal Interpretable and Steerable Features in VLA Models},
  author  = {Swann, Aiden and McGranahan, Lachlain and Buurmeijer, Hugo and Kennedy, Monroe and Schwager, Mac},
  journal = {arXiv preprint arXiv:2603.19183},
  year    = {2026},
  url     = {https://arxiv.org/abs/2603.19183}
}
```
Verified: arXiv abs page and API record (the API lists "Monroe Kennedy"; the abs page shows "Monroe Kennedy III").
Summary: SAEs on pi0.5 activations. Many features memorize episodes, but general ones (e.g. grasping) steer
behavior consistently across tasks.
Relation: Caution for the probe idea: features can be episode-specific, so a subtask probe must be validated on
held-out scenes.

```bibtex
@inproceedings{grant2026not,
  title     = {Not All Features Are Created Equal: A Mechanistic Study of Vision-Language-Action Models},
  author    = {Grant, Bryce and Zhao, Xijia and Wang, Peng},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026},
  note      = {arXiv:2603.19233; NeurIPS 2026 poster per arXiv comment},
  url       = {https://arxiv.org/abs/2603.19233}
}
```
Verified: arXiv abs page 2603.19233 (v7).
Summary: Across five VLAs (including pi0.5, SmolVLA), every architecture encodes the instruction, and goal
selection and motor generation separate into VLM and action-expert pathways. Fine-tuned policies replay fixed
motor trajectories.
Relation: Suggests *where* to probe: the subtask (goal) lives in the VLM pathway, the motion in the expert.

```bibtex
@article{bhardwaj2026decoding,
  title   = {Decoding Task Progress from VLA Representations},
  author  = {Bhardwaj, Atiksh and Duan, Edward Weiyi and Dan, Prithwish and Ma, Wei-Chiu and Culbertson, Preston},
  journal = {arXiv preprint arXiv:2608.13474},
  year    = {2026},
  url     = {https://arxiv.org/abs/2608.13474}
}
```
Verified: arXiv abs page 2608.13474.
Summary: Task progress is linearly decodable from pi0.5's residual stream (already in the PaliGemma backbone). It
generalizes to unseen tasks but cannot steer the policy, and works as a label-free OOD detector for stalled progress.
Relation: A linear probe on pi0.5 for a *temporal-phase* variable, the nearest sibling of a subtask probe.

```bibtex
@article{bhardwaj2026progress,
  title   = {Progress Probes $P^2$: Lightweight Runtime Monitoring for Vision-Language-Action Models},
  author  = {Bhardwaj, Atiksh and Duan, Edward W. and Seo, Junwon and Dan, Prithwish and Ma, Wei-Chiu and Bajscy, Andrea and Culbertson, Preston},
  journal = {arXiv preprint arXiv:2610.31613},
  year    = {2026},
  url     = {https://arxiv.org/abs/2610.31613}
}
```
Verified: arXiv abs page 2610.31613 (author name "Andrea Bajscy" as spelled on the page).
Summary: Linear progress probes on pi0.5 activations, trained on demonstrations, flag runs that fall behind
expected progress, and match or beat VLM-based monitors.
Relation: The closest probe-as-runtime-monitor on pi0.5. Its output is an automatic flag, framed as replacing
continuous human supervision, not as a display for a person.

```bibtex
@article{zhang2026what,
  title   = {What Frozen VLAs Already Know About Success: A Probing Study of Value-Like Structure in Foundation Robot Policies},
  author  = {Zhang, Jiachen and Nie, Junnan and Lao, Junyi and Cheng, Wei and Liu, Chenghao and Jiang, Jiaxin and Huang, Songfang},
  journal = {arXiv preprint arXiv:2605.28527},
  year    = {2026},
  url     = {https://arxiv.org/abs/2605.28527}
}
```
Verified: arXiv abs page 2605.28527.
Summary: Linear probes on frozen OpenVLA and pi0.5 features predict episode success on LIBERO-Goal (with controls
for task, timestep, shuffled labels). The pi0.5 probe used to rank sampled action prefixes raises success on some
tasks.
Relation: Further evidence that cheap linear probes on pi0.5 carry decision-relevant signals.

```bibtex
@article{zollo2025confidence,
  title   = {Confidence Calibration in Vision-Language-Action Models},
  author  = {Zollo, Thomas P. and Zemel, Richard},
  journal = {Transactions on Machine Learning Research (TMLR)},
  year    = {2025},
  note    = {arXiv:2507.17383; published in TMLR per arXiv comment},
  url     = {https://arxiv.org/abs/2507.17383}
}
```
Verified: arXiv API record (comment "published in TMLR"; year of the TMLR issue not checked, the arXiv v1 year is given).
Summary: First study of VLA confidence calibration. It finds per-action-dimension miscalibration, fixes it with
prompt ensembles and action-wise Platt scaling, and shows that confidence is most reliable after some task progress.
Relation: Any probability we show (probe output) must be calibrated, or the display will mislead the timing of
corrections.

---

## 5. Timing human interventions (interactive imitation learning)

```bibtex
@inproceedings{kelly2019hgdagger,
  title     = {HG-DAgger: Interactive Imitation Learning with Human Experts},
  author    = {Kelly, Michael and Sidrane, Chelsea and Driggs-Campbell, Katherine and Kochenderfer, Mykel J.},
  booktitle = {2019 International Conference on Robotics and Automation (ICRA)},
  pages     = {8077--8083},
  year      = {2019},
  doi       = {10.1109/ICRA.2019.8793698}
}
```
Verified: Crossref record; arXiv 1810.02890 API record.
Summary: The human decides when to take over (human-gated DAgger), and only intervention data is aggregated.
Relation: The baseline protocol: the human decides when to intervene by watching the robot. Our display aims to
let them decide earlier, from intent instead of visible errors (PHIL compares to exactly this).

```bibtex
@inproceedings{hoque2021thriftydagger,
  title     = {ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning},
  author    = {Hoque, Ryan and Balakrishna, Ashwin and Novoseller, Ellen and Wilcox, Albert and Brown, Daniel S. and Goldberg, Ken},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {164},
  pages     = {598--608},
  year      = {2021},
  note      = {arXiv:2109.08273}
}
```
Verified: arXiv API record (comment "CoRL 2021 Oral"); PMLR v164 page in search.
Summary: Robot-gated intervention requests based on novelty and estimated risk under a human-attention budget.
Relation: The automatic alternative for timing corrections. Our design shows intent and leaves the timing to the
person. The two could combine (show the risk score).

```bibtex
@inproceedings{liu2023robot,
  title     = {Robot Learning on the Job: Human-in-the-Loop Autonomy and Learning During Deployment},
  author    = {Liu, Huihan and Nasiriany, Soroush and Zhang, Lance and Bao, Zhiyao and Zhu, Yuke},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2023},
  note      = {arXiv:2211.08416}
}
```
Verified: arXiv API record (comment "RSS 2023"); RSS proceedings page in search.
Summary: Sirius: shared human-robot control during deployment, with intervention-weighted behavior cloning.
Relation: Background for "corrections during deployment become training data".

```bibtex
@inproceedings{liu2024model,
  title     = {Model-Based Runtime Monitoring with Interactive Imitation Learning},
  author    = {Liu, Huihan and Dass, Shivin and Mart{\'i}n-Mart{\'i}n, Roberto and Zhu, Yuke},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2024},
  note      = {arXiv:2310.17552}
}
```
Verified: arXiv API record (4 authors); UT Austin RPL publication page (ICRA 2024) in search.
Summary: A latent dynamics model plus failure classifier simulate the outcome of upcoming actions and request human
help *before* a predicted failure.
Relation: Predicting failure ahead of time to time interventions, done automatically and not visualized for the
person.

```bibtex
@inproceedings{wang2025inference,
  title     = {Inference-Time Policy Steering through Human Interactions},
  author    = {Wang, Yanwei and Wang, Lirui and Du, Yilun and Sundaralingam, Balakumar and Yang, Xuning and Chao, Yu-Wei and Perez-D'Arpino, Claudia and Fox, Dieter and Shah, Julie},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2025},
  note      = {arXiv:2411.16627}
}
```
Verified: arXiv API record (9 authors, comment "ICRA 2025").
Summary: Human input (points, sketches) steers a frozen generative policy's sampling at inference time without
fine-tuning.
Relation: An alternative to taking over: steer the sampled chunk. Relevant if the headset lets the user nudge the
drawn path instead of teleoperating.

```bibtex
@article{tang2026autointervene,
  title   = {AutoIntervene: Calibrated Intervention for Action-Chunking Imitation Learning Policies},
  author  = {Tang, Jinhe and Zhi, Weiming},
  journal = {arXiv preprint arXiv:2608.07065},
  year    = {2026},
  url     = {https://arxiv.org/abs/2608.07065}
}
```
Verified: arXiv abs page 2608.07065.
Summary: Scores each proposed action chunk against a memory of successful visual-action pairs. Calibrated
thresholds hand control to the operator and back, and intervention segments become training data.
Relation: Automatic, per-chunk timing of handoffs. This is the computational counterpart of our "person times
corrections from the drawn chunk".

```bibtex
@article{jin2025dual,
  title   = {Dual-Actor Fine-Tuning of VLA Models: A Talk-and-Tweak Human-in-the-Loop Approach},
  author  = {Jin, Piaopiao and Wang, Qi and Sun, Guokang and Cai, Ziwen and He, Pinjia and You, Yangwei},
  journal = {arXiv preprint arXiv:2509.13774},
  year    = {2025},
  url     = {https://arxiv.org/abs/2509.13774}
}
```
Verified: arXiv abs page 2509.13774.
Summary: Human-in-the-loop RL fine-tuning of a VLA with physical interventions plus "talk-and-tweak", which turns
human corrections into language commands for a new training set.
Relation: Mixes language-level and physical corrections for a VLA, as our proposal does, but without an intent
display.

---

## 6. Action chunks (what would be drawn)

```bibtex
@inproceedings{zhao2023learning,
  title     = {Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware},
  author    = {Zhao, Tony Z. and Kumar, Vikash and Levine, Sergey and Finn, Chelsea},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2023},
  note      = {arXiv:2304.13705}
}
```
Verified: arXiv abs page 2304.13705 (4 authors). The RSS 2023 venue is from general knowledge and was not checked on a page this session. It is safe to cite as arXiv if in doubt.
Summary: ACT: predicts chunks of future actions with temporal ensembling.
Relation: The origin of action chunking. A chunk is a short future trajectory, which is why it can be drawn as a
gripper path before execution.

```bibtex
@article{chi2023diffusion,
  title   = {Diffusion Policy: Visuomotor Policy Learning via Action Diffusion},
  author  = {Chi, Cheng and Xu, Zhenjia and Feng, Siyuan and Cousineau, Eric and Du, Yilun and Burchfiel, Benjamin and Tedrake, Russ and Song, Shuran},
  journal = {arXiv preprint arXiv:2303.04137},
  year    = {2023},
  note    = {Extended journal version of the RSS 2023 paper (per arXiv comment)},
  url     = {https://arxiv.org/abs/2303.04137}
}
```
Verified: arXiv abs page 2303.04137.
Summary: Generates action sequences (receding horizon) by denoising diffusion. Multimodal samples are possible.
Relation: Sampled chunks are multimodal, so showing one sample hides alternatives (see FIPER/Sentinel). This is the
base policy in ARISE and PHIL.

---

## Unverified (seen only in search results, not opened; do not cite without checking)

- Hand-in-the-Loop / HandITL, arXiv 2605.15157 (Quest 3 controllers + gloves, on-policy correction of a dexterous VLA).
- FlowPRO, arXiv 2606.05468 (Quest 3 intervention-and-rollback, preference fine-tuning of flow-matching VLAs).
- "Do Vision-Language-Action Models Understand Instructions? A Mechanistic Interpretability Study on Language Grounding", arXiv 2610.10178.
- Weights-based SAE steering in VLAs, arXiv 2612.13645; COAST activation steering, arXiv 2605.17144; event-grounded SAEs for VLA policies, arXiv 2605.17204.
- VLAConf (calibrated task-success confidence for VLAs), arXiv 2605.29605.
- "Enabling Waypoint Generation for Collaborative Robots using LLMs and Mixed Reality", arXiv 2403.09308; "Explainable Human-Robot Training and Cooperation with Augmented Reality", arXiv 2302.01039.
- ROS2MR (ROS 2 motion planning to MR trajectory visualization), arXiv 2611.11830.
- Community pi0.5 subtask checkpoints on Hugging Face (`hebbianrobotics/pi05_subtask`, `dgrachev/pi05_subtask_base`). These are unofficial.

---

## Closing: is the proposed future work open?

**Short answer: the whole is open; the action-chunk part is not.** As of 2026-12-15 I found no work that shows a
VLA's *subtask* (written text, or probed from activations as probabilities) live in a headset, in the room, and uses
it to decide *when and at which level* (subtask vs teleoperation) to correct during data collection. But "draw the
policy's predicted action chunk in the room on a Quest 3, take over, train on the corrections" has been done within
the last six weeks, once with a VLA. The paper should say so and narrow its claim.

Closest works, in order:

1. **PHIL** (jiang2026correct, arXiv 2611.05667, 3 Nov 2026): Quest 3 (IRIS), live action chunk of **X-VLA** and a
   diffusion policy drawn as gripper-tip traces over a synchronized virtual robot. The person takes over with the
   controller *before* mistakes, and rejected-vs-corrected chunks drive preference post-training. It has no subtask
   text, no probe/uncertainty display, and no language-level correction. **This covers our "action chunk drawn as
   the gripper path + take over by teleoperation + corrections as data" almost exactly.**
2. **ARISE** (fang2026arise, arXiv 2612.00146, 30 Nov 2026): Quest 3, action chunk drawn as end-effector path with
   virtual grippers, partial edits of future waypoints, and fine-tuning or residual learning from the edits. Its base
   policy is Diffusion Policy, not a VLA, and it shows no subtask or uncertainty.
3. **RoboPocket** (fang2026robopocket, CoRL 2026): phone AR preview of the policy's predicted trajectory to target
   corrective demos. No robot, no subtask.
4. Language-level correction without any intent display: **Hi Robot**, **YAY Robot**, **RT-H**, **ECoT**
   (correct the subtask or language motion by speech/text; RT-H shows language interventions beat teleoperated ones).
5. Probes on VLA internals that run live but feed an *automatic monitor*, not a person: **SAFE** (failure score),
   **P²** and **Decoding Task Progress** (linear progress probes on pi0.5), **Lu et al. 2025** (linear probes on
   OpenVLA for object/action states, the nearest to a subtask probe), **Buurmeijer et al. 2026** (linear observers on
   pi0.5, ~1 % overhead). I found no verified paper that trains a probe for *subtask identity* specifically. This is
   based on several searches, not an exhaustive sweep.
6. Automatic timing of interventions (ThriftyDAgger, Sirius-RM, AutoIntervene) is the non-visual counterpart.

So the defensible novelty statement is the *combination*: (a) subtask-level intent of a VLA (text for pi0.5-style
models, linear-probe probabilities for silent ones like pi0 or GR00T N1) shown in the room together with the action
chunk, (b) a two-level correction (replace the subtask text vs teleoperate), and (c) using the display to time
corrections. Claiming "showing a VLA's predicted actions in MR for corrections is open" would be **wrong**; cite PHIL
and ARISE.

### What openpi / pi0.5 actually exposes (checked on GitHub, 2026-12-15)

- **README** (github.com/Physical-Intelligence/openpi): checkpoints `pi05_base`, `pi05_libero`, `pi05_droid` (plus
  pi0 / pi0-FAST). pi0.5 is "trained with knowledge insulation", and for pi0.5 "we currently only support the flow
  matching head for both" training and inference. The inference example returns only `policy.infer(example)["actions"]`.
- **Issue #647** (Sep 2025, "where is the code of high-level/low-level inference procedure in pi0.5?"): maintainer
  Karl Pertsch (kpertsch) replied that openpi does not include high-level subtask inference: "we currently only
  support action decoding in openpi". Closed as completed.
- **Issues #664** (feature request for the subtask stage, Sep 2025) and **#813** ("Can we get HL output (subtask
  language)?", Dec 2025) are **open with no maintainer answer**. #679 ("How to generate subtasks for pi0.5?") is also open.
- **Issue #701**: a user decoded subtask text from `pi05_base` with their own decoding code. It was mostly right but
  often dropped the first word(s), e.g. "to the center of the table". A later comment attributes this to reading the
  hidden state at the wrong index. This suggests the released weights carry *some* subtask-generation ability, but
  this is unofficial and unvalidated. Commenters also note that PI's subtask-annotated data and training code are not released.
- **PR #942** ("Add optional pi0.5 subtask prediction stage", opened May 2026): adds an opt-in
  `sample_actions_with_subtask()` returning actions + generated subtask tokens (JAX only). **Open, not merged**, with
  no maintainer comments. PR #1014 (another subtask attempt) was closed unmerged ("opened by mistake").
- **Readable?** Not officially. The official openpi pi0.5 runs the "implicit HL" mode (the paper's second-best
  ablation). Reading subtask text needs community code or an unmerged PR, and the quality from the released weights
  is unverified.
- **Replaceable?** By design yes, in the paper: the low level is conditioned on subtask text, and the paper even
  evaluates a human "oracle" supplying subtasks. In openpi the only text input is the prompt. Passing a corrected
  subtask as the prompt is the natural way to "replace" it, but openpi does not document or evaluate this for the
  released checkpoints (my inference, not a documented feature). Hi Robot is the published system built for exactly
  this replacement; I did not check whether its code is released.
- Consequence for the paper: write "pi0.5 *as described in its paper* predicts its subtask as text; the open openpi
  release decodes only actions (maintainer, issue #647), so in practice the subtask must be decoded with community
  code or read with a probe". That makes the probe branch relevant even for pi0.5.
