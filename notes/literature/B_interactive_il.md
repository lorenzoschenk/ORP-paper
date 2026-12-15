# B. Interactive imitation learning, learning from interventions/corrections, on-policy vs offline data

Scope: DAgger family and human-gated / robot-gated interactive IL; intervention-based fine-tuning of robot
policies and VLAs (2023-2026); DAgger-style / on-policy training of LLMs and VLMs, learning from user corrections;
evidence that open VLAs need on-site data. Every entry below was checked against a real page on 2026-12-15
(arXiv abs page unless stated). Numbers in summaries are quoted from abstracts or the paper text as noted.

---

## 1. Foundations of interactive imitation learning

### ross2011reduction
```bibtex
@inproceedings{ross2011reduction,
  title={A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning},
  author={Ross, Stephane and Gordon, Geoffrey J. and Bagnell, J. Andrew},
  booktitle={Proceedings of the 14th International Conference on Artificial Intelligence and Statistics (AISTATS)},
  year={2011},
  url={https://arxiv.org/abs/1011.0686}
}
```
Verified: arXiv:1011.0686 abs page (comments: "Appeared at the 14th International Conference on Artificial Intelligence and Statistics (AISTATS 2011)").
Summary: Introduces DAgger: train on the states the learner itself visits, label them with the expert, aggregate, retrain. Gives no-regret guarantees that remove the compounding-error problem of behaviour cloning on offline demonstrations.
Relation: The template for our loop. Our model's own (photo -> plan + point) outputs are shown, the person relabels them (accept/correct/reject), and the aggregated set is used for the next fine-tuning round. Difference: our "expert" is the user in situ, and the "action" is a symbolic plan + 2D point, not a motor command.

### zhang2017query (SafeDAgger)
```bibtex
@inproceedings{zhang2017query,
  title={Query-Efficient Imitation Learning for End-to-End Simulated Driving},
  author={Zhang, Jiakai and Cho, Kyunghyun},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={31},
  pages={2891--2897},
  year={2017},
  url={https://arxiv.org/abs/1605.06450}
}
```
Verified: arXiv:1605.06450 abs page (preprint title "Query-Efficient Imitation Learning for End-to-End Autonomous Driving"); AAAI version on ojs.aaai.org/index.php/AAAI/article/view/10857 (via search listing, DOI 10.1609/aaai.v31i1.10857).
Summary: SafeDAgger learns a safety classifier that predicts when the learner deviates from the reference policy and only queries the expert there; fewer expert queries and faster convergence in TORCS.
Relation: Early robot-gated variant: query the human only where the model is likely wrong. Relevant if we later only ask for verification on uncertain predictions.

### kelly2019hgdagger
```bibtex
@inproceedings{kelly2019hgdagger,
  title={{HG-DAgger}: Interactive Imitation Learning with Human Experts},
  author={Kelly, Michael and Sidrane, Chelsea and Driggs-Campbell, Katherine and Kochenderfer, Mykel J.},
  booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
  pages={8077--8083},
  year={2019},
  doi={10.1109/ICRA.2019.8793698},
  url={https://arxiv.org/abs/1810.02890}
}
```
Verified: arXiv:1810.02890 abs page (title, authors); ICRA 2019 venue, pages and DOI from researchr/BibBase listings found by search.
Summary: Human-gated DAgger: the human expert watches the novice and takes over only when it is unsafe; only the takeover segments are aggregated. Simulated and real driving; reported to beat DAgger and BC.
Relation: Closest classical analogue of our "correct" action: the person intervenes only where the model is wrong. Our "accept" goes further than HG-DAgger, which discards non-intervened data (see EIL / MILE / Sirius below).

### menda2019ensembledagger
```bibtex
@inproceedings{menda2019ensembledagger,
  title={{EnsembleDAgger}: A {Bayesian} Approach to Safe Imitation Learning},
  author={Menda, Kunal and Driggs-Campbell, Katherine and Kochenderfer, Mykel J.},
  booktitle={IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year={2019},
  url={https://arxiv.org/abs/1807.08364}
}
```
Verified: arXiv:1807.08364 abs page (comments: accepted to IROS 2019).
Summary: Uses ensemble disagreement as an uncertainty estimate to decide when the novice may act and when the expert takes over.
Relation: Robot-gated querying by uncertainty; a possible extension to reduce how often our user must verify.

### hoque2021lazydagger
```bibtex
@inproceedings{hoque2021lazydagger,
  title={{LazyDAgger}: Reducing Context Switching in Interactive Imitation Learning},
  author={Hoque, Ryan and Balakrishna, Ashwin and Putterman, Carl and Luo, Michael and Brown, Daniel S. and Seita, Daniel and Thananjeyan, Brijen and Novoseller, Ellen and Goldberg, Ken},
  booktitle={IEEE International Conference on Automation Science and Engineering (CASE)},
  year={2021},
  url={https://arxiv.org/abs/2104.00053}
}
```
Verified: arXiv:2104.00053 abs page (comments: IEEE CASE 2021).
Summary: Learns when to hand control to the human and keeps the human in control longer to reduce costly context switches; ~60% fewer context switches than SafeDAgger and 60% higher success on a physical fabric task.
Relation: Highlights human burden/context switching as a cost; our accept/correct/reject UI is designed so a verification is one gesture.

### hoque2021thriftydagger
```bibtex
@inproceedings{hoque2021thriftydagger,
  title={{ThriftyDAgger}: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning},
  author={Hoque, Ryan and Balakrishna, Ashwin and Novoseller, Ellen and Wilcox, Albert and Brown, Daniel S. and Goldberg, Ken},
  booktitle={Conference on Robot Learning (CoRL)},
  year={2021},
  url={https://arxiv.org/abs/2109.08273}
}
```
Verified: arXiv:2109.08273 abs page (comments: CoRL 2021 Oral).
Summary: Requests human help in novel or risky states under a budget on intervention rate; 100% execution-time success on sim and physical tasks; user study (10 participants, 3-robot fleet) improved human performance by 58% and robot performance by 80% vs the next best algorithm.
Relation: Budget-aware querying of the human; relevant to "how much human time does a useful sample cost".

### hoque2022fleetdagger (Interactive Fleet Learning)
```bibtex
@inproceedings{hoque2022fleetdagger,
  title={{Fleet-DAgger}: Interactive Robot Fleet Learning with Scalable Human Supervision},
  author={Hoque, Ryan and Chen, Lawrence Yunliang and Sharma, Satvik and Dharmarajan, Karthik and Thananjeyan, Brijen and Abbeel, Pieter and Goldberg, Ken},
  booktitle={Conference on Robot Learning (CoRL)},
  year={2022},
  url={https://arxiv.org/abs/2206.14349}
}
```
Verified: arXiv:2206.14349 abs page (comments: CoRL 2022 oral). This is the "Interactive Fleet Learning (IFL)" paper.
Summary: Formalises Interactive Fleet Learning: many robots, few remote humans, an allocation policy decides who gets help; introduces Return on Human Effort (ROHE). Up to 8.8x higher ROHE than baselines (100 simulated robots; 4 physical YuMi arms with 2 remote humans).
Relation: ROHE is a metric we could adopt: task success gained per minute of human verification. Our deployment is "fleet" in the sense of many users/headsets collecting samples.

### mandlekar2020human (IWR)
```bibtex
@article{mandlekar2020human,
  title={Human-in-the-Loop Imitation Learning using Remote Teleoperation},
  author={Mandlekar, Ajay and Xu, Danfei and Mart{\'\i}n-Mart{\'\i}n, Roberto and Zhu, Yuke and Fei-Fei, Li and Savarese, Silvio},
  journal={arXiv preprint arXiv:2012.06733},
  year={2020},
  url={https://arxiv.org/abs/2012.06733}
}
```
Verified: arXiv:2012.06733 abs page (no venue listed).
Summary: Remote teleoperation lets a human intervene during policy execution; Intervention Weighted Regression (IWR) up-weights intervention samples. Agents trained this way outperform agents trained on an equal number of samples from non-interventional demonstrators (threading, coffee-making).
Relation: Direct evidence for "same sample count, on-policy interventions > offline demonstrations", the comparison we plan (rounds vs one-batch/offline labelling). IWR's re-weighting is one option for our corrected vs accepted samples.

### spencer2020learning (Expert Intervention Learning, EIL)
```bibtex
@inproceedings{spencer2020learning,
  title={Learning from Interventions: Human-robot interaction as both explicit and implicit feedback},
  author={Spencer, Jonathan and Choudhury, Sanjiban and Barnes, Matt and Schmittle, Matthew and Chiang, Mung and Ramadge, Peter and Srinivasa, Siddhartha},
  booktitle={Robotics: Science and Systems (RSS)},
  year={2020},
  doi={10.15607/RSS.2020.XVI.055},
  url={https://roboticsproceedings.org/rss16/p055.html}
}
```
Verified: RSS XVI proceedings page roboticsproceedings.org/rss16/p055.html.
Summary: Treats both interventions (explicit) and non-interventions (implicit "this was fine") as feedback, as constraints on a value function learned with no-regret online learning; learns collision avoidance from a few hundred samples (~1 minute of expert control).
Relation: Justifies keeping our "accept" events as training signal, not only corrections: a non-correction is informative. Also motivates keeping rejects as negative information.

### spencer2021feedback
```bibtex
@article{spencer2021feedback,
  title={Feedback in Imitation Learning: The Three Regimes of Covariate Shift},
  author={Spencer, Jonathan and Choudhury, Sanjiban and Venkatraman, Arun and Ziebart, Brian and Bagnell, J. Andrew},
  journal={arXiv preprint arXiv:2102.02872},
  year={2021},
  url={https://arxiv.org/abs/2102.02872}
}
```
Verified: arXiv:2102.02872 abs page.
Summary: Explains when offline BC suffices and when interaction is needed: interactive approaches "can provably address this divergence but require repeated querying of a demonstrator"; on simple realizable benchmarks naive BC already does very well.
Relation: Important caveat for our claims: if Qwen's errors on household photos are not caused by its own outputs changing the input distribution, the advantage of on-policy rounds over offline labelling may be small. In our setting the "covariate shift" is mostly in which scenes/goals users bring and which outputs the model produces (format, wrong object), not in closed-loop state drift; we should frame and test this honestly.

### celemin2022interactive
```bibtex
@article{celemin2022interactive,
  title={Interactive Imitation Learning in Robotics: A Survey},
  author={Celemin, Carlos and P{\'e}rez-Dattari, Rodrigo and Chisari, Eugenio and Franzese, Giovanni and de Souza Rosa, Leandro and Prakash, Ravi and Ajanovi{\'c}, Zlatan and Ferraz, Marta and Valada, Abhinav and Kober, Jens},
  journal={Foundations and Trends in Robotics},
  year={2022},
  doi={10.1561/2300000072},
  url={https://arxiv.org/abs/2211.00600}
}
```
Verified: arXiv:2211.00600 abs page (related DOI 10.1561/2300000072, the Foundations and Trends in Robotics DOI prefix).
Summary: Survey of interactive IL: humans give feedback (corrections, interventions, evaluations) during execution; taxonomy of feedback types and comparison with RL.
Relation: General reference for the paradigm and its terminology (human-gated vs robot-gated, relative vs absolute corrections).

---

## 2. Learning from interventions during deployment (robots), 2023-2026

### liu2023robot (Sirius)
```bibtex
@inproceedings{liu2023robot,
  title={Robot Learning on the Job: Human-in-the-Loop Autonomy and Learning During Deployment},
  author={Liu, Huihan and Nasiriany, Soroush and Zhang, Lance and Bao, Zhiyao and Zhu, Yuke},
  booktitle={Robotics: Science and Systems (RSS)},
  year={2023},
  url={https://arxiv.org/abs/2211.08416}
}
```
Verified: arXiv:2211.08416 abs page (RSS 2023).
Summary: Sirius: robot and human share control during deployment; data are labelled by who acted (robot, intervention, pre-intervention) and re-weighted for policy updates; memory management keeps the buffer small. ~8% (sim) and ~27% (real) higher success than SOTA, ~2x faster convergence, 85% less memory.
Relation: Closest robot analogue to our "learn on the job" story (deployment = data collection). Its role-based weighting (intervention samples up, pre-intervention samples down) maps to our accepted / corrected / rejected samples.

### liu2024multitask (Sirius-Fleet)
```bibtex
@inproceedings{liu2024multitask,
  title={Multi-Task Interactive Robot Fleet Learning with Visual World Models},
  author={Liu, Huihan and Zhang, Yu and Betala, Vaarij and Zhang, Evan and Liu, James and Ding, Crystal and Zhu, Yuke},
  booktitle={Conference on Robot Learning (CoRL)},
  year={2024},
  url={https://arxiv.org/abs/2410.22689}
}
```
Verified: arXiv:2410.22689 abs page (Proceedings of CoRL 2024); PMLR v270 page found by search.
Summary: A visual world model + anomaly predictors monitor a multi-task policy fleet and ask for human help when failure is predicted; policy and predictors are fine-tuned on deployment data, so fewer human requests are needed over time (RoboCasa, MUTEX).
Relation: Multi-round improvement with decreasing human effort, the curve we want to show across fine-tuning rounds (correction rate should fall per round).

### hoque2024intervengen
```bibtex
@article{hoque2024intervengen,
  title={{IntervenGen}: Interventional Data Generation for Robust and Data-Efficient Robot Imitation Learning},
  author={Hoque, Ryan and Mandlekar, Ajay and Garrett, Caelan and Goldberg, Ken and Fox, Dieter},
  journal={arXiv preprint arXiv:2405.01472},
  year={2024},
  url={https://arxiv.org/abs/2405.01472}
}
```
Verified: arXiv:2405.01472 abs page.
Summary: Automatically multiplies a small number of human interventions into many synthetic corrective samples; "increase policy robustness by up to 39x with only 10 human interventions".
Relation: Shows how valuable each intervention is; suggests augmenting our few corrected samples (e.g. reusing a corrected plan across nearby frames).

### jiang2024transic
```bibtex
@inproceedings{jiang2024transic,
  title={{TRANSIC}: Sim-to-Real Policy Transfer by Learning from Online Correction},
  author={Jiang, Yunfan and Wang, Chen and Zhang, Ruohan and Wu, Jiajun and Fei-Fei, Li},
  booktitle={Conference on Robot Learning (CoRL)},
  year={2024},
  url={https://arxiv.org/abs/2405.10315}
}
```
Verified: arXiv:2405.10315 abs page (comments: CoRL 2024, Munich); PMLR v270 page via search.
Summary: Sim-trained policies are deployed on the real robot; humans intervene by teleoperation; the corrections train a residual policy. Succeeds on contact-rich furniture assembly; abstract gives no numbers.
Relation: Online human correction closing a domain gap (sim -> real). Our gap: web-pretrained VLM -> this user's home through a headset camera.

### luo2024rlif
```bibtex
@inproceedings{luo2024rlif,
  title={{RLIF}: Interactive Imitation Learning as Reinforcement Learning},
  author={Luo, Jianlan and Dong, Perry and Zhai, Yuexiang and Ma, Yi and Levine, Sergey},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2024},
  url={https://arxiv.org/abs/2311.12996}
}
```
Verified: arXiv:2311.12996 abs page (ICLR 2024).
Summary: Uses the intervention event itself as a (negative) reward and runs off-policy RL, so the intervening human need not be optimal; strongly outperforms DAgger-like approaches, most when experts are suboptimal.
Relation: Our users are non-experts whose corrections may be imperfect; RLIF argues the intervention signal (here: "reject"/"correct" happened) is useful even when the correction itself is not optimal. A possible later training objective (preference/RL on reject events).

### luo2025precise (HIL-SERL)
```bibtex
@article{luo2025precise,
  title={Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning},
  author={Luo, Jianlan and Xu, Charles and Wu, Jeffrey and Levine, Sergey},
  journal={Science Robotics},
  volume={10},
  number={105},
  pages={eads5033},
  year={2025},
  note={arXiv:2410.21845},
  url={https://arxiv.org/abs/2410.21845}
}
```
Verified: arXiv:2410.21845 abs page (title, authors). Science Robotics 10(105) eads5033 (DOI 10.1126/scirobotics.ads5033) from citations found by search; science.org returned 403, so the journal metadata is second-hand.
Summary: Vision-based RL with human demonstrations and corrections during training; near-perfect success in 1-2.5 h of real training, average 2x success over IL baselines and prior RL, 1.8x faster execution.
Relation: Human corrections during training as the key to sample efficiency, for a low-level policy; supports the claim that corrections in the loop beat offline data alone.

### korkmaz2025mile
```bibtex
@inproceedings{korkmaz2025mile,
  title={{MILE}: Model-based Intervention Learning},
  author={Korkmaz, Yigit and B{\i}y{\i}k, Erdem},
  booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
  year={2025},
  url={https://arxiv.org/abs/2502.13519}
}
```
Verified: arXiv:2502.13519 abs page (comments: accepted to ICRA); project page liralab.usc.edu/mile.
Summary: Models when and how a human intervenes (probit model) so that also the non-intervened steps teach the policy; learns from "just a handful of expert interventions".
Relation: Same point as EIL: steps the human let pass carry information. Supports training on accepted samples too, and explicitly modelling the decision to correct.

### lee2025diffdagger
```bibtex
@inproceedings{lee2025diffdagger,
  title={{Diff-DAgger}: Uncertainty Estimation with Diffusion Policy for Robotic Manipulation},
  author={Lee, Sung-Wook and Kang, Xuhui and Kuo, Yen-Ling},
  booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
  year={2025},
  url={https://arxiv.org/abs/2410.14868}
}
```
Verified: arXiv:2410.14868 abs page (comments: accepted to ICRA 2025).
Summary: Robot-gated DAgger for diffusion policies using the diffusion loss as the query signal; 39.0% better failure prediction, 20.6% higher completion, 7.8x less wall-clock time (abstract v4).
Relation: Robot-gated querying for generative policies; analogous future option of asking for verification only when the VLM is uncertain.

### xu2025compliant (CR-DAgger)
```bibtex
@inproceedings{xu2025compliant,
  title={Compliant Residual {DAgger}: Improving Real-World Contact-Rich Manipulation with Human Corrections},
  author={Xu, Xiaomeng and Hou, Yifan and Xin, Chendong and Liu, Zeyi and Song, Shuran},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2025},
  url={https://arxiv.org/abs/2506.16685}
}
```
Verified: arXiv:2506.16685 abs page (authors from v5); NeurIPS 2025 proceedings page found by search (proceedings.neurips.cc ... cbf883a7...).
Summary: A compliant interface lets humans correct a running policy gently (without stopping it) and a residual policy learns from the corrections; base policy success up "by 64% on four challenging tasks" with "minimal correction data", outperforming both retraining-from-scratch and finetuning.
Relation: The design of the correction interface matters (non-disruptive, in-place corrections). Our drag-the-point / pick-another-subtask is a non-disruptive correction of a VLM output. Its "retrain vs finetune vs residual" comparison parallels our "how to use the corrections" question.

### hu2025rac
```bibtex
@article{hu2025rac,
  title={{RaC}: Robot Learning for Long-Horizon Tasks by Scaling Recovery and Correction},
  author={Hu, Zheyuan and Wu, Robyn and Enock, Naveen and Li, Jasmine and Kadakia, Riya and Erickson, Zackory and Kumar, Aviral},
  journal={arXiv preprint arXiv:2509.07953},
  year={2025},
  url={https://arxiv.org/abs/2509.07953}
}
```
Verified: arXiv:2509.07953 abs page and HTML v1.
Summary: After IL pre-training, a "mid-training" phase collects human interventions with a fixed protocol: recover to an in-distribution state, then correct the sub-task. Abstract: beats prior SOTA "using 10x less data collection time and samples"; on shirt hanging, 5 h of RaC data reach 78.3% vs 75.0% for ~89 h (5345 demos) of expert demos (ALOHA Unleashed); text claims at least 2x data efficiency vs batched data collection, and consistently better than HG-DAgger.
Relation: The strongest recent quantitative evidence that on-policy corrections beat batched expert data per hour. Its "batched collection" baseline corresponds to our planned one-batch baseline. Its finding that HG-DAgger intervention data has skewed recovery:correction ratios (1:3, 1:10) is a pitfall to check in our data (what kind of corrections users make).

### chen2025conrft
```bibtex
@inproceedings{chen2025conrft,
  title={{ConRFT}: A Reinforced Fine-tuning Method for {VLA} Models via Consistency Policy},
  author={Chen, Yuhui and Tian, Shuai and Liu, Shugao and Zhou, Yingting and Li, Haoran and Zhao, Dongbin},
  booktitle={Robotics: Science and Systems (RSS)},
  year={2025},
  url={https://arxiv.org/abs/2502.05450}
}
```
Verified: arXiv:2502.05450 abs page; RSS 2025 program page (roboticsconference.org/2025/program/papers/19) and roboticsproceedings.org/rss21/p019 via search.
Summary: Offline BC+Q-learning from few demos, then online fine-tuning of a VLA with human interventions; 96.3% average success on eight real tasks within 45-90 min of online fine-tuning, 144% improvement over prior supervised methods.
Relation: Human-intervention fine-tuning of a generalist VLA on site; the VLA analogue of our VLM loop and of our future-work robot extension.

### wang2025genie (Genie Centurion)
```bibtex
@article{wang2025genie,
  title={Genie Centurion: Accelerating Scalable Real-World Robot Training with Human Rewind-and-Refine Guidance},
  author={Wang, Wenhao and Song, Jianheng and Liu, Chiming and others},
  journal={arXiv preprint arXiv:2505.18793},
  year={2025},
  url={https://arxiv.org/abs/2505.18793}
}
```
Verified: arXiv:2505.18793 abs page (16 authors, first three as above).
Summary: DAgger-style data collection: when the policy fails, the operator rewinds and refines; "up to 40% higher task success rates than state-of-the-art data collection methods" and "comparable performance using less than half the data".
Relation: Another data point for "intervention-based collection ~2x more data-efficient than plain collection"; also a scalable data-collection framing like our data collection mode.

### jin2025dualactor
```bibtex
@article{jin2025dualactor,
  title={Dual-Actor Fine-Tuning of {VLA} Models: A Talk-and-Tweak Human-in-the-Loop Approach},
  author={Jin, Piaopiao and Wang, Qi and Sun, Guokang and Cai, Ziwen and He, Pinjia and You, Yangwei},
  journal={arXiv preprint arXiv:2509.13774},
  year={2025},
  url={https://arxiv.org/abs/2509.13774}
}
```
Verified: arXiv:2509.13774 abs page.
Summary: Human-in-the-loop RL fine-tuning of a VLA where physical corrections ("tweak") are turned into language commands ("talk") for a refinement actor; 100% success on three tasks within 101 min of online fine-tuning.
Relation: Pairs corrections with language, like our subtask-level corrections; robot side.

### pi2025pistar06 (pi*0.6 / RECAP)
```bibtex
@article{pi2025pistar06,
  title={$\pi^{*}_{0.6}$: a {VLA} That Learns From Experience},
  author={{Physical Intelligence} and Amin, Ali and Aniceto, Raichelle and Balakrishna, Ashwin and others},
  journal={arXiv preprint arXiv:2511.14759},
  year={2025},
  url={https://arxiv.org/abs/2511.14759}
}
```
Verified: arXiv:2511.14759 abs page ("Physical Intelligence and 55 other authors").
Summary: RECAP (RL with Experience and Corrections via Advantage-conditioned Policies) trains a VLA on "demonstrations, data from on-policy collection, and expert teleoperated interventions provided during autonomous execution"; on hard tasks it "more than doubles task throughput and roughly halves the task failure rate" (laundry, box assembly, espresso).
Relation: State-of-the-art industrial evidence that corrections during deployment are part of the recipe for generalist models. Our VLM-level loop is the high-level-planner counterpart; teleop takeover on a VLA is our future work.

### han2026dexhil
```bibtex
@article{han2026dexhil,
  title={{DexHiL}: A Human-in-the-Loop Framework for Vision-Language-Action Model Post-Training in Dexterous Manipulation},
  author={Han, Yifan and Chen, Zhongxi and Zhao, Yuxuan and Xu, Congsheng and Shao, Yanming and Peng, Yichuan and Mu, Yao and Lian, Wenzhao},
  journal={arXiv preprint arXiv:2603.09121},
  year={2026},
  url={https://arxiv.org/abs/2603.09121}
}
```
Verified: arXiv:2603.09121 abs page.
Summary: Online DAgger-style post-training of a dexterous VLA with intervention-aware data sampling; "outperforming standard offline-only fine-tuning baselines by an average of 25% in success rates".
Relation: Direct "online human-in-the-loop vs offline-only fine-tuning" comparison for VLAs, the same comparison we want for a VLM planner/pointer.

### li2026handinloop (HandITL)
```bibtex
@article{li2026handinloop,
  title={Hand-in-the-Loop: Improving {VLA} Policies for Dexterous Manipulation via Seamless Hand-Arm Intervention},
  author={Li, Zhuohang and Huang, Liqun and Xu, Wei and Zhu, Zhengming and Lin, Nie and Ma, Xiao and Sheng, Xinjun and Wen, Ruoshi},
  journal={arXiv preprint arXiv:2605.15157},
  year={2026},
  url={https://arxiv.org/abs/2605.15157}
}
```
Verified: arXiv:2605.15157 abs page.
Summary: Seamless takeover interface for dexterous VLAs (99.8% less intervention jitter than direct teleop takeover); policies trained on its correction data "outperform those trained with standard teleoperation data by 19% on average across three long-horizon dexterous tasks" (data budgets not stated in the abstract).
Relation: Recent evidence that correction data beat standard teleop data; relevant to the robot-takeover future work.

---

## 3. Corrections at the level of language / high-level plans

### shi2024yell (YAY Robot)
```bibtex
@article{shi2024yell,
  title={Yell At Your Robot: Improving On-the-Fly from Language Corrections},
  author={Shi, Lucy Xiaoyang and Hu, Zheyuan and Zhao, Tony Z. and Sharma, Archit and Pertsch, Karl and Luo, Jianlan and Levine, Sergey and Finn, Chelsea},
  journal={arXiv preprint arXiv:2403.12910},
  year={2024},
  url={https://arxiv.org/abs/2403.12910}
}
```
Verified: arXiv:2403.12910 abs page (no venue listed on arXiv).
Summary: Hierarchical policy whose high-level language-instruction policy is corrected by humans' verbal corrections at run time; the corrections are then used to fine-tune the high-level policy, improving long-horizon tasks without extra teleoperation.
Relation: The closest prior work to our idea: DAgger-style correction of the *high-level* (language/subtask) policy, with the corrections becoming training data. Differences: a robot executes, corrections are spoken; we correct a VLM's subtask list and 2D point through MR, and a person executes.

### belkhale2024rth
```bibtex
@article{belkhale2024rth,
  title={{RT-H}: Action Hierarchies Using Language},
  author={Belkhale, Suneel and Ding, Tianli and Xiao, Ted and Sermanet, Pierre and Vuong, Quon and Tompson, Jonathan and Chebotar, Yevgen and Dwibedi, Debidatta and Sadigh, Dorsa},
  journal={arXiv preprint arXiv:2403.01823},
  year={2024},
  url={https://arxiv.org/abs/2403.01823}
}
```
Verified: arXiv:2403.01823 abs page.
Summary: Predicts intermediate "language motions" before actions; humans can intervene in language, and policies that learn from language interventions "outperform methods that learn from teleoperated interventions".
Relation: Evidence that corrections at a symbolic/language level are cheaper and more effective than low-level corrections, which supports correcting a VLM's plan + point rather than motor actions.

### shi2025hirobot
```bibtex
@inproceedings{shi2025hirobot,
  title={Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models},
  author={Shi, Lucy Xiaoyang and Ichter, Brian and Equi, Michael and others},
  booktitle={International Conference on Machine Learning (ICML)},
  year={2025},
  url={https://arxiv.org/abs/2502.19417}
}
```
Verified: arXiv:2502.19417 abs page (comments: accepted at ICML 2025; 15 authors).
Summary: A high-level VLM reasons over prompts and user feedback and emits the next language step for a low-level VLA; handles mid-task corrections ("that's not trash").
Relation: Same architecture split as ours (VLM high-level planner; executor below). In Hi Robot user corrections are handled at inference, not used for DAgger-style retraining.

---

## 4. On-policy / DAgger-style training and learning from corrections in LLMs and VLMs

### agarwal2024onpolicy (GKD)
```bibtex
@inproceedings{agarwal2024onpolicy,
  title={On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes},
  author={Agarwal, Rishabh and Vieillard, Nino and Zhou, Yongchao and Stanczyk, Piotr and Ramos, Sabela and Geist, Matthieu and Bachem, Olivier},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2024},
  url={https://arxiv.org/abs/2306.13649}
}
```
Verified: arXiv:2306.13649 abs page (ICLR 2024).
Summary: Generalized Knowledge Distillation trains the student on its own generated sequences with teacher feedback, fixing the "distribution mismatch between output sequences seen during training and those generated by the student during inference".
Relation: The LLM version of DAgger with a model teacher; our loop is the same idea with a human teacher who labels the model's own outputs.

### lu2025onpolicy (Thinking Machines blog)
```bibtex
@article{lu2025onpolicy,
  title={On-Policy Distillation},
  author={Lu, Kevin and {Thinking Machines Lab}},
  journal={Thinking Machines Lab: Connectionism},
  year={2025},
  doi={10.64434/tml.20251026},
  url={https://thinkingmachines.ai/blog/on-policy-distillation/}
}
```
Verified: blog page thinkingmachines.ai/blog/on-policy-distillation (dated 27 Oct 2025; BibTeX given on the page).
Summary: Empirical case for on-policy distillation of LLMs: from a 400K-prompt SFT checkpoint (60% AIME'24), ~150 on-policy steps reach 70%, ~9-30x less compute than extending off-policy SFT; at LoRA rank 32 the gap to full fine-tuning shrinks from 13% (SFT) to 6% (on-policy).
Relation: Non-peer-reviewed but widely cited quantitative evidence that labelling the model's own outputs is far more sample/compute-efficient than more off-policy data; relevant because we fine-tune a small (4B) model, probably with LoRA.

### choudhury2025better (LEAP)
```bibtex
@inproceedings{choudhury2025better,
  title={Better than Your Teacher: {LLM} Agents that learn from Privileged {AI} Feedback},
  author={Choudhury, Sanjiban and Sodhi, Paloma},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2025},
  url={https://arxiv.org/abs/2410.05434}
}
```
Verified: ICLR 2025 proceedings page and arXiv:2410.05434 (via search listing; project page leap-llm.github.io).
Summary: Iterative DAgger-style fine-tuning of LLM agents: a privileged teacher corrects the student's own trajectories, then SFT/DPO; Llama3-8B surpasses gpt-4o on ALFWorld (91.8% vs 65.7%). Shows the corrections must stay "realizable" for the student.
Relation: DAgger for LLM agents in rounds, with clear gains over BC on teacher demonstrations. Their realizability point applies to us: user corrections must be something the VLM can predict from the photo.

### yang2024embodied (EMMA)
```bibtex
@inproceedings{yang2024embodied,
  title={Embodied Multi-Modal Agent trained by an {LLM} from a Parallel {TextWorld}},
  author={Yang, Yijun and Zhou, Tianyi and Li, Kanxue and Tao, Dapeng and Li, Lusong and Shen, Li and He, Xiaodong and Jiang, Jing and Shi, Yuhui},
  booktitle={IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2024},
  url={https://arxiv.org/abs/2311.16714}
}
```
Verified: arXiv:2311.16714 abs page (comments: accepted to CVPR 2024).
Summary: Trains a VLM agent in a visual household environment with a DAgger-DPO algorithm, an LLM expert in a parallel text world correcting the VLM's actions; 20-70% higher success than SOTA VLM agents on ALFWorld.
Relation: DAgger applied to a VLM household-task agent, with an LLM teacher; ours uses a human teacher in a real home through MR.

### yu2024rlhfv
```bibtex
@inproceedings{yu2024rlhfv,
  title={{RLHF-V}: Towards Trustworthy {MLLMs} via Behavior Alignment from Fine-grained Correctional Human Feedback},
  author={Yu, Tianyu and Yao, Yuan and Zhang, Haoye and He, Taiwen and Han, Yifeng and Cui, Ganqu and Hu, Jinyi and Liu, Zhiyuan and Zheng, Hai-Tao and Sun, Maosong and Chua, Tat-Seng},
  booktitle={IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2024},
  url={https://arxiv.org/abs/2312.00849}
}
```
Verified: arXiv:2312.00849 abs page (accepted to CVPR 2024).
Summary: Humans correct hallucinated segments of an MLLM's own responses; dense DPO on these corrections. With 1.4k annotated samples it cuts the hallucination rate by 34.8%, beating LLaVA-RLHF trained on 10k samples.
Relation: Strong VLM evidence that corrections of the model's own outputs are very data-efficient (1.4k corrected > 10k preference labels). Supports training on our corrected (photo, subtask-list) pairs, including corrected/original pairs for preference training.

### hancock2019learning
```bibtex
@inproceedings{hancock2019learning,
  title={Learning from Dialogue after Deployment: Feed Yourself, Chatbot!},
  author={Hancock, Braden and Bordes, Antoine and Mazar{\'e}, Pierre-Emmanuel and Weston, Jason},
  booktitle={Annual Meeting of the Association for Computational Linguistics (ACL)},
  year={2019},
  url={https://arxiv.org/abs/1901.05415}
}
```
Verified: arXiv:1901.05415 abs page (accepted to ACL 2019).
Summary: A deployed chatbot detects when a conversation goes badly, asks the user for the right response, and adds it as a training example; improves regardless of the amount of traditional supervision.
Relation: Early "learning after deployment from user feedback" for language models; same deployment-as-data-collection logic as our data collection mode.

### chen2024retrospective (RESPECT)
```bibtex
@article{chen2024retrospective,
  title={Retrospective Learning from Interactions},
  author={Chen, Zizhao and Gul, Mustafa Omer and Chen, Yiwei and Geng, Gloria and Wu, Anne and Artzi, Yoav},
  journal={arXiv preprint arXiv:2410.13852},
  year={2024},
  url={https://arxiv.org/abs/2410.13852}
}
```
Verified: arXiv:2410.13852 abs page.
Summary: A multimodal LLM deployed in a reference game learns over rounds from implicit feedback signals in thousands of human interactions; task completion rises "from 31% to 82%" with no external annotation.
Relation: Multi-round deployment-time improvement of a VLM from real users, the closest LLM/VLM analogue to our round-based fine-tuning; ours uses explicit corrections, theirs implicit signals.

### gao2024aligning (PRELUDE / CIPHER)
```bibtex
@inproceedings{gao2024aligning,
  title={Aligning {LLM} Agents by Learning Latent Preference from User Edits},
  author={Gao, Ge and Taymanov, Alexey and Salinas, Eduardo and Mineiro, Paul and Misra, Dipendra},
  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},
  year={2024},
  url={https://arxiv.org/abs/2404.15269}
}
```
Verified: arXiv:2404.15269 and NeurIPS 2024 poster page (via search listing; Microsoft Research publication page).
Summary: Learns from users' edits of agent outputs: infers a latent preference description from edit history and uses it in the prompt (no fine-tuning); minimises edit cost on summarisation/email writing.
Relation: User edits of model outputs as a learning signal, the text analogue of our drag-the-point / edit-the-plan corrections; they adapt by prompting, we by fine-tuning.

---

## 5. Pitfalls of human-in-the-loop labelling (accept / anchoring bias)

### berzak2016anchoring
```bibtex
@inproceedings{berzak2016anchoring,
  title={Anchoring and Agreement in Syntactic Annotations},
  author={Berzak, Yevgeni and Huang, Yan and Barbu, Andrei and Korhonen, Anna and Katz, Boris},
  booktitle={Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  year={2016},
  url={https://arxiv.org/abs/1605.04481}
}
```
Verified: arXiv:1605.04481 abs page (accepted at EMNLP 2016).
Summary: Annotators who correct parser output show a "clear anchoring effect" toward the model's output, which overestimates parser performance and lowers annotation quality versus annotating from scratch.
Relation: Core pitfall of our "accept" path: users verifying a model suggestion may accept near-misses, biasing data toward the model's own output and inflating measured accuracy. Motivates an audit subset labelled from scratch.

### beck2025bias
```bibtex
@article{beck2025bias,
  title={Bias in the Loop: How Humans Evaluate {AI}-Generated Suggestions},
  author={Beck, Jacob and Eckman, Stephanie and Kern, Christoph and Kreuter, Frauke},
  journal={arXiv preprint arXiv:2509.08514},
  year={2025},
  url={https://arxiv.org/abs/2509.08514}
}
```
Verified: arXiv:2509.08514 abs page.
Summary: Randomised experiment with 2,784 participants: requiring corrections for flagged AI errors reduced engagement and *increased* acceptance of incorrect suggestions; people favourable to automation over-relied on suggestions.
Relation: Evidence that making correction costly raises false accepts. Our UI should make correction as cheap as accepting, and we should measure false-accept rate.

---

## 6. Open VLAs and the need for on-site data

### kim2024openvla
```bibtex
@article{kim2024openvla,
  title={{OpenVLA}: An Open-Source Vision-Language-Action Model},
  author={Kim, Moo Jin and Pertsch, Karl and Karamcheti, Siddharth and Xiao, Ted and Balakrishna, Ashwin and Nair, Suraj and Rafailov, Rafael and Foster, Ethan and Lam, Grace and Sanketi, Pannag and Vuong, Quan and Kollar, Thomas and Burchfiel, Benjamin and Tedrake, Russ and Sadigh, Dorsa and Levine, Sergey and Liang, Percy and Finn, Chelsea},
  journal={arXiv preprint arXiv:2406.09246},
  year={2024},
  url={https://arxiv.org/abs/2406.09246}
}
```
Verified: arXiv:2406.09246 abs page and HTML v3 (Sec. 5.1, 5.2, 6). (Published at CoRL 2024 per common citation; not shown on the arXiv page, so left as arXiv.)
Summary: 7B open VLA trained on 970k Open X-Embodiment episodes; evaluated "out-of-the-box" on two embodiments and fine-tuned (incl. LoRA) to new setups.
Relation: Motivation: adaptation to new setups is done by fine-tuning on target data.

### team2024octo
```bibtex
@article{team2024octo,
  title={Octo: An Open-Source Generalist Robot Policy},
  author={{Octo Model Team} and Ghosh, Dibya and Walke, Homer and Pertsch, Karl and others},
  journal={arXiv preprint arXiv:2405.12213},
  year={2024},
  url={https://arxiv.org/abs/2405.12213}
}
```
Verified: arXiv:2405.12213 abs page.
Summary: Open transformer generalist policy trained on Open X-Embodiment data, designed to be fine-tuned to new sensors and action spaces.
Relation: Motivation (generalist policies are meant to be adapted with target-domain data).

### black2024pi0
```bibtex
@inproceedings{black2024pi0,
  title={$\pi_0$: A Vision-Language-Action Flow Model for General Robot Control},
  author={Black, Kevin and Brown, Noah and Driess, Danny and Esmail, Adnan and Equi, Michael and Finn, Chelsea and Fusai, Niccolo and Groom, Lachy and Hausman, Karol and Ichter, Brian and others},
  booktitle={Robotics: Science and Systems (RSS)},
  year={2025},
  url={https://arxiv.org/abs/2410.24164}
}
```
Verified: arXiv:2410.24164 abs page (comments: "Published in RSS 2025"; 24 authors).
Summary: Flow-matching VLA on a PaliGemma backbone; evaluated zero-shot, on language following, and on acquiring new skills via fine-tuning (pre-train / post-train recipe).
Relation: Motivation: the pi0 recipe itself relies on post-training with task data for hard/new tasks.

### pi2025pi05
```bibtex
@article{pi2025pi05,
  title={$\pi_{0.5}$: a Vision-Language-Action Model with Open-World Generalization},
  author={{Physical Intelligence} and Black, Kevin and Brown, Noah and Darpinian, James and others},
  journal={arXiv preprint arXiv:2504.16054},
  year={2025},
  url={https://arxiv.org/abs/2504.16054}
}
```
Verified: arXiv:2504.16054 abs page.
Summary: Co-trained VLA that cleans kitchens/bedrooms "in entirely new homes"; knowledge transfer from heterogeneous data "is essential for effective generalization".
Relation: Counter-evidence to keep in mind: pi0.5 shows some zero-shot home generalization, but only through co-training on large heterogeneous data; it is not a claim that open models without such data work zero-shot.

### shukor2025smolvla
```bibtex
@article{shukor2025smolvla,
  title={{SmolVLA}: A Vision-Language-Action Model for Affordable and Efficient Robotics},
  author={Shukor, Mustafa and Aubakirova, Dana and Capuano, Francesco and Kooijmans, Pepijn and Palma, Steven and Zouitine, Adil and Aractingi, Michel and Pascal, Caroline and Russi, Martino and Marafioti, Andres and Alibert, Simon and Cord, Matthieu and Wolf, Thomas and Cadene, Remi},
  journal={arXiv preprint arXiv:2506.01844},
  year={2025},
  url={https://arxiv.org/abs/2506.01844}
}
```
Verified: arXiv:2506.01844 abs page.
Summary: Small (consumer-GPU) VLA trained on community LeRobot datasets.
Relation: Cite as an open VLA typically fine-tuned on the user's own robot data; its abstract makes no explicit zero-shot-failure statement.

### kim2025finetuning (OpenVLA-OFT)
```bibtex
@inproceedings{kim2025finetuning,
  title={Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success},
  author={Kim, Moo Jin and Finn, Chelsea and Liang, Percy},
  booktitle={Robotics: Science and Systems (RSS)},
  year={2025},
  url={https://arxiv.org/abs/2502.19645}
}
```
Verified: arXiv:2502.19645 abs page (comments: RSS 2025).
Summary: Fine-tuning recipe (parallel decoding, action chunking, continuous actions, L1) raising OpenVLA on LIBERO from 76.5% to 97.1%, ~26x throughput.
Relation: The clearest citable sentence for our motivation (see Section C below).

### zhou2025liberopro
```bibtex
@article{zhou2025liberopro,
  title={{LIBERO-PRO}: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization},
  author={Zhou, Xueyang and Xu, Yangming and Tie, Guiyao and Chen, Yongchao and Zhang, Guowen and Chu, Duanfeng and Zhou, Pan and Sun, Lichao},
  journal={arXiv preprint arXiv:2510.03827},
  year={2025},
  url={https://arxiv.org/abs/2510.03827}
}
```
Verified: arXiv:2510.03827 abs page.
Summary: Perturbs objects, initial states, instructions and environments in LIBERO; models with >90% standard accuracy collapse to 0.0%, attributed to memorising trajectories/layouts.
Relation: Evidence that fine-tuned VLAs do not transfer to modest scene changes, i.e. each new setup needs its own data.

### fei2025liberoplus
```bibtex
@article{fei2025liberoplus,
  title={{LIBERO-Plus}: In-depth Robustness Analysis of Vision-Language-Action Models},
  author={Fei, Senyu and Wang, Siyin and Shi, Junhao and others},
  journal={arXiv preprint arXiv:2510.13626},
  year={2025},
  url={https://arxiv.org/abs/2510.13626}
}
```
Verified: arXiv:2510.13626 abs page (13 authors).
Summary: Systematic perturbations (camera viewpoint, robot initial state, language, etc.); performance drops "from 95% to below 30% under modest perturbations"; models "tend to ignore language instructions completely".
Relation: Motivation for on-site adaptation and for a human-checked high-level plan (since low-level VLAs barely use language).

### wang2025vlatest
```bibtex
@article{wang2025vlatest,
  title={{VLATest}: Testing and Evaluating Vision-Language-Action Models for Robotic Manipulation},
  author={Wang, Zhijie and Zhou, Zhehua and Song, Jiayang and Huang, Yuheng and Shu, Zhan and Ma, Lei},
  journal={Proceedings of the ACM on Software Engineering},
  volume={2},
  number={FSE},
  year={2025},
  doi={10.1145/3729343},
  url={https://arxiv.org/abs/2409.12894}
}
```
Verified: arXiv:2409.12894 abs page (comments: to appear in FSE '25, Article FSE073; DOI 10.1145/3729343).
Summary: Fuzzing 7 VLAs over 18,604 generated ManiSkill2 scenes; "current VLA models lack the robustness necessary for practical deployment".
Relation: Motivation statement on VLA robustness.

### wang2025evaluating (pi0 in the wild)
```bibtex
@misc{wang2025evaluating,
  title={Evaluating $\pi_0$ in the Wild: Strengths, Problems, and the Future of Generalist Robot Policies},
  author={Wang, Jie and Leonard, Matthew and Daniilidis, Kostas and Jayaraman, Dinesh and Hu, Edward S.},
  howpublished={GRASP Lab, University of Pennsylvania, project page},
  year={2025},
  url={https://penn-pal-lab.github.io/Pi0-Experiment-in-the-Wild}
}
```
Verified: project page penn-pal-lab.github.io/Pi0-Experiment-in-the-Wild (no arXiv or venue shown on the page; one search snippet mentions CoRL 2025 but I could not confirm it).
Summary: 300+ trials of pi0-FAST-DROID out of the box in a new kitchen: 42.3% average progress; several tasks at 0% (novel glass teapot, unseen background, espresso machine); "20 - 50 % success on simple tasks straight out of the box".
Relation: The most direct real-world zero-shot evidence for our motivation; a blog-style evaluation, so cite with care.

---

## Closing analysis

### (a) On-policy corrections vs offline data: what the evidence says

- **Theory.** DAgger (ross2011reduction) turns the quadratic-in-horizon error of BC into a linear one by labelling learner-visited states. Spencer et al. (spencer2021feedback) qualify this: interaction "can provably address this divergence but require[s] repeated querying", and on simple realizable benchmarks plain BC already does very well. So the gain from on-policy data depends on how much the model's own outputs shift the data it sees.
- **Equal-sample comparisons (robots).** IWR: interventional agents beat agents trained on an equal number of non-interventional demonstrator samples (no numbers in abstract). RaC: "10x less data collection time and samples" than the prior SOTA; shirt hanging 78.3% from 5 h of recovery/correction data vs 75.0% from ~89 h (5345 demos) of expert demos; at least 2x data efficiency vs batched collection; better than HG-DAgger. Genie Centurion: up to +40% success and comparable performance with "less than half the data". DexHiL: +25% average success vs offline-only fine-tuning. HandITL: +19% vs standard teleop data. CR-DAgger: +64% over the base policy with minimal correction data, better than retraining or fine-tuning. IntervenGen: robustness up to 39x with 10 interventions. Sirius: +8% (sim), +27% (real), ~2x faster convergence. EIL: collision avoidance from a few hundred samples (~1 min expert control).
- **RL with human corrections.** HIL-SERL: ~2x success of IL baselines, 1.8x faster, near-perfect in 1-2.5 h. ConRFT: 96.3% in 45-90 min, +144% vs supervised methods. pi*0.6/RECAP: on the hardest tasks, throughput more than doubled and failure rate roughly halved with demos + on-policy data + teleop interventions.
- **Language-level corrections.** RT-H: learning from language interventions beats learning from teleoperated interventions. YAY Robot: corrections of the high-level language policy improve long-horizon tasks without extra teleop.
- **LLMs / VLMs.** RLHF-V: 1.4k corrected samples cut hallucination 34.8%, beating 10k-sample LLaVA-RLHF. Thinking Machines on-policy distillation: ~9-30x less compute than extending off-policy SFT to the same AIME score. LEAP: iterative DAgger-style correction lets Llama3-8B pass gpt-4o on ALFWorld (91.8% vs 65.7%). RESPECT: 31% -> 82% over deployment rounds. EMMA: DAgger-DPO gives +20-70% over VLM agents.
- **Caveat for our paper.** Nearly all quantitative evidence is for low-level closed-loop control, where covariate shift compounds. For a one-shot (photo -> plan + point) VLM, the DAgger argument is weaker; the likely mechanisms are (i) the data match the deployment distribution (the user's own scenes, goals, camera), and (ii) labelling the model's own output is faster than labelling from scratch, so more samples per minute. Our comparison (rounds vs one batch vs desk labelling, at equal human time and equal sample count) should separate these, and should report a ROHE-style metric (hoque2022fleetdagger).

### (b) Known pitfalls

1. **Intervention-only data is biased toward failure states.** HG-DAgger-style aggregation keeps only takeover segments; RaC measures recovery:correction ratios of 1:3 to 1:10 in conventional intervention data and argues for a balanced protocol. Sirius re-weights by who acted and down-weights pre-intervention samples. EIL and MILE show non-interventions carry information that HG-DAgger discards. For us: keep accepted samples, label each sample's source (accepted / corrected / rejected), and report the mix.
2. **Human timing and suboptimal experts.** Humans intervene late and imperfectly; RLIF is built for suboptimal interveners and uses the intervention event as the signal. Non-expert MR users may correct to a "good enough" point, not the ideal one.
3. **Accept / anchoring bias.** Berzak et al.: annotators correcting model output anchor to it, inflating measured model accuracy and lowering label quality. Beck et al. (2,784 participants): when correcting costs effort, people accept more wrong suggestions; pro-automation people over-rely. For us: a "just accept" path will contain false accepts; audit a random subset labelled independently (desk / from scratch), and do not use acceptance rate alone as accuracy.
4. **Realizability.** LEAP: corrections that use information the student cannot see hurt. A user correcting from knowledge not in the photo (e.g. what is inside a closed cupboard) gives labels the VLM cannot learn.
5. **Human burden and context switching.** LazyDAgger / ThriftyDAgger / Fleet-DAgger: the human's time and attention are the budget; measure it (time per verified sample, corrections per round).
6. **Distribution of interventions shifts across rounds.** As the model improves, the remaining corrections concentrate on rare hard cases (Sirius-Fleet: fewer requests over time). Later rounds give fewer but harder samples; evaluation sets must be fixed across rounds.

### (c) Papers supporting "open VLAs need on-site data / do not work zero-shot in new setups"

- **kim2025finetuning (OpenVLA-OFT, RSS 2025), abstract:** "VLAs struggle with novel robot setups and require fine-tuning to achieve good performance". Strongest single quote.
- **kim2024openvla (OpenVLA), Sec. 5.2:** prior works mainly evaluated VLAs "out-of-the-box", and "effective fine-tuning of VLA models to new tasks and robot setups is largely unexplored"; abstract: "we can effectively fine-tune OpenVLA for new settings". (Supports "adaptation via fine-tuning", not an explicit failure statement.)
- **team2024octo (Octo), abstract:** Octo "can be effectively finetuned to robot setups with new sensory inputs and action spaces". (Designed for fine-tuning; no explicit failure statement.)
- **black2024pi0 (pi0), abstract:** evaluated on "its ability to acquire new skills via fine-tuning". (Recipe relies on post-training.)
- **pi2025pi05 (pi0.5), abstract:** "it remains an open question how far such models can generalize in the wild". (Use carefully: pi0.5 itself does show new-home generalization.)
- **wang2025evaluating (pi0 in the wild):** pi0 reaches "20 - 50 % success on simple tasks straight out of the box"; 42.3% average progress; several tasks at 0%.
- **zhou2025liberopro (LIBERO-PRO), abstract:** models with "over 90% accuracy under the standard LIBERO evaluation" see performance that "collapses to 0.0% under our generalized setting".
- **fei2025liberoplus (LIBERO-Plus), abstract:** performance drops "from 95% to below 30% under modest perturbations"; models "tend to ignore language instructions completely".
- **wang2025vlatest (VLATest, FSE 2025), abstract:** "current VLA models lack the robustness necessary for practical deployment".
- **SmolVLA:** no explicit statement in the abstract; cite only as an open model intended to be fine-tuned on community/own data.

### (d) Novelty of DAgger-style correction of a VLM planner/pointer through a headset, with a person executing

From these searches I found no prior work that combines all of: (1) a VLM that outputs a subtask plan plus an image-space affordance point (grounded to a mask), (2) shown in place on an MR headset during real task execution, (3) verified/corrected/rejected by the person who then executes the task themselves, (4) with the verified pairs aggregated and used for round-based fine-tuning of the same VLM. Closest prior work, each missing pieces:
- **YAY Robot** (shi2024yell) and **RT-H** (belkhale2024rth): DAgger-style correction of a high-level language policy, but a robot executes and corrections are verbal/language-motion; no headset, no image-point grounding.
- **Hi Robot** (shi2025hirobot): VLM planner that takes user corrections, but at inference only (no retraining on them).
- **RLHF-V**, **RESPECT**, **PRELUDE**, **Hancock et al.**: learning from users' corrections/edits/feedback on a (V)LM's own outputs, but in chat/text/reference-game settings, not physical tasks in MR.
- **LEAP**, **EMMA**, **GKD**: DAgger for LLM/VLM agents, but with an AI teacher in simulation or text.
- Two web searches for MR/AR task-guidance systems that collect user corrections to fine-tune the VLM (Dec 2026) found AR+VLM guidance systems (e.g. an Apple Vision Pro assembly assistant that checks steps with a VLM, Vinci egocentric assistant) but none that feed user corrections back into fine-tuning. This is an absence-of-evidence claim; the AR/egocentric area review should confirm it.
So the combination looks novel. The novelty is the setting and loop (human-as-executor DAgger for a VLM planner/pointer through MR, deployment-as-data-collection), not the learning algorithm. Frame it as "bringing interactive IL / learning-from-interventions to MR task guidance", cite YAY Robot / RT-H as the nearest robot analogues and RLHF-V / RESPECT as the nearest VLM analogues.

---

## Unverified

None of the entries above are unverified. Details I could not confirm and therefore left out or flagged:
- HIL-SERL journal metadata (Science Robotics 10(105) eads5033) is from citations found by search; science.org returned 403.
- OpenVLA's CoRL 2024 venue is not on the arXiv page (left as arXiv preprint).
- "Evaluating pi0 in the Wild": venue (possibly a CoRL 2025 workshop) not confirmed; cited as a project page.
- A secondary site's claim that RaC needs "up to 10x less data" is consistent with the RaC abstract ("10x less data collection time and samples"), which is what is quoted.
