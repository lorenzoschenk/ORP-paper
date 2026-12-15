# C. VLMs/LLMs for embodied task planning, visual pointing / affordance grounding, step-completion detection, and fine-tuning on embodied data

Compiled 2026-12-15. Verification method used for every entry below:
- **arXiv**: the arXiv abstract page (`arxiv.org/abs/<id>`) was downloaded and its `citation_title`, `citation_author`, `citation_date` meta tags and the author-supplied Comments / Journal-ref fields were parsed. Author lists in the BibTeX come from those tags: full list for 8 or fewer authors, otherwise the first 5 followed by `and others`.
- **Venue**: given as `booktitle` / `journal` only if it was confirmed on a proceedings page (PMLR, CVF Open Access, ICLR / NeurIPS proceedings, mlanthology), on the publisher or lab page, or in the arXiv Comments / Journal-ref field written by the authors. Where none of these confirmed a venue, the entry is cited as an arXiv preprint.
- Numbers quoted in summaries come from the arXiv abstract or, where marked "(paper)", from the arXiv HTML full text (checked with WebFetch).

Groups: (1) LLM/VLM task planning, (2) embodied VLM foundation models, (3) pointing / spatial affordance VLMs, (4) affordance datasets and grounding, (5) success / failure / progress detection, (6) egocentric planning and assistance benchmarks, (7) segmentation, (8) base VLMs and efficient fine-tuning, (9) learning from human corrections, (10) AR task-guidance systems (closest applied work).

---

## 1. LLM / VLM task planning

```bibtex
@inproceedings{ahn2022saycan,
  title     = {Do As I Can, Not As I Say: Grounding Language in Robotic Affordances},
  author    = {Ahn, Michael and Brohan, Anthony and Brown, Noah and Chebotar, Yevgen and Cortes, Omar and others},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {205},
  year      = {2022},
  url       = {https://arxiv.org/abs/2204.01691}
}
```
Verified: arXiv 2204.01691 abs page (45 authors, first Michael Ahn); CoRL 2022 confirmed on PMLR v205 PDF (note: PMLR files it under `ichter23a`, i.e. with Brian Ichter listed first; arXiv lists Ahn first).
Summary: An LLM proposes candidate skills, and a learned value function (affordance) scores whether each skill is feasible in the current state; the product selects the next step of a long-horizon instruction on a mobile manipulator.
Relation: The original "LLM plans subtasks, grounded in what is feasible here" paper. Our planner does this in one VLM call from the image, and the human, not a value function, closes the feasibility loop.

```bibtex
@inproceedings{huang2022inner,
  title     = {Inner Monologue: Embodied Reasoning through Planning with Language Models},
  author    = {Huang, Wenlong and Xia, Fei and Xiao, Ted and Chan, Harris and Liang, Jacky and others},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {205},
  pages     = {1769--1782},
  year      = {2022},
  url       = {https://arxiv.org/abs/2207.05608}
}
```
Verified: arXiv 2207.05608 (17 authors); mlanthology CoRL 2022 entry (pp. 1769-1782).
Summary: Feeds environment feedback (success detection, scene description, human answers) back into the LLM planner as text, closing the loop for replanning.
Relation: The closed-loop "was the step successful?" signal is what our BEFORE/NOW step check provides; Inner Monologue is the standard citation for success feedback in LLM planning.

```bibtex
@inproceedings{liang2023code,
  title     = {Code as Policies: Language Model Programs for Embodied Control},
  author    = {Liang, Jacky and Huang, Wenlong and Xia, Fei and Xu, Peng and Hausman, Karol and Ichter, Brian and Florence, Pete and Zeng, Andy},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  pages     = {9493--9500},
  year      = {2023},
  url       = {https://arxiv.org/abs/2209.07753}
}
```
Verified: arXiv 2209.07753 (8 authors); ICRA 2023 pp. 9493-9500 per IEEE record found via search.
Summary: Code-writing LLMs generate robot policy code that calls perception and control APIs from natural-language commands.
Relation: An alternative structured-output planner; we use a JSON subtask plan rather than code.

```bibtex
@inproceedings{song2023llmplanner,
  title     = {LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models},
  author    = {Song, Chan Hee and Wu, Jiaman and Washington, Clayton and Sadler, Brian M. and Chao, Wei-Lun and Su, Yu},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2212.04088}
}
```
Verified: arXiv 2212.04088, Journal-ref "ICCV 2023".
Summary: Few-shot LLM high-level planner for ALFRED that re-plans dynamically using objects observed in the environment.
Relation: Few-shot grounded planning into subgoals; comparable to our zero-shot/LoRA-tuned subtask planning.

```bibtex
@inproceedings{huang2023voxposer,
  title     = {VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models},
  author    = {Huang, Wenlong and Wang, Chen and Zhang, Ruohan and Li, Yunzhu and Wu, Jiajun and Fei-Fei, Li},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {229},
  pages     = {540--562},
  year      = {2023},
  url       = {https://arxiv.org/abs/2307.05973}
}
```
Verified: arXiv 2307.05973; mlanthology CoRL 2023 (pp. 540-562).
Summary: LLM writes code that queries a VLM to compose 3D affordance/avoidance value maps used for zero-shot trajectory synthesis.
Relation: Grounds "where to act" spatially from language; we ground with a 2D point plus SAM mask instead of a 3D value map.

```bibtex
@article{hu2023look,
  title   = {Look Before You Leap: Unveiling the Power of GPT-4V in Robotic Vision-Language Planning},
  author  = {Hu, Yingdong and Lin, Fanqi and Zhang, Tong and Yi, Li and Gao, Yang},
  journal = {arXiv preprint arXiv:2311.17842},
  year    = {2023},
  url     = {https://arxiv.org/abs/2311.17842}
}
```
Verified: arXiv 2311.17842.
Summary: ViLa uses GPT-4V directly for closed-loop long-horizon planning from images, rather than an LLM fed with text scene descriptions.
Relation: Image-conditioned VLM planning of steps, exactly our setting (photo + goal → plan), though with a proprietary model.

```bibtex
@article{wake2024gpt4v,
  title   = {{GPT-4V(ision)} for Robotics: Multimodal Task Planning from Human Demonstration},
  author  = {Wake, Naoki and Kanehira, Atsushi and Sasabuchi, Kazuhiro and Takamatsu, Jun and Ikeuchi, Katsushi},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2024},
  url     = {https://arxiv.org/abs/2311.12015}
}
```
Verified: arXiv 2311.12015; Comments: "Published in IEEE Robotics and Automation Letters (RA-L) (in press)".
Summary: GPT-4V turns human demonstration videos into symbolic task plans with grasp/release affordance information.
Relation: VLM-based task planning in grasp/move/release-style steps, similar to our grasp/move/put decomposition.

## 2. Embodied VLM foundation models (planning + grounding + action)

```bibtex
@inproceedings{driess2023palme,
  title     = {{PaLM-E}: An Embodied Multimodal Language Model},
  author    = {Driess, Danny and Xia, Fei and Sajjadi, Mehdi S. M. and Lynch, Corey and Chowdhery, Aakanksha and others},
  booktitle = {International Conference on Machine Learning (ICML)},
  series    = {PMLR},
  volume    = {202},
  pages     = {8469--8488},
  year      = {2023},
  url       = {https://arxiv.org/abs/2303.03378}
}
```
Verified: arXiv 2303.03378 (22 authors); PMLR v202 page `driess23a`.
Summary: Injects continuous sensor inputs (images, state) into a pretrained LLM. Trained jointly on embodied tasks (planning, VQA, success detection), the model (up to 562B) transfers between them.
Relation: First large VLM trained for embodied planning. It shows that adding embodied data to the mix helps, the premise behind our fine-tuning.

```bibtex
@inproceedings{brohan2023rt2,
  title     = {{RT-2}: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control},
  author    = {Brohan, Anthony and Brown, Noah and Carbajal, Justice and Chebotar, Yevgen and Chen, Xi and others},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {229},
  year      = {2023},
  url       = {https://arxiv.org/abs/2307.15818}
}
```
Verified: arXiv 2307.15818 (54 authors, first Anthony Brohan); listed in the mlanthology CoRL 2023 index (PMLR lists Brianna Zitkovich first).
Summary: Co-fine-tunes web-scale VLMs on robot trajectories, with actions as text tokens, yielding vision-language-action models with emergent semantic generalization.
Relation: Canonical "fine-tune a VLM on embodied data" result; we fine-tune for points/plans rather than low-level actions.

```bibtex
@inproceedings{kim2024openvla,
  title     = {{OpenVLA}: An Open-Source Vision-Language-Action Model},
  author    = {Kim, Moo Jin and Pertsch, Karl and Karamcheti, Siddharth and Xiao, Ted and Balakrishna, Ashwin and others},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {270},
  pages     = {2679--2713},
  year      = {2024},
  url       = {https://arxiv.org/abs/2406.09246}
}
```
Verified: arXiv 2406.09246 (18 authors); PMLR v270 `kim25c` and mlanthology CoRL 2024. LoRA numbers checked in the arXiv HTML.
Summary: 7B open VLA trained on 970k demonstrations. (paper) Fine-tuning to new setups uses "small datasets with 10-150 demonstrations". LoRA (r=32, about 1.4% of parameters, 10-15 h on one A100) reaches 68.2% success vs 69.7% for full fine-tuning.
Relation: The strongest evidence that LoRA on small task-specific embodied data matches full fine-tuning, which supports our LoRA-in-rounds design.

```bibtex
@inproceedings{mu2023embodiedgpt,
  title     = {{EmbodiedGPT}: Vision-Language Pre-Training via Embodied Chain of Thought},
  author    = {Mu, Yao and Zhang, Qinglong and Hu, Mengkang and Wang, Wenhai and Ding, Mingyu and others},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2305.15021}
}
```
Verified: arXiv 2305.15021 (10 authors); NeurIPS 2023 proceedings PDF and mlanthology entry.
Summary: Builds EgoCOT (Ego4D videos with chain-of-thought sub-goal plans) and adapts a 7B LLM with prefix tuning for embodied planning. Reports 1.6x success on Franka Kitchen and 1.3x on Meta-World over a BLIP-2 baseline fine-tuned on Ego4D.
Relation: Egocentric sub-goal planning learned from egocentric data, the same egocentric view as our Quest passthrough frames.

```bibtex
@inproceedings{ji2025robobrain,
  title     = {{RoboBrain}: A Unified Brain Model for Robotic Manipulation from Abstract to Concrete},
  author    = {Ji, Yuheng and Tan, Huajie and Shi, Jiayu and Hao, Xiaoshuai and Zhang, Yuan and others},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2502.21257}
}
```
Verified: arXiv 2502.21257 (17 authors); CVF Open Access CVPR 2025 PDF.
Summary: MLLM trained on ShareRobot (labels for task planning, object affordance and end-effector trajectory) to provide planning, affordance perception and trajectory prediction.
Relation: Very close in output structure: a task decomposition plus an affordance region on the object. Their affordances are bounding boxes; ours are points plus SAM masks.

```bibtex
@article{robobrain2025robobrain2,
  title   = {{RoboBrain 2.0} Technical Report},
  author  = {{BAAI RoboBrain Team} and Cao, Mingyu and Tan, Huajie and Ji, Yuheng and Chen, Xiansheng and others},
  journal = {arXiv preprint arXiv:2507.02029},
  year    = {2025},
  url     = {https://arxiv.org/abs/2507.02029}
}
```
Verified: arXiv 2507.02029.
Summary: 7B/32B embodied VLMs that unify spatial understanding (affordance prediction, spatial referring, trajectory forecasting) and temporal decision-making (closed-loop interaction, long-horizon planning).
Relation: A strong open baseline for exactly our combination: planning plus affordance pointing.

```bibtex
@article{geminiroboticsteam2025gemini,
  title   = {Gemini Robotics: Bringing {AI} into the Physical World},
  author  = {{Gemini Robotics Team} and Abeyruwan, Saminda and Ainslie, Joshua and Alayrac, Jean-Baptiste and Arenas, Montserrat Gonzalez and others},
  journal = {arXiv preprint arXiv:2503.20020},
  year    = {2025},
  url     = {https://arxiv.org/abs/2503.20020}
}
```
Verified: arXiv 2503.20020 (118 authors). Pointing table checked in the arXiv HTML.
Summary: Introduces Gemini Robotics (VLA) and Gemini Robotics-ER (embodied reasoning) and the ERQA benchmark (400 multiple-choice VQA questions). (paper) Pointing accuracy is "1 if predicted point is within the ground truth region mask, 0 otherwise". ER vs Molmo-72B: Paco-LVIS 71.3 vs 47.1, Pixmo-Point 49.5 vs 12.5, Where2Place 45.0 vs 63.8.
Relation: The ER model produces exactly our outputs (points on objects or parts, free-space points). Its point-in-mask metric on Paco-LVIS (parts) and Where2Place (placement) is the one to align with.

```bibtex
@article{geminiroboticsteam2025gemini15,
  title   = {Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer},
  author  = {{Gemini Robotics Team} and Abdolmaleki, Abbas and Abeyruwan, Saminda and Ainslie, Joshua and Alayrac, Jean-Baptiste and others},
  journal = {arXiv preprint arXiv:2510.03342},
  year    = {2025},
  url     = {https://arxiv.org/abs/2510.03342}
}
```
Verified: arXiv 2510.03342 (172 authors).
Summary: Introduces Gemini Robotics 1.5 (VLA) and Gemini Robotics-ER 1.5, a state-of-the-art embodied reasoning model that acts as a high-level orchestrator.
Relation: The current proprietary reference for embodied reasoning plus pointing; useful as an upper-bound comparison.

```bibtex
@article{nvidia2025cosmosreason1,
  title   = {Cosmos-Reason1: From Physical Common Sense To Embodied Reasoning},
  author  = {{NVIDIA} and Azzolini, Alisson and Bai, Junjie and Brandon, Hannah and Cao, Jiaxin and others},
  journal = {arXiv preprint arXiv:2503.15558},
  year    = {2025},
  url     = {https://arxiv.org/abs/2503.15558}
}
```
Verified: arXiv 2503.15558 (author list begins with "NVIDIA").
Summary: Cosmos-Reason1-7B/56B are trained with Physical-AI SFT and then RL to produce embodied decisions such as the next step through long chain-of-thought. The paper reports significant gains from both stages.
Relation: Next-step embodied reasoning from video, with SFT-then-RL. A comparison point for our next-subtask prediction.

```bibtex
@article{lee2025molmoact,
  title   = {{MolmoAct}: Action Reasoning Models that can Reason in Space},
  author  = {Lee, Jason and Duan, Jiafei and Fang, Haoquan and Deng, Yuquan and Liu, Shuo and others},
  journal = {arXiv preprint arXiv:2508.07917},
  year    = {2025},
  url     = {https://arxiv.org/abs/2508.07917}
}
```
Verified: arXiv 2508.07917 (19 authors).
Summary: Action reasoning model built on Molmo. It encodes depth-aware perception tokens, generates mid-level spatial plans (image-space trajectories), then actions.
Relation: Shows image-space points/traces as an interpretable intermediate. Our place point and move arc are a human-facing version of this.

## 3. Visual pointing / spatial affordance VLMs

```bibtex
@inproceedings{deitke2025molmo,
  title     = {Molmo and {PixMo}: Open Weights and Open Data for State-of-the-Art Vision-Language Models},
  author    = {Deitke, Matt and Clark, Christopher and Lee, Sangho and Tripathi, Rohun and Yang, Yue and others},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {91--104},
  year      = {2025},
  url       = {https://arxiv.org/abs/2409.17146}
}
```
Verified: arXiv 2409.17146 (50 authors); CVF Open Access CVPR 2025 page (pp. 91-104). Pointing metric checked in the arXiv HTML.
Summary: Open VLM family trained on PixMo, which includes 2.3M question-point pairs on about 223k images. (paper) Pointing evaluation: predicted points are matched to ground-truth points (Jonker-Volgenant); precision is the fraction of predicted points inside the SAM mask of their matched ground-truth point; recall and F1 are also reported.
Relation: Molmo is one of our benchmarked models. Its point-in-SAM-mask precision/recall metric fits our pipeline directly, since we also use SAM masks.

```bibtex
@article{clark2026molmo2,
  title   = {{Molmo2}: Open Weights and Data for Vision-Language Models with Video Understanding and Grounding},
  author  = {Clark, Christopher and Zhang, Jieyu and Ma, Zixian and Park, Jae Sung and Salehi, Mohammadreza and others},
  journal = {arXiv preprint arXiv:2601.10611},
  year    = {2026},
  url     = {https://arxiv.org/abs/2601.10611}
}
```
Verified: arXiv 2601.10611 (21 authors; arXiv comment "Updated first authors"). A CVPR 2026 oral listing (cvpr.thecvf.com/virtual/2026/oral/40278) appeared in search results; the venue was not confirmed on a proceedings page.
Summary: Open video-language models (4B/8B on Qwen3, 7B on Olmo) that output grounded points, tracks and grounded chain-of-thought, with nine new open datasets.
Relation: Benchmarked in our paper (Molmo2). Cite it for the model and its pointing ability.

```bibtex
@article{clark2026molmopoint,
  title   = {{MolmoPoint}: Better Pointing for {VLMs} with Grounding Tokens},
  author  = {Clark, Christopher and Yang, Yue and Park, Jae Sung and Ma, Zixian and Zhang, Jieyu and others},
  journal = {arXiv preprint arXiv:2603.28069},
  year    = {2026},
  url     = {https://arxiv.org/abs/2603.28069}
}
```
Verified: arXiv 2603.28069 (11 authors).
Summary: Instead of text coordinates, the model emits a pointing token that selects a visual token, then a subpatch token and a location token. Reports 70.7% on PointBench, 61.1% on ScreenSpotPro, and higher sample efficiency than text-coordinate pointing.
Relation: Benchmarked in our paper. Its sample-efficiency claim is relevant to small-data fine-tuning of pointing.

```bibtex
@inproceedings{yuan2024robopoint,
  title     = {{RoboPoint}: A Vision-Language Model for Spatial Affordance Prediction for Robotics},
  author    = {Yuan, Wentao and Duan, Jiafei and Blukis, Valts and Pumacay, Wilbert and Krishna, Ranjay and Murali, Adithyavairavan and Mousavian, Arsalan and Fox, Dieter},
  booktitle = {Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {270},
  pages     = {4005--4020},
  year      = {2024},
  url       = {https://arxiv.org/abs/2406.10721}
}
```
Verified: arXiv 2406.10721; PMLR v270 `yuan25c` and mlanthology CoRL 2024 (PMLR title ends "...in Robotics"). Numbers checked in the arXiv HTML.
Summary: Instruction-tunes a VLM on about 660K synthetic (image, relation) pairs from 10K scenes to output image keypoints for object references and free space. (paper) Metric: "percentage of predicted points within the ground truth target mask". RoboPoint vs GPT-4o: RoboRefIt 49.82 vs 15.28, Where2Place 46.77 vs 29.06. The abstract reports +21.8% accuracy and +30.5% downstream success over GPT-4o/PIVOT, and lists AR assistance as an application.
Relation: The closest pointing work: language → image point for the object and the placement region, with AR assistance named as a use case. Where2Place is the natural external benchmark for our place point.

```bibtex
@inproceedings{nasiriany2024pivot,
  title     = {{PIVOT}: Iterative Visual Prompting Elicits Actionable Knowledge for {VLMs}},
  author    = {Nasiriany, Soroush and Xia, Fei and Yu, Wenhao and Xiao, Ted and Liang, Jacky and others},
  booktitle = {International Conference on Machine Learning (ICML)},
  series    = {PMLR},
  volume    = {235},
  pages     = {37321--37341},
  year      = {2024},
  url       = {https://arxiv.org/abs/2402.07872}
}
```
Verified: arXiv 2402.07872 (23 authors); PMLR v235 `nasiriany24a`.
Summary: Zero-shot spatial output from VLMs: candidate points/actions are drawn on the image, the VLM selects among them, and the distribution is refined iteratively.
Relation: Training-free baseline for eliciting points from a VLM; contrasts with our direct coordinate output plus LoRA.

```bibtex
@article{yang2023setofmark,
  title   = {Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in {GPT-4V}},
  author  = {Yang, Jianwei and Zhang, Hao and Li, Feng and Zou, Xueyan and Li, Chunyuan and Gao, Jianfeng},
  journal = {arXiv preprint arXiv:2310.11441},
  year    = {2023},
  url     = {https://arxiv.org/abs/2310.11441}
}
```
Verified: arXiv 2310.11441.
Summary: Overlays SAM/SEEM region marks on the image so a large multimodal model can refer to regions by label. Zero-shot GPT-4V+SoM beats a fully fine-tuned referring model on RefCOCOg.
Relation: The alternative ordering (segment first, then let the VLM choose a mark) to our point-then-SAM pipeline.

```bibtex
@article{liu2024moka,
  title   = {{MOKA}: Open-World Robotic Manipulation through Mark-Based Visual Prompting},
  author  = {Liu, Fangchen and Fang, Kuan and Abbeel, Pieter and Levine, Sergey},
  journal = {arXiv preprint arXiv:2403.03174},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.03174}
}
```
Verified: arXiv 2403.03174.
Summary: Uses mark-based visual prompting so a VLM selects keypoints (grasp, function and target points) and waypoints for open-world manipulation.
Relation: Keypoints for grasp and target from a VLM, analogous to our object point plus place point.

```bibtex
@inproceedings{chen2024spatialvlm,
  title     = {{SpatialVLM}: Endowing Vision-Language Models with Spatial Reasoning Capabilities},
  author    = {Chen, Boyuan and Xu, Zhuo and Kirmani, Sean and Ichter, Brian and Driess, Danny and Florence, Pete and Sadigh, Dorsa and Guibas, Leonidas and Xia, Fei},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {14455--14465},
  year      = {2024},
  url       = {https://arxiv.org/abs/2401.12168}
}
```
Verified: arXiv 2401.12168 (9 authors, full list given); CVF Open Access CVPR 2024 page.
Summary: Generates about 2B metric spatial VQA examples from 10M real images and trains a VLM that improves quantitative 3D spatial reasoning.
Relation: Spatial-reasoning data for VLMs; relevant to our "on / into / next to" place relations.

```bibtex
@inproceedings{cheng2024spatialrgpt,
  title     = {{SpatialRGPT}: Grounded Spatial Reasoning in Vision Language Models},
  author    = {Cheng, An-Chieh and Yin, Hongxu and Fu, Yang and Guo, Qiushan and Yang, Ruihan and Kautz, Jan and Wang, Xiaolong and Liu, Sifei},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2406.01584}
}
```
Verified: arXiv 2406.01584; Comments "NeurIPS 2024".
Summary: Region-level spatial reasoning VLM with a depth plugin and region representations.
Relation: Region-grounded spatial reasoning (masks/regions as input), complementary to our mask-as-output.

```bibtex
@inproceedings{song2025robospatial,
  title     = {{RoboSpatial}: Teaching Spatial Understanding to {2D} and {3D} Vision-Language Models for Robotics},
  author    = {Song, Chan Hee and Blukis, Valts and Tremblay, Jonathan and Tyree, Stephen and Su, Yu and Birchfield, Stan},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2411.16537}
}
```
Verified: arXiv 2411.16537; Comments "CVPR 2025 (Oral)".
Summary: 1M egocentric images and 5k 3D scans with 3M spatial relations, covering ego-, world- and object-centric frames. Models trained on it improve spatial affordance prediction and manipulation.
Relation: Egocentric spatial-affordance training data, a possible source for pretraining before our small LoRA rounds.

```bibtex
@inproceedings{zhou2025roborefer,
  title     = {{RoboRefer}: Towards Spatial Referring with Reasoning in Vision-Language Models for Robotics},
  author    = {Zhou, Enshen and An, Jingkun and Chi, Cheng and Han, Yi and Rong, Shanyu and others},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2506.04308}
}
```
Verified: arXiv 2506.04308 (11 authors); Comments "Accepted by NeurIPS 2025".
Summary: 3D-aware VLM trained with SFT and then RFT on RefSpatial (20M QA pairs) to output points for multi-step spatial referring. The SFT model reaches 89.6% average success; the RFT model beats Gemini-2.5-Pro by 17.4% on RefSpatial-Bench.
Relation: Point output for "place X relative to Y" referring, directly comparable to our place point.

```bibtex
@inproceedings{yuan2026embodiedr1,
  title     = {{Embodied-R1}: Reinforced Embodied Reasoning for General Robotic Manipulation},
  author    = {Yuan, Yifu and Cui, Haiqin and Huang, Yaoting and Chen, Yibin and Ni, Fei and others},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2508.13998}
}
```
Verified: arXiv 2508.13998; Comments "Published as a conference paper at ICLR 2026".
Summary: 3B VLM that uses "pointing" as an embodiment-agnostic intermediate, trained on Embodied-Points-200K with two-stage RFT. Reports state of the art on 11 spatial/pointing benchmarks and 87.5% on 8 real XArm tasks.
Relation: Argues for pointing as the interface between VLM reasoning and action, the same design choice as ours (with a human as the actor).

```bibtex
@article{cheng2025pointarena,
  title   = {{PointArena}: Probing Multimodal Grounding Through Language-Guided Pointing},
  author  = {Cheng, Long and Duan, Jiafei and Wang, Yi Ru and Fang, Haoquan and Li, Boyang and others},
  journal = {arXiv preprint arXiv:2505.09990},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.09990}
}
```
Verified: arXiv 2505.09990 (15 authors). Metric and numbers checked in the arXiv HTML.
Summary: Point-Bench (about 1,000 tasks in 5 categories: spatial, affordance, counting, steerable, reasoning), Point-Battle (pairwise arena) and Point-Act (real robot). (paper) A prediction is "correct if the point lay within the target mask". With pointing supervision, Qwen2.5-VL-7B scores 52.3% vs 17.4% for Qwen2-VL-7B; GPT-4o scores 29.5%.
Relation: The standard pointing benchmark and metric. Its "affordance" category matches our part pointing (handle, knob, lid).

## 4. Affordance grounding and datasets

```bibtex
@inproceedings{qian2024affordancellm,
  title     = {{AffordanceLLM}: Grounding Affordance from Vision Language Models},
  author    = {Qian, Shengyi and Chen, Weifeng and Bai, Min and Zhou, Xiong and Tu, Zhuowen and Li, Li Erran},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
  pages     = {7587--7597},
  year      = {2024},
  url       = {https://arxiv.org/abs/2401.06341}
}
```
Verified: arXiv 2401.06341; CVF Open Access CVPR 2024 Workshops (OpenSUN3D). Metrics checked in the arXiv HTML.
Summary: Fine-tunes LLaVA-7B to output an affordance heatmap from (image, action). On the AGD20K hard split it scores KLD 1.661 / SIM 0.361 / NSS 0.947 vs best baselines 1.829 / 0.282 / 0.549.
Relation: VLM-based part-level affordance grounding. Shows that the AGD20K heatmap metrics (KLD/SIM/NSS) differ from point-in-mask.

```bibtex
@inproceedings{luo2022agd20k,
  title     = {Learning Affordance Grounding from Exocentric Images},
  author    = {Luo, Hongchen and Zhai, Wei and Zhang, Jing and Cao, Yang and Tao, Dacheng},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2022},
  url       = {https://arxiv.org/abs/2203.09905}
}
```
Verified: arXiv 2203.09905; Comments "CVPR2022".
Summary: Introduces the AGD20K dataset and learns egocentric affordance grounding from exocentric human-object interaction images.
Relation: The standard affordance-grounding benchmark (heatmaps; KLD/SIM/NSS).

```bibtex
@inproceedings{guo2023handal,
  title     = {{HANDAL}: A Dataset of Real-World Manipulable Object Categories with Pose Annotations, Affordances, and Reconstructions},
  author    = {Guo, Andrew and Wen, Bowen and Yuan, Jianhe and Tremblay, Jonathan and Tyree, Stephen and Smith, Jeffrey and Birchfield, Stan},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2308.01477}
}
```
Verified: arXiv 2308.01477; Comments "IROS 2023".
Summary: Real-world dataset of manipulable objects (tools, kitchen items) with 6-DoF pose, affordance (graspable part) annotations and reconstructions.
Relation: Handle/part affordance labels, a possible external test set for part pointing.

```bibtex
@inproceedings{mo2021where2act,
  title     = {{Where2Act}: From Pixels to Actions for Articulated {3D} Objects},
  author    = {Mo, Kaichun and Guibas, Leonidas and Mukadam, Mustafa and Gupta, Abhinav and Tulsiani, Shubham},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  pages     = {6813--6823},
  year      = {2021},
  url       = {https://arxiv.org/abs/2101.02692}
}
```
Verified: arXiv 2101.02692; CVF Open Access ICCV 2021 page.
Summary: Predicts per-pixel actionability (push/pull) and action proposals for articulated objects, learned in simulation.
Relation: Classic pixel-level "where to act" affordance; motivates our point-on-part output.

```bibtex
@inproceedings{huang2024manipvqa,
  title     = {{ManipVQA}: Injecting Robotic Affordance and Physically Grounded Information into Multi-Modal Large Language Models},
  author    = {Huang, Siyuan and Ponomarenko, Iaroslav and Jiang, Zhengkai and Li, Xiaoqi and Hu, Xiaobin and Gao, Peng and Li, Hongsheng and Dong, Hao},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2403.11289}
}
```
Verified: arXiv 2403.11289; Comments "Accepted by IROS2024".
Summary: Fine-tunes an MLLM in a VQA format on tool detection, affordance recognition and physical concepts, while preserving general vision-reasoning ability.
Relation: Affordance fine-tuning of an MLLM that keeps general skills, the same concern as our LoRA rounds (no forgetting of the plan/check tasks).

```bibtex
@article{hao2025roboafford,
  title   = {{RoboAfford++}: A Generative {AI}-Enhanced Dataset for Multimodal Affordance Learning in Robotic Manipulation and Navigation},
  author  = {Hao, Xiaoshuai and Tang, Yingbo and Zhang, Lingfeng and Ma, Yanbiao and Diao, Yunfeng and others},
  journal = {arXiv preprint arXiv:2511.12436},
  year    = {2025},
  url     = {https://arxiv.org/abs/2511.12436}
}
```
Verified: arXiv 2511.12436.
Summary: 869,987 images with 2.0M QA pairs for object affordance recognition, part affordance prediction and placement-region localization, plus RoboAfford-Eval (338 annotated real samples). Fine-tuning significantly improves VLMs on it.
Relation: Same three outputs as ours (which object, which part, where to place). RoboAfford-Eval is a small real-world test set similar in size to ours.

```bibtex
@inproceedings{li2025precise,
  title     = {Learning Precise Affordances from Egocentric Videos for Robotic Manipulation},
  author    = {Li, Gen and Tsagkas, Nikolaos and Song, Jifei and Mon-Williams, Ruaridh and Vijayakumar, Sethu and Shao, Kun and Sevilla-Lara, Laura},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2408.10123}
}
```
Verified: arXiv 2408.10123; Comments "ICCV 2025".
Summary: Auto-labels precise affordance masks from egocentric videos without human labeling. Surpasses the state of the art by 13.8% mIoU and reaches 77.1% grasp success over 179 trials.
Relation: Egocentric affordance masks evaluated by mIoU, an alternative to point-in-mask for our SAM masks.

```bibtex
@inproceedings{gao2024physically,
  title     = {Physically Grounded Vision-Language Models for Robotic Manipulation},
  author    = {Gao, Jensen and Sarkar, Bidipta and Xia, Fei and Xiao, Ted and Wu, Jiajun and Ichter, Brian and Majumdar, Anirudha and Sadigh, Dorsa},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2309.02561}
}
```
Verified: arXiv 2309.02561; Comments "Updated version for ICRA 2024".
Summary: PhysObjects (39.6K crowd-sourced and 417K automated physical-concept annotations); fine-tuning InstructBLIP on it improves physical-concept understanding, LLM planning and real-robot success.
Relation: An early example of fine-tuning a VLM on a modest amount of crowd-sourced embodied labels, with gains in downstream planning.

## 5. Success / failure / progress detection (step-completion check)

```bibtex
@inproceedings{du2023success,
  title     = {Vision-Language Models as Success Detectors},
  author    = {Du, Yuqing and Konyushkova, Ksenia and Denil, Misha and Raju, Akhil and Landon, Jessica and Hill, Felix and de Freitas, Nando and Cabi, Serkan},
  booktitle = {Conference on Lifelong Learning Agents (CoLLAs)},
  series    = {PMLR},
  volume    = {232},
  pages     = {120--136},
  year      = {2023},
  url       = {https://arxiv.org/abs/2303.07280}
}
```
Verified: arXiv 2303.07280; PMLR v232 `du23b` (CoLLAs 2023, pp. 120-136).
Summary: SuccessVQA treats success detection as VQA ("did the agent do X?") with a Flamingo-based model fine-tuned on human reward annotations. Tested in simulated household, real robot and egocentric human video; in-the-wild egocentric video remains hard.
Relation: The direct precedent for our BEFORE/NOW step check, formulated as a yes/no VQA. Their finding that egocentric video is the hardest domain matches our setting.

```bibtex
@inproceedings{duan2025aha,
  title     = {{AHA}: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation},
  author    = {Duan, Jiafei and Pumacay, Wilbert and Kumar, Nishanth and Wang, Yi Ru and Tian, Shulin and others},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2410.00371}
}
```
Verified: arXiv 2410.00371 (10 authors); ICLR 2025 proceedings page.
Summary: Fine-tunes a VLM on FailGen procedurally perturbed failure data for free-form failure detection and explanation. Beats GPT-4o in-context learning by 10.3%; used for sub-task verification, it raises downstream success by 21.4% on average.
Relation: Fine-tuned VLM for sub-task verification; the closest model to our "is this step done" check.

```bibtex
@article{ye2025robofac,
  title   = {{RoboFAC}: A Comprehensive Framework for Robotic Failure Analysis and Correction},
  author  = {Ye, Zewei and Lu, Weifeng and Ye, Minghao and Lin, Tao and Yang, Shuo and Yan, Junchi and Zhao, Bo},
  journal = {arXiv preprint arXiv:2505.12224},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.12224}
}
```
Verified: arXiv 2505.12224.
Summary: 9,440 failed trajectories and 78,623 QA pairs; a lightweight MLLM for task understanding, failure analysis and correction. Reports 34.1% higher failure-analysis accuracy than GPT-4o and a 29.1% relative gain as a VLA supervisor.
Relation: A small fine-tuned model beating GPT-4o at failure analysis supports using a 4B model for step checks.

```bibtex
@inproceedings{liu2023reflect,
  title     = {{REFLECT}: Summarizing Robot Experiences for Failure Explanation and Correction},
  author    = {Liu, Zeyi and Bahety, Arpit and Song, Shuran},
  booktitle = {Conference on Robot Learning (CoRL)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2306.15724}
}
```
Verified: arXiv 2306.15724; Comments "Conference on Robot Learning (CoRL) 2023".
Summary: Summarizes multisensory robot experience hierarchically so an LLM can explain failures and plan corrections.
Relation: LLM-based failure reasoning without fine-tuning; a baseline concept for our step check.

```bibtex
@inproceedings{ma2025gvl,
  title     = {Vision Language Models are In-Context Value Learners},
  author    = {Ma, Yecheng Jason and Hejna, Joey and Wahid, Ayzaan and Fu, Chuyuan and Shah, Dhruv and others},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2411.04549}
}
```
Verified: arXiv 2411.04549 (18 authors); ICLR 2025 proceedings page and mlanthology.
Summary: GVL predicts task progress by having a VLM order shuffled frames. It works zero/few-shot on 300+ real tasks and is used for success detection and dataset filtering without training.
Relation: Training-free progress/success estimation from frames, a baseline idea for our two-frame BEFORE/NOW check. Also motivates using the check to filter collected data.

```bibtex
@article{budzianowski2025opengvl,
  title   = {{OpenGVL} -- Benchmarking Visual Temporal Progress for Data Curation},
  author  = {Budzianowski, Pawe{\l} and Wi{\'s}nios, Emilia and Tyrolski, Micha{\l} and G{\'o}ral, Gracjan and Kulakov, Igor and Petrenko, Viktor and Walas, Krzysztof},
  journal = {arXiv preprint arXiv:2509.17321},
  year    = {2025},
  note    = {CoRL 2025 Workshop on Making Sense of Data in Robotics},
  url     = {https://arxiv.org/abs/2509.17321}
}
```
Verified: arXiv 2509.17321; Comments state the CoRL 2025 workshop.
Summary: Progress-prediction benchmark across robot and human manipulation. Open-source models reach only about 70% of closed-source performance.
Relation: Evidence that open small VLMs lag at progress judgments; contextualizes our 4B step-check accuracy.

```bibtex
@inproceedings{zhang2026progresslm,
  title     = {{ProgressLM}: Towards Progress Reasoning in Vision-Language Models},
  author    = {Zhang, Jianshu and Qian, Chengxuan and Sun, Haosen and Lu, Haoran and Wang, Dingcheng and Xue, Letian and Liu, Han},
  booktitle = {Annual Meeting of the Association for Computational Linguistics (ACL)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2601.15224}
}
```
Verified: arXiv 2601.15224; Comments "ACL 2026 Camera Ready Version" (arXiv title is "PROGRESSLM").
Summary: Progress-Bench shows that most of 14 VLMs cannot reliably estimate task progress. A ProgressLM-3B trained on ProgressLM-45K improves consistently, even on tasks disjoint from training.
Relation: A small (3B) VLM fine-tuned for progress generalizes; analogous to fine-tuning our 4B model's step check.

```bibtex
@inproceedings{zhang2026r2vlm,
  title     = {Recurrent Reasoning with Vision-Language Models for Estimating Long-Horizon Embodied Task Progress},
  author    = {Zhang, Yuelin and Cheng, Sijie and Li, Chen and Li, Zongzhao and Huang, Yuxin and Liu, Yang and Huang, Wenbing},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2026},
  url       = {https://arxiv.org/abs/2603.17312}
}
```
Verified: arXiv 2603.17312; Comments "CVPR 2026".
Summary: R2VLM processes video snippets recurrently with an evolving chain-of-thought that records task decomposition, key steps and their completion status. Trained on ALFRED and Ego4D-derived data.
Relation: Very close to our plan representation (subtasks with completed/active/pending status, updated as the task proceeds).

## 6. Egocentric planning, verification and assistance benchmarks

```bibtex
@article{chen2023egoplan,
  title   = {{EgoPlan-Bench}: Benchmarking Multimodal Large Language Models for Human-Level Planning},
  author  = {Chen, Yi and Ge, Yuying and Ge, Yixiao and Ding, Mingyu and Li, Bohao and others},
  journal = {arXiv preprint arXiv:2312.06722},
  year    = {2023},
  url     = {https://arxiv.org/abs/2312.06722}
}
```
Verified: arXiv 2312.06722 (9 authors). Numbers checked in the arXiv HTML (v3); no venue found.
Summary: Egocentric next-step planning as 4-way multiple choice (4,939 eval questions). (paper) GPT-4V reaches 37.98% on Val. Video-LLaMA goes from 28.58% to 51.83% after instruction tuning on EgoPlan-IT (50K planning QA, mixed with other data).
Relation: The egocentric "what is the next step given goal + current view" benchmark. Its +23-point instruction-tuning gain is a reference point for our fine-tuning gains.

```bibtex
@article{qiu2024egoplan2,
  title   = {{EgoPlan-Bench2}: A Benchmark for Multimodal Large Language Model Planning in Real-World Scenarios},
  author  = {Qiu, Lu and Chen, Yi and Ge, Yuying and Ge, Yixiao and Shan, Ying and Liu, Xihui},
  journal = {arXiv preprint arXiv:2412.04447},
  year    = {2024},
  url     = {https://arxiv.org/abs/2412.04447}
}
```
Verified: arXiv 2412.04447.
Summary: 24 everyday scenarios in 4 domains; 21 MLLMs evaluated, all struggle. Multimodal CoT prompting raises GPT-4V by 10.24 points without training.
Relation: Planning benchmark from egocentric video; a prompting-only gain to compare with our LoRA gain.

```bibtex
@inproceedings{hazra2023egotv,
  title     = {{EgoTV}: Egocentric Task Verification from Natural Language Task Descriptions},
  author    = {Hazra, Rishi and Chen, Brian and Rai, Akshara and Kamra, Nitin and Desai, Ruta},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2303.16975}
}
```
Verified: arXiv 2303.16975; Comments "Accepted at ICCV 2023".
Summary: Verifies whether multi-step tasks (with sub-task ordering and state changes) were executed in egocentric video; existing VLMs struggle. Proposes neuro-symbolic grounding.
Relation: Egocentric task verification, the video analogue of our per-step completion check.

```bibtex
@inproceedings{wang2023holoassist,
  title     = {{HoloAssist}: an Egocentric Human Interaction Dataset for Interactive {AI} Assistants in the Real World},
  author    = {Wang, Xin and Kwon, Taein and Rad, Mahdi and Pan, Bowen and Chakraborty, Ishani and others},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2309.17024}
}
```
Verified: arXiv 2309.17024 (12 authors); Comments "ICCV 2023".
Summary: 166 h of mixed-reality-headset recordings from 350 instructor-performer pairs on physical tasks, with benchmarks for mistake detection, intervention type prediction and hand forecasting.
Relation: Closest dataset in setting (MR headset, a person guided through a physical task, mistakes and interventions). Our accept/correct/reject logs are a model-in-the-loop version of this.

```bibtex
@inproceedings{flaborea2024prego,
  title     = {{PREGO}: Online Mistake Detection in {PRocedural} {EGOcentric} Videos},
  author    = {Flaborea, Alessandro and di Melendugno, Guido Maria D'Amely and Plini, Leonardo and Scofano, Luca and De Matteis, Edoardo and Furnari, Antonino and Farinella, Giovanni Maria and Galasso, Fabio},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2404.01933}
}
```
Verified: arXiv 2404.01933; Comments "Accepted at CVPR 2024".
Summary: Online mistake detection in procedural egocentric video by comparing recognized actions with LLM-anticipated next actions.
Relation: Online step-level checking in egocentric procedures.

```bibtex
@inproceedings{yang2025embodiedbench,
  title     = {{EmbodiedBench}: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents},
  author    = {Yang, Rui and Chen, Hanyang and Zhang, Junyu and Zhao, Mark and Qian, Cheng and others},
  booktitle = {International Conference on Machine Learning (ICML)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2502.09560}
}
```
Verified: arXiv 2502.09560 (13 authors); Comments "Accepted to ICML 2025".
Summary: 1,128 tasks in 4 environments; 24 MLLMs evaluated. MLLMs do well on high-level tasks but poorly on low-level manipulation (best, GPT-4o, 28.9% average).
Relation: Standard success-rate benchmark for MLLM embodied planning; shows the high-level vs low-level gap that our human-in-the-loop design sidesteps.

```bibtex
@inproceedings{sermanet2024robovqa,
  title     = {{RoboVQA}: Multimodal Long-Horizon Reasoning for Robotics},
  author    = {Sermanet, Pierre and Ding, Tianli and Zhao, Jeffrey and Xia, Fei and Dwibedi, Debidatta and others},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2311.00899}
}
```
Verified: arXiv 2311.00899 (21 authors); ICRA 2024 per the Google DeepMind publication page.
Summary: 829,502 (video, text) pairs collected with robots and humans, including planning and success questions. Evaluation uses an intervention mechanism and a single "cognitive intervention rate" metric; the trained model has a 46% lower rate than the zero-shot SOTA VLM.
Relation: The intervention-rate metric matches our accept/correct/reject protocol (a correct/reject is an intervention). Human-collected data was found to be cost-effective.

## 7. Segmentation

```bibtex
@inproceedings{kirillov2023segment,
  title     = {Segment Anything},
  author    = {Kirillov, Alexander and Mintun, Eric and Ravi, Nikhila and Mao, Hanzi and Rolland, Chloe and others},
  booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
  pages     = {4015--4026},
  year      = {2023},
  url       = {https://arxiv.org/abs/2304.02643}
}
```
Verified: arXiv 2304.02643 (12 authors); CVF Open Access ICCV 2023 page.
Summary: Promptable segmentation model and SA-1B (1B+ masks, 11M images); zero-shot transfer from point/box prompts.
Relation: The point-prompted mask mechanism we rely on.

```bibtex
@inproceedings{ravi2025sam2,
  title     = {{SAM 2}: Segment Anything in Images and Videos},
  author    = {Ravi, Nikhila and Gabeur, Valentin and Hu, Yuan-Ting and Hu, Ronghang and Ryali, Chaitanya and others},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2408.00714}
}
```
Verified: arXiv 2408.00714 (18 authors); ICLR 2025 proceedings page and mlanthology.
Summary: Promptable segmentation for images and videos with streaming memory; more accurate and about 6x faster than SAM on images.
Relation: We use SAM 2.1 to turn the VLM point into the highlighted mask.

## 8. Base VLMs and parameter-efficient fine-tuning

```bibtex
@article{bai2025qwen25vl,
  title   = {{Qwen2.5-VL} Technical Report},
  author  = {Bai, Shuai and Chen, Keqin and Liu, Xuejing and Wang, Jialin and Ge, Wenbin and others},
  journal = {arXiv preprint arXiv:2502.13923},
  year    = {2025},
  url     = {https://arxiv.org/abs/2502.13923}
}
```
Verified: arXiv 2502.13923 (27 authors).
Summary: Qwen2.5-VL highlights precise localization with bounding boxes or points, document parsing and long video.
Relation: Predecessor of our models; native point output is why Qwen can be prompted for affordance points.

```bibtex
@article{bai2025qwen3vl,
  title   = {{Qwen3-VL} Technical Report},
  author  = {Bai, Shuai and Cai, Yuxuan and Chen, Ruizhe and Chen, Keqin and Chen, Xionghui and others},
  journal = {arXiv preprint arXiv:2511.21631},
  year    = {2025},
  url     = {https://arxiv.org/abs/2511.21631}
}
```
Verified: arXiv 2511.21631 (64 authors).
Summary: Dense (2B/4B/8B/32B) and MoE variants, 256K interleaved context of text, images and video.
Relation: One of our benchmarked model families.

```bibtex
@misc{qwen2026qwen35,
  title        = {{Qwen3.5}: Towards Native Multimodal Agents},
  author       = {{Qwen Team}},
  year         = {2026},
  howpublished = {Blog post, 17 February 2026},
  url          = {https://www.alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894}
}
```
Verified: Alibaba Cloud blog page fetched (title, date 17 Feb 2026, credited to the Qwen Team). No arXiv technical report for the base Qwen3.5 models was found; only "Qwen3.5-Omni Technical Report" (arXiv 2604.15804) exists. The blog does not mention the 4B size; cite the Hugging Face model card for Qwen3.5-4B separately (not checked here).
Summary: Announces Qwen3.5 as natively multimodal (early text-vision fusion), starting with Qwen3.5-397B-A17B.
Relation: The family of our main model (Qwen3.5-4B).

```bibtex
@inproceedings{hu2022lora,
  title     = {{LoRA}: Low-Rank Adaptation of Large Language Models},
  author    = {Hu, Edward J. and Shen, Yelong and Wallis, Phillip and Allen-Zhu, Zeyuan and Li, Yuanzhi and Wang, Shean and Wang, Lu and Chen, Weizhu},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2022},
  url       = {https://arxiv.org/abs/2106.09685}
}
```
Verified: arXiv 2106.09685; ICLR 2022 poster page, OpenReview and mlanthology.
Summary: Freezes pretrained weights and trains low-rank update matrices, matching full fine-tuning with orders of magnitude fewer trainable parameters.
Relation: Our fine-tuning method.

```bibtex
@inproceedings{dettmers2023qlora,
  title     = {{QLoRA}: Efficient Finetuning of Quantized {LLMs}},
  author    = {Dettmers, Tim and Pagnoni, Artidoro and Holtzman, Ari and Zettlemoyer, Luke},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2305.14314}
}
```
Verified: arXiv 2305.14314; NeurIPS 2023 proceedings abstract page.
Summary: Backpropagates through a frozen 4-bit quantized model into LoRA adapters, fine-tuning 65B models on one 48 GB GPU while preserving 16-bit fine-tuning performance.
Relation: An option for fine-tuning larger VLMs on our 24 GB-limited cluster GPUs.

```bibtex
@article{wu2026evaluating,
  title   = {Evaluating {VLMs}' Spatial Reasoning Over Robot Motion: A Step Towards Robot Planning with Motion Preferences},
  author  = {Wu, Wenxi and Zhang, Jingjing and Brand{\~a}o, Martim},
  journal = {arXiv preprint arXiv:2603.13100},
  year    = {2026},
  note    = {First Workshop on Efficient Spatial Reasoning at ICLR 2026},
  url     = {https://arxiv.org/abs/2603.13100}
}
```
Verified: arXiv 2603.13100; Comments state the ICLR 2026 workshop.
Summary: Evaluates four VLMs on spatial reasoning over robot motion. Qwen2.5-VL reaches 71.4% zero-shot (best querying method) and 75% on a smaller model after fine-tuning; (per search snippet of the PDF, not checked) the training set had 98 examples.
Relation: One of the few explicit "fine-tune Qwen-VL on about 100 embodied examples" results; the gain is a few points.

```bibtex
@article{song2025maniplvmr1,
  title   = {{ManipLVM-R1}: Reinforcement Learning for Reasoning in Embodied Manipulation with Large Vision-Language Models},
  author  = {Song, Zirui and Ouyang, Guangxian and Li, Mingzhe and Ji, Yuheng and Wang, Chenxi and others},
  journal = {arXiv preprint arXiv:2505.16517},
  year    = {2025},
  url     = {https://arxiv.org/abs/2505.16517}
}
```
Verified: arXiv 2505.16517 (13 authors).
Summary: Replaces SFT with RL from verifiable rewards (an affordance-perception reward and a trajectory-match reward) to reduce dependence on annotations and improve out-of-domain generalization.
Relation: An RLVR alternative for our point fine-tuning: point-in-mask is a natural verifiable reward.

## 9. Learning from human corrections

```bibtex
@article{shi2024yell,
  title   = {Yell At Your Robot: Improving On-the-Fly from Language Corrections},
  author  = {Shi, Lucy Xiaoyang and Hu, Zheyuan and Zhao, Tony Z. and Sharma, Archit and Pertsch, Karl and Luo, Jianlan and Levine, Sergey and Finn, Chelsea},
  journal = {arXiv preprint arXiv:2403.12910},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.12910}
}
```
Verified: arXiv 2403.12910.
Summary: Humans give verbal corrections to a hierarchical policy. The corrections are used online and in an iterative retraining scheme that improves the high-level policy without extra teleoperation.
Relation: Iterative retraining from human corrections collected during use, structurally the same as our correct/reject → LoRA rounds.

```bibtex
@article{zha2023distilling,
  title   = {Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections},
  author  = {Zha, Lihan and Cui, Yuchen and Lin, Li-Heng and Kwon, Minae and Arenas, Montserrat Gonzalez and Zeng, Andy and Xia, Fei and Sadigh, Dorsa},
  journal = {arXiv preprint arXiv:2311.10678},
  year    = {2023},
  url     = {https://arxiv.org/abs/2311.10678}
}
```
Verified: arXiv 2311.10678.
Summary: DROC distills and retrieves knowledge from online human language corrections for LLM-based manipulation to reduce repeated interventions.
Relation: A memory/retrieval (non-fine-tuning) way to use corrections; a contrast to our LoRA approach.

## 10. AR / MR task-guidance systems with LLMs/VLMs (closest applied work)

```bibtex
@inproceedings{zhao2025guided,
  title     = {Guided Reality: Generating Visually-Enriched {AR} Task Guidance with {LLMs} and Vision Models},
  author    = {Zhao, Ada Yi and Gunturu, Aditya and Do, Ellen Yi-Luen and Suzuki, Ryo},
  booktitle = {ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2508.03547}
}
```
Verified: arXiv 2508.03547; Comments "To appear at UIST 2025".
Summary: Generates step-by-step AR instructions with LLMs, picks a type of visual guidance per step, and uses vision models to localize key interaction points in the real world. User study with N=16.
Relation: The closest AR system: per-step plan plus localized highlight in the room. It neither checks step completion nor collects data for fine-tuning.

```bibtex
@article{sun2026jarvis,
  title   = {{JARVIS}: A Just-in-Time Augmented Reality {VLM}-Powered Instruction System for Cross-Reality Task Guidance},
  author  = {Sun, Yusi and Jiang, Ying and Lu, Jiayin and Yang, Yin and Kuo, Yong-Hong and Jiang, Chenfanfu},
  journal = {arXiv preprint arXiv:2604.10108},
  year    = {2026},
  url     = {https://arxiv.org/abs/2604.10108}
}
```
Verified: arXiv 2604.10108 (arXiv metadata spells the fourth author "yang, Yin").
Summary: VLM-driven AR instruction system with step-by-step guidance from one prompt, real-time state verification and adaptive visual feedback. Within-subjects study with N=14.
Relation: Combines VLM planning with state verification in AR, close to our plan + step check. No pointing model or fine-tuning loop.

```bibtex
@article{bellos2025towards,
  title   = {Towards Effective Human-in-the-Loop Assistive {AI} Agents},
  author  = {Bellos, Filippos and Li, Yayuan and Shu, Cary and Day, Ruey and Siskind, Jeffrey M. and Corso, Jason J.},
  journal = {arXiv preprint arXiv:2507.18374},
  year    = {2025},
  url     = {https://arxiv.org/abs/2507.18374}
}
```
Verified: arXiv 2507.18374.
Summary: An evaluation framework and multimodal dataset of human-AI interactions for procedural tasks, plus an AR-equipped AI agent; reports that AI guidance improves task completion.
Relation: An AR assistant with human-in-the-loop evaluation; relevant to how we evaluate users following our guidance.

---

## Closing synthesis

### What is established
- **LLM/VLM planning works at the step level, but must be grounded and closed-loop.** SayCan (affordance-weighted LLM), Inner Monologue (feedback, including success detection, fed back to the planner) and PaLM-E/ViLa (image-conditioned planning) established that foundation models decompose household instructions well. Grounding and verification are the weak points. EmbodiedBench: best model 28.9% average, poor at low-level manipulation; EgoPlan-Bench: GPT-4V 37.98% on egocentric next-step multiple choice.
- **Pointing is now the standard interface between VLM reasoning and action.** Molmo/PixMo, RoboPoint, Gemini Robotics-ER, RoboRefer, Embodied-R1, MolmoAct and MolmoPoint all output image points for objects, parts or free space. Off-the-shelf generic VLMs are weak at it unless trained with pointing data: PointArena, Qwen2-VL-7B 17.4% vs Qwen2.5-VL-7B (with PixMo) 52.3%; RoboPoint, GPT-4o 15.28% on RoboRefIt.
- **Point → SAM mask** is a common pattern (Molmo builds its pointing ground truth from SAM masks on the annotated points; Set-of-Mark uses SAM masks as prompts). Our pipeline uses it as the user-facing output.
- **Success/failure detection with VLMs** is established (SuccessVQA, AHA, RoboFAC, GVL, ProgressLM, R2VLM). Egocentric/in-the-wild success detection remains the hardest domain (SuccessVQA). Open small models lag closed ones on progress (OpenGVL: about 70% of closed-source performance).
- **Fine-tuning VLMs on embodied data helps substantially in-domain.** RT-2, OpenVLA, RoboPoint, AHA, RoboFAC, EgoPlan-IT and PhysObjects all report it. LoRA is enough: OpenVLA LoRA r=32 reaches 68.2% vs 69.7% full fine-tuning while training about 1.4% of parameters on one A100.
- **Human corrections can be recycled into training** (Yell At Your Robot: iterative retraining from verbal corrections; DROC: retrieval of corrections; RoboVQA: intervention-based evaluation and data). This supports our accept/correct/reject → LoRA loop. No verified work does this for an AR assistant's pointing model; that is our gap.

### How big are gains from (small-scale) embodied fine-tuning? (verified numbers)
| Work | Data | Gain |
|---|---|---|
| EgoPlan-Bench (EgoPlan-IT) | 50K planning QA (+ other mixed data) | Video-LLaMA 28.58% → 51.83% (+23.25 pts) on EgoPlan-Val |
| RoboPoint | ~660K synthetic pairs, 10K scenes | Point-in-mask 49.82 vs GPT-4o 15.28 (RoboRefIt), 46.77 vs 29.06 (Where2Place); +21.8% accuracy, +30.5% downstream success |
| PointArena | pointing supervision (PixMo) | Qwen2-VL-7B 17.4% → Qwen2.5-VL-7B 52.3% (different model versions, not a controlled ablation) |
| OpenVLA | 10-150 demonstrations per task | LoRA ≈ full fine-tuning (68.2 vs 69.7% success); beats Diffusion Policy by 20.4% |
| AHA | synthetic failure data | +10.3% over GPT-4o ICL; +21.4% downstream success as sub-task verifier |
| RoboFAC | 78,623 QA pairs | +34.1% failure-analysis accuracy vs GPT-4o; +29.1% relative as VLA supervisor |
| RoboRefer | 20M QA (SFT + RFT) | +17.4% over Gemini-2.5-Pro on RefSpatial-Bench |
| RoboVQA | 829K video-text pairs | 46% lower cognitive intervention rate than zero-shot SOTA VLM |
| Wu et al. 2026 | ~98 examples (example count from a search snippet; not checked) | 71.4% zero-shot → 75% after fine-tuning (smaller model) |
| EgoPlan-Bench2 | none (multimodal CoT prompting) | +10.24 for GPT-4V, a training-free reference |

Takeaway: with tens to hundreds of thousands of in-domain samples, gains of +10 to +35 accuracy points over the base model or GPT-4o are typical. Very few papers fine-tune on hundreds of samples. The one verified case (about 100 examples) gives a few points, and OpenVLA shows that 10-150 demonstrations per task suffice for adaptation. Expect our small, verified data rounds to give single-digit to low-double-digit point gains on in-domain pointing/step-check. Report them per round, with a held-out scene/object split to show it is not memorization; ProgressLM and AHA both stress generalization to disjoint tasks.

### Standard metrics to align our benchmark with
- **Pointing (object, part, place):** point-in-mask accuracy, i.e. 1 if the predicted point lies inside the ground-truth region mask. Used by RoboPoint (RoboRefIt, Where2Place), Gemini Robotics-ER (Paco-LVIS for parts, Pixmo-Point, Where2Place) and PointArena/Point-Bench (first point only); RoboRefer reports it as "success rate". Molmo adds multi-point precision/recall/F1 with Hungarian matching to SAM masks. Recommendation: report point-in-mask accuracy separately for the target object, the part (when the step names one) and the place region. Optionally also report normalized pixel distance to the mask, and mask IoU of the SAM output vs ground-truth masks (mIoU as in Li et al. 2025). Heatmap metrics (KLD/SIM/NSS on AGD20K, AffordanceLLM) apply only to dense affordance maps, not points.
- **Planning:** next-step accuracy against human-verified answers (EgoPlan: 4-way multiple choice, accuracy); task/subtask success rate (EmbodiedBench); human intervention rate (RoboVQA's "cognitive intervention rate"), which maps directly onto our correct/reject rate per step.
- **Step completion / success detection:** binary success classification from observations (SuccessVQA formulation; report accuracy plus precision/recall or F1, since classes are imbalanced), failure-detection accuracy (AHA, RoboFAC), task verification (EgoTV), progress estimation (GVL, OpenGVL, ProgressLM, R2VLM). Our BEFORE/NOW check is a SuccessVQA-style binary judgment; report accuracy and false-positive rate ("done" when not done is the costly error).
- **Possible external test sets:** Where2Place (100 real images, placement), RoboRefIt, Point-Bench affordance category, Paco-LVIS (parts), RoboAfford-Eval (338 samples), EgoPlan-Bench (egocentric planning), ERQA.

### Closest works to ours
1. **RoboPoint**: language → image keypoints for objects and placement regions, with AR assistance named as an application, point-in-mask evaluation, and gains from instruction tuning. It is a robotics model without a step check or human-in-the-loop data loop.
2. **Gemini Robotics-ER / RoboBrain 2.0 / Embodied-R1**: one embodied VLM for planning plus pointing on objects, parts and free space. They are robot-oriented and large or proprietary; we run a 4B open model for a human user.
3. **Guided Reality and JARVIS**: LLM/VLM-generated per-step AR guidance with localized visual cues (Guided Reality) and VLM state verification (JARVIS). Neither uses a pointing VLM with SAM masks, nor fine-tunes on collected interactions.
4. **HoloAssist**: MR-headset egocentric guided-task data with mistake/intervention labels; our system yields similar data with a model in the loop.
5. **SuccessVQA / AHA / R2VLM**: VLM step-success checking; R2VLM tracks the same completed/active/pending subtask structure.
6. **Yell At Your Robot / RoboVQA**: improvement from human corrections and interventions, the learning-loop analogue of our accept/correct/reject → LoRA rounds.

---

## Unverified
- (none of the listed entries is unverified). Two partial caveats:
  - Wu et al. 2026: the "98 examples" training-set size and the ">20% gain for Qwen2.5-VL-7B" figure come from a search-engine snippet of the PDF, not from the abstract I checked. The abstract gives only 71.4% zero-shot and 75% after fine-tuning.
  - Molmo2: CVPR 2026 oral status seen only as a search-result listing (cvpr.thecvf.com/virtual/2026/oral/40278), so it is cited as arXiv.
- Not included because a venue/version could not be confirmed in time, though the arXiv pages exist: MOKA and Yell At Your Robot are cited as arXiv preprints, although they may have appeared at RSS 2024 (not verified).
- Searched for but not found: a Qwen3.5 base-model technical report on arXiv (only the Qwen3.5-Omni report, arXiv 2604.15804, exists); cite the blog/model card instead.
