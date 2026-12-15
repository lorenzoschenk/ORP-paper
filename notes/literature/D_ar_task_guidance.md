# D: AR/MR task guidance, procedural assistants, egocentric procedural datasets, mistake/step detection, AR cue design

Search date: 2026-12-15. Every entry below was checked against at least one primary page (arXiv abstract page, CVF / ACL / PMLR page, or Crossref DOI metadata from `api.crossref.org`, which mirrors the publisher record). Author lists were taken from those pages. "Crossref" means the DOI resolved there with that title, venue, pages and author list.

---

## 1. LLM/VLM-driven AR task assistants (closest to our system)

```bibtex
@inproceedings{zhao2025guided,
  title     = {Guided Reality: Generating Visually-Enriched AR Task Guidance with LLMs and Vision Models},
  author    = {Zhao, Ada Yi and Gunturu, Aditya and Do, Ellen Yi-Luen and Suzuki, Ryo},
  booktitle = {Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2025},
  doi       = {10.1145/3746059.3747784},
  url       = {https://arxiv.org/abs/2508.03547}
}
```
Verified: arXiv 2508.03547 abstract page ("To appear at UIST 2025"); Crossref DOI 10.1145/3746059.3747784 (UIST '25, pp. 1-15).
Summary: An LLM generates step-by-step instructions, picks one of five visual guidance types per step, and a vision model locates the interaction points in the real scene so the guidance is anchored in space.
Relation: The closest HCI system to ours: LLM plan + vision grounding + spatial AR visuals. We differ by grounding with point-to-mask (SAM 2) and a target spotlight/dimming, arcs and bent arrows tied to measured depth, VLM step-completion checks, accept/correct/reject interaction, and turning verified answers into fine-tuning data.

```bibtex
@inproceedings{srinidhi2024xair,
  title     = {XaiR: An XR Platform that Integrates Large Language Models with the Physical World},
  author    = {Srinidhi, Sruti and Lu, Edward and Rowe, Anthony},
  booktitle = {2024 IEEE International Symposium on Mixed and Augmented Reality (ISMAR)},
  pages     = {759--767},
  year      = {2024},
  doi       = {10.1109/ISMAR62088.2024.00091}
}
```
Verified: Crossref DOI (ISMAR 2024, pp. 759-767, 3 authors); NSF PAR record par.nsf.gov/biblio/10628224; CMU news (Best Student Paper, ISMAR 2024).
Summary: A headset "reality encoder" sends pose-tagged images and audio to a server-side multimodal-LLM backend; a "reality decoder" maps returned 2D coordinates back onto a 3D model of the room. Evaluated with a cognitive assistant for tasks such as making coffee.
Relation: Architecturally almost identical to ours (pose-tagged capture, server VLM, back-projection to world). We add mask grounding, motion cues (arcs, turn arrows), per-step VLM verification, user correction, and a data-collection loop for fine-tuning an open VLM (Qwen).

```bibtex
@inproceedings{li2025satori,
  title     = {Satori: Towards Proactive AR Assistant with Belief-Desire-Intention User Modeling},
  author    = {Li, Chenyi and Wu, Guande and Chan, Gromit Yeuk-Yin and Turakhia, Dishita G. and Castelo Quispe, Sonia and Li, Dong and Welch, Leslie and Silva, Claudio and Qian, Jing},
  booktitle = {Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems},
  year      = {2025},
  doi       = {10.1145/3706598.3714188},
  url       = {https://arxiv.org/abs/2410.16668}
}
```
Verified: arXiv 2410.16668 abstract page; Crossref DOI 10.1145/3706598.3714188 (CHI '25, pp. 1-24; Crossref title includes the Japanese characters "悟り").
Summary: A proactive AR assistant that uses a multimodal LLM with a Belief-Desire-Intention user model to infer the user's goal and next step; a 16-participant within-subject study found it comparable to designer-built Wizard-of-Oz guidance.
Relation: Same "MLLM predicts next step from egocentric view" core. Satori focuses on when/what to proactively show; we focus on spatial grounding of the action (mask, place, motion) and on human verification as a training signal.

```bibtex
@article{mcgowan2025tim,
  title   = {Design and Implementation of the Transparent, Interpretable, and Multimodal ({TIM}) {AR} Personal Assistant},
  author  = {McGowan, Erin and Rulff, Joao and Castelo, Sonia and Wu, Guande and Chen, Shaoyu and Lopez, Roque and Steers, Bea and Roman, Iran R. and Dias, F{\'a}bio F. and Qian, Jing and Solunke, Parikshit and Middleton, Michael and McKendrick, Ryan and Silva, Cl{\'a}udio T.},
  journal = {IEEE Computer Graphics and Applications},
  volume  = {45},
  number  = {1},
  pages   = {28--42},
  year    = {2025},
  doi     = {10.1109/MCG.2025.3549696},
  url     = {https://arxiv.org/abs/2504.02197}
}
```
Verified: arXiv 2504.02197 abstract page (accepted to IEEE CG&A); Crossref DOI (vol. 45, no. 1, pp. 28-42).
Summary: The DARPA Perceptually-enabled Task Guidance (PTG) system from NYU: a HoloLens task-guidance assistant that perceives user and scene (object, action, step detection) and gives adaptive just-in-time feedback, configurable per domain (e.g., recipes, medical procedures).
Relation: The reference "full-stack" AR task-guidance assistant; it relies on task-specific perception models and predefined procedures, whereas we plan open-vocabulary from a spoken goal with a VLM and add a correction/data-collection loop.

```bibtex
@article{castelo2024argus,
  title   = {{ARGUS}: Visualization of {AI}-Assisted Task Guidance in {AR}},
  author  = {Castelo, Sonia and Rulff, Joao and McGowan, Erin and Steers, Bea and Wu, Guande and Chen, Shaoyu and Roman, Iran and Lopez, Roque and Brewer, Ethan and Zhao, Chen and Qian, Jing and Cho, Kyunghyun and He, He and Sun, Qi and Vo, Huy and Bello, Juan and Krone, Michael and Silva, Claudio},
  journal = {IEEE Transactions on Visualization and Computer Graphics},
  volume  = {30},
  number  = {1},
  pages   = {1313--1323},
  year    = {2024},
  doi     = {10.1109/TVCG.2023.3327396},
  url     = {https://arxiv.org/abs/2308.06246}
}
```
Verified: arXiv 2308.06246 abstract page (18 authors, accepted to TVCG); Crossref DOI 10.1109/TVCG.2023.3327396 (vol. 30, no. 1, pp. 1313-1323; IEEE VIS 2023).
Summary: Visual analytics tool for developers of AR assistants: visualizes the headset's sensor streams and the ML outputs (object, action, step detection) live and offline over recorded sessions.
Relation: Shows the need for session logging and inspection of model outputs in AR assistants; our `data/sessions/` logs (frames, responses, masks, user verdicts) serve a similar debugging role and additionally become training data.

```bibtex
@inproceedings{wu2024artist,
  title     = {{ARTiST}: Automated Text Simplification for Task Guidance in Augmented Reality},
  author    = {Wu, Guande and Qian, Jing and Castelo Quispe, Sonia and Chen, Shaoyu and Rulff, Jo{\~a}o and Silva, Claudio},
  booktitle = {Proceedings of the CHI Conference on Human Factors in Computing Systems (CHI '24)},
  year      = {2024},
  doi       = {10.1145/3613904.3642772},
  url       = {https://arxiv.org/abs/2402.18797}
}
```
Verified: arXiv 2402.18797; Crossref DOI 10.1145/3613904.3642772 (CHI '24, pp. 1-24). Note: one search snippet gave DOI ...3642669, which Crossref resolves to an unrelated paper; use ...3642772.
Summary: Few-shot GPT-3 prompting with an error-aware calibration simplifies AR task text for a small HMD field of view; a 16-person study showed fewer errors and lower cognitive load.
Relation: Part of the PTG/TIM line; supports our choice to keep text minimal and carry the instruction in spatial visuals (mask highlight, arcs, arrows) rather than text.

```bibtex
@article{bohus2024sigma,
  title   = {{SIGMA}: An Open-Source Interactive System for Mixed-Reality Task Assistance Research},
  author  = {Bohus, Dan and Andrist, Sean and Saw, Nick and Paradiso, Ann and Chakraborty, Ishani and Rad, Mahdi},
  journal = {arXiv preprint arXiv:2405.13035},
  year    = {2024},
  url     = {https://arxiv.org/abs/2405.13035}
}
```
Verified: arXiv 2405.13035 abstract page.
Summary: Microsoft Research's open-source HoloLens 2 platform (with server-side compute) that uses large language and vision models to coach users through multi-step procedures, intended as a research testbed.
Relation: Direct open-source counterpart for HoloLens; our system is a Quest 3 / passthrough-camera analogue with VLM-based grounding, step verification and a data-collection mode.

```bibtex
@inproceedings{dogan2024augmented,
  title     = {Augmented Object Intelligence with {XR-Objects}},
  author    = {Dogan, Mustafa Doga and Gonzalez, Eric J. and Ahuja, Karan and Du, Ruofei and Cola{\c{c}}o, Andrea and Lee, Johnny and Gonzalez-Franco, Mar and Kim, David},
  booktitle = {Proceedings of the 37th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2024},
  doi       = {10.1145/3654777.3676379},
  url       = {https://arxiv.org/abs/2404.13274}
}
```
Verified: arXiv 2404.13274 (UIST 2024 comment); Crossref DOI 10.1145/3654777.3676379.
Summary: Combines real-time object segmentation/classification with a multimodal LLM so any physical object gets a context menu in XR without pre-registration.
Relation: Same building blocks (segmentation + MLLM in passthrough XR), but object-centric Q&A rather than step-by-step task guidance.

```bibtex
@inproceedings{lee2025sensible,
  title     = {Sensible Agent: A Framework for Unobtrusive Interaction with Proactive {AR} Agents},
  author    = {Lee, Geonsun and Xia, Min and Numan, Nels and Qian, Xun and Li, David and Chen, Yanhe and Kulshrestha, Achin and Chatterjee, Ishan and Zhang, Yinda and Manocha, Dinesh and Kim, David and Du, Ruofei},
  booktitle = {Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2025},
  doi       = {10.1145/3746059.3747748},
  url       = {https://arxiv.org/abs/2509.09255}
}
```
Verified: arXiv 2509.09255; Crossref DOI 10.1145/3746059.3747748 (UIST '25).
Summary: A proactive AR agent that uses egocentric context (gaze, hand availability, noise) to decide what help to offer and through which modality; 10-participant study, rated less intrusive than a voice-prompted baseline.
Relation: Informs our interaction design (minimal, low-effort accept/correct/reject); our agent is user-initiated per goal, not proactive.

```bibtex
@inproceedings{pu2025promemassist,
  title     = {{ProMemAssist}: Exploring Timely Proactive Assistance Through Working Memory Modeling in Multi-Modal Wearable Devices},
  author    = {Pu, Kevin and Zhang, Ting and Sendhilnathan, Naveen and Freitag, Sebastian and Sodhi, Raj and Jonker, Tanya R.},
  booktitle = {Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2025},
  doi       = {10.1145/3746059.3747770},
  url       = {https://arxiv.org/abs/2507.21378}
}
```
Verified: arXiv 2507.21378 ("Accepted to UIST'25"); Crossref DOI 10.1145/3746059.3747770.
Summary: Smart-glasses system that models the wearer's working memory from multimodal sensing to time proactive help; 12-participant study vs an LLM baseline.
Relation: Related wearable-assistant work on timing; complements our step-wise, user-paced guidance.

```bibtex
@article{wu2026generative,
  title   = {Generative Tutorial: Towards Live Contextualized Visual Instructions for Physical Tasks},
  author  = {Wu, Muzhe and Li, Zuchen and Wang, Xu and Guo, Anhong},
  journal = {arXiv preprint arXiv:2609.24955},
  year    = {2026},
  url     = {https://arxiv.org/abs/2609.24955}
}
```
Verified: arXiv 2609.24955 abstract page (v1, 21 Sep 2026, no venue listed). A search snippet said the client is Quest 3 / Unity 6 with a Gemini backend; that detail was not on the abstract page, so treat it as unconfirmed.
Summary: An AR prototype that proactively generates goal images and demonstration videos matched to the user's current workspace; a 24-person lab study beat pre-authored guidance on task quality and time between step confirmations.
Relation: Very recent, concurrent work on generated, context-matched physical-task guidance in passthrough MR; it generates images/videos, we ground actions directly in the room (mask, arc, arrow) and verify steps.

```bibtex
@article{huang2024vinci,
  title   = {Vinci: A Real-time Embodied Smart Assistant based on Egocentric Vision-Language Model},
  author  = {Huang, Yifei and Xu, Jilan and Pei, Baoqi and He, Yuping and Chen, Guo and Yang, Lijin and Chen, Xinyuan and Wang, Yaohui and Nie, Zheng and Liu, Jinyao and Fan, Guoshun and Lin, Dechen and Fang, Fang and Li, Kunpeng and Yuan, Chang and Wang, Yali and Qiao, Yu and Wang, Limin},
  journal = {arXiv preprint arXiv:2412.21080},
  year    = {2024},
  url     = {https://arxiv.org/abs/2412.21080}
}
```
Verified: arXiv 2412.21080 abstract page.
Summary: Always-on egocentric VLM assistant on portable devices that answers questions over current and past observations, plans tasks, and generates step-by-step visual demonstrations.
Relation: Egocentric VLM planning assistant without spatial AR grounding; shows the CV community's direction toward the assistant we build in MR.

```bibtex
@article{bellos2025towards,
  title   = {Towards Effective Human-in-the-Loop Assistive {AI} Agents},
  author  = {Bellos, Filippos and Li, Yayuan and Shu, Cary and Day, Ruey and Siskind, Jeffrey M. and Corso, Jason J.},
  journal = {arXiv preprint arXiv:2507.18374},
  year    = {2025},
  url     = {https://arxiv.org/abs/2507.18374}
}
```
Verified: arXiv 2507.18374 abstract page.
Summary: An evaluation framework and multimodal dataset for measuring how AI guidance affects task performance, errors and learning, plus an AR agent evaluated with humans on tasks from cooking to battlefield medicine.
Relation: PTG-programme work on evaluating AR assistants with users; useful for our evaluation protocol (completion, errors).

```bibtex
@inproceedings{verghese2025user,
  title     = {User-in-the-Loop Evaluation of Multimodal {LLMs} for Activity Assistance},
  author    = {Verghese, Mrinal and Chen, Brian and Eghbalzadeh, Hamid and Nagarajan, Tushar and Desai, Ruta},
  booktitle = {2025 IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  pages     = {1144--1154},
  year      = {2025},
  doi       = {10.1109/WACV61041.2025.00119},
  url       = {https://arxiv.org/abs/2408.03160}
}
```
Verified: arXiv 2408.03160; Crossref DOI (WACV 2025, pp. 1144-1154); CVF open-access page.
Summary: Compares Socratic vs. end-to-end multimodal-LLM assistants for multi-step cooking, offline and in an 18-participant study with Aria glasses; offline metrics did not predict online usefulness.
Relation: Strong argument for our in-headset, user-in-the-loop evaluation instead of offline-only benchmarks.

```bibtex
@inproceedings{arakawa2024prism,
  title     = {{PrISM-Observer}: Intervention Agent to Help Users Perform Everyday Procedures Sensed using a Smartwatch},
  author    = {Arakawa, Riku and Yakura, Hiromu and Goel, Mayank},
  booktitle = {Proceedings of the 37th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2024},
  doi       = {10.1145/3654777.3676350},
  url       = {https://arxiv.org/abs/2407.16785}
}
```
Verified: Crossref DOI 10.1145/3654777.3676350 (UIST '24); arXiv 2407.16785.
Summary: Tracks procedure steps from smartwatch sensing and intervenes with timely reminders or missed-step alerts (wound care, cooking, latte making).
Relation: Step tracking and mistake intervention without vision; our step-completion check uses VLM judgements on photos instead.

```bibtex
@inproceedings{lee2024cookar,
  title     = {{CookAR}: Affordance Augmentations in Wearable {AR} to Support Kitchen Tool Interactions for People with Low Vision},
  author    = {Lee, Jaewook and Tjahjadi, Andrew D. and Kim, Jiho and Yu, Junpu and Park, Minji and Zhang, Jiawen and Froehlich, Jon E. and Tian, Yapeng and Zhao, Yuhang},
  booktitle = {Proceedings of the 37th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2024},
  doi       = {10.1145/3654777.3676449},
  url       = {https://arxiv.org/abs/2407.13515}
}
```
Verified: arXiv 2407.13515; Crossref DOI 10.1145/3654777.3676449.
Summary: Head-mounted AR (Quest 2 + stereo camera) with a fine-tuned affordance segmentation model that overlays grabbable vs hazardous parts of kitchen tools; low-vision users preferred part-level overlays to whole-object highlights.
Relation: Closest prior work on segmentation-mask highlighting of the part to grasp; supports our part-vs-whole mask selection (smallest mask when the subaction names a part) and mask-shaped highlight.

```bibtex
@inproceedings{chen2023papertoplace,
  title     = {{PaperToPlace}: Transforming Instruction Documents into Spatialized and Context-Aware Mixed Reality Experiences},
  author    = {Chen, Chen and Nguyen, Cuong and Hoffswell, Jane and Healey, Jennifer and Bui, Trung and Weibel, Nadir},
  booktitle = {Proceedings of the 36th Annual ACM Symposium on User Interface Software and Technology (UIST)},
  year      = {2023},
  doi       = {10.1145/3586183.3606832},
  url       = {https://arxiv.org/abs/2308.13924}
}
```
Verified: arXiv 2308.13924; Crossref DOI 10.1145/3586183.3606832.
Summary: Converts paper instructions into MR step cards anchored near the relevant object and placed to avoid occluding the work area; two 12-person studies.
Relation: Spatial placement of instructions; we instead generate the plan from a spoken goal and draw the instruction on the object itself.

```bibtex
@inproceedings{wang2024gvoila,
  title     = {{G-VOILA}: Gaze-Facilitated Information Querying in Daily Scenarios},
  author    = {Wang, Zeyu and Shi, Yuanchun and Wang, Yuntao and Yao, Yuchen and Yan, Kun and Wang, Yuhan and Ji, Lei and Xu, Xuhai and Yu, Chun},
  journal   = {Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies},
  volume    = {8},
  number    = {2},
  pages     = {1--33},
  year      = {2024},
  doi       = {10.1145/3659623},
  url       = {https://arxiv.org/abs/2405.07652}
}
```
Verified: Crossref DOI 10.1145/3659623 (IMWUT 8(2)); arXiv 2405.07652.
Summary: Combines gaze, egocentric view and spoken questions to disambiguate queries to an MLLM on smart glasses; user-enactment and evaluation studies.
Relation: Gaze-conditioned VLM querying; a possible extension of our voice-goal input (Quest 3 has no eye tracking, so we rely on speech + view).

```bibtex
@article{konrad2024gazegpt,
  title   = {{GazeGPT}: Augmenting Human Capabilities using Gaze-contingent Contextual {AI} for Smart Eyewear},
  author  = {Konrad, Robert and Padmanaban, Nitish and Buckmaster, J. Gabriel and Boyle, Kevin C. and Wetzstein, Gordon},
  journal = {arXiv preprint arXiv:2401.17217},
  year    = {2024},
  url     = {https://arxiv.org/abs/2401.17217}
}
```
Verified: arXiv 2401.17217 abstract page (no venue listed).
Summary: Uses eye tracking to select the object the wearer looks at as context for an LLM assistant; gaze selection was faster and more accurate than head/body pointing.
Relation: Alternative target-selection channel; our target selection comes from the VLM's point, corrected by the user's drag when wrong.

```bibtex
@inproceedings{zhang2025proactive,
  title     = {Proactive Assistant Dialogue Generation from Streaming Egocentric Videos},
  author    = {Zhang, Yichi and Dong, Xin Luna and Lin, Zhaojiang and Madotto, Andrea and Kumar, Anuj and Damavandi, Babak and Chai, Joyce and Moon, Seungwhan},
  booktitle = {Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  pages     = {12044--12068},
  year      = {2025},
  doi       = {10.18653/v1/2025.emnlp-main.605},
  url       = {https://aclanthology.org/2025.emnlp-main.605/}
}
```
Verified: ACL Anthology BibTeX (2025.emnlp-main.605); arXiv 2506.05904.
Summary: ProAssist: 30k synthetic assistant dialogues over 479 h of egocentric procedural video, plus a streaming MLLM that decides when and what to say.
Relation: Data-driven training of task assistants from egocentric video; our data-collection mode produces verified, spatially grounded (point/mask/place) samples instead of dialogue.

```bibtex
@inproceedings{chen2024videollm,
  title     = {{VideoLLM-online}: Online Video Large Language Model for Streaming Video},
  author    = {Chen, Joya and Lv, Zhaoyang and Wu, Shiwei and Lin, Kevin Qinghong and Song, Chenan and Gao, Difei and Liu, Jia-Wei and Gao, Ziteng and Mao, Dongxing and Shou, Mike Zheng},
  booktitle = {2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {18407--18418},
  year      = {2024},
  doi       = {10.1109/CVPR52733.2024.01742},
  url       = {https://arxiv.org/abs/2406.11816}
}
```
Verified: arXiv 2406.11816 ("CVPR 2024"); Crossref DOI.
Summary: A video LLM trained for streaming dialogue that can narrate egocentric video in real time (Ego4D) at >10 FPS.
Relation: Streaming alternative to our frame-by-frame request design (one photo per step / check).

---

## 2. Egocentric procedural datasets and benchmarks

```bibtex
@inproceedings{wang2023holoassist,
  title     = {{HoloAssist}: an Egocentric Human Interaction Dataset for Interactive {AI} Assistants in the Real World},
  author    = {Wang, Xin and Kwon, Taein and Rad, Mahdi and Pan, Bowen and Chakraborty, Ishani and Andrist, Sean and Bohus, Dan and Feniello, Ashley and Tekin, Bugra and Frujeri, Felipe Vieira and Joshi, Neel and Pollefeys, Marc},
  booktitle = {2023 IEEE/CVF International Conference on Computer Vision (ICCV)},
  pages     = {20213--20224},
  year      = {2023},
  doi       = {10.1109/ICCV51070.2023.01854},
  url       = {https://arxiv.org/abs/2309.17024}
}
```
Verified: arXiv 2309.17024 (ICCV 2023); Crossref DOI (12 authors).
Summary: 166 h of HoloLens 2 recordings where a performer does physical tasks while a remote instructor guides and corrects them; benchmarks for mistake detection, intervention prediction and hand forecasting.
Relation: The key dataset for AR assistants; its instructor interventions are human corrections, analogous to our users' corrections, but HoloAssist records a human instructor while we record corrections of a model's predictions as fine-tuning labels.

```bibtex
@inproceedings{grauman2022ego4d,
  title     = {{Ego4D}: Around the World in 3,000 Hours of Egocentric Video},
  author    = {Grauman, Kristen and Westbury, Andrew and Byrne, Eugene and Chavis, Zachary and Furnari, Antonino and others},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2022},
  url       = {https://arxiv.org/abs/2110.07058}
}
```
Verified: arXiv 2110.07058 (comment: CVPR 2022).
Summary: About 3,000+ hours of daily-life egocentric video from many locations worldwide, with benchmarks (episodic memory, hands and objects, forecasting, etc.).
Relation: Foundation egocentric corpus behind many egocentric VLMs; our data is narrower (task photos + grounded action labels) but verified per step.

```bibtex
@inproceedings{grauman2024egoexo4d,
  title     = {{Ego-Exo4D}: Understanding Skilled Human Activity from First- and Third-Person Perspectives},
  author    = {Grauman, Kristen and Westbury, Andrew and Torresani, Lorenzo and Kitani, Kris and Malik, Jitendra and others},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2311.18259}
}
```
Verified: arXiv 2311.18259 (expanded version of the CVPR 2024 paper).
Summary: Synchronized egocentric (Aria) and exocentric video of skilled activities (cooking, repair, etc.) with keystep, proficiency and expert-commentary annotations.
Relation: Keystep recognition / procedure understanding benchmark relevant to our subtask planning and step checking.

```bibtex
@article{damen2022rescaling,
  title   = {Rescaling Egocentric Vision: Collection, Pipeline and Challenges for {EPIC-KITCHENS-100}},
  author  = {Damen, Dima and Doughty, Hazel and Farinella, Giovanni Maria and Furnari, Antonino and Kazakos, Evangelos and Ma, Jian and Moltisanti, Davide and Munro, Jonathan and Perrett, Toby and Price, Will and Wray, Michael},
  journal = {International Journal of Computer Vision},
  volume  = {130},
  number  = {1},
  pages   = {33--55},
  year    = {2022},
  doi     = {10.1007/s11263-021-01531-2},
  url     = {https://arxiv.org/abs/2006.13256}
}
```
Verified: arXiv 2006.13256 ("Accepted at IJCV"); Crossref DOI (IJCV 130(1):33-55, published online Oct 2021).
Summary: 100 h of unscripted kitchen activity with dense verb/noun action narrations.
Relation: Household kitchen domain matching ours; also the image source CookAR used for affordance labels.

```bibtex
@inproceedings{sener2022assembly101,
  title     = {{Assembly101}: A Large-Scale Multi-View Video Dataset for Understanding Procedural Activities},
  author    = {Sener, Fadime and Chatterjee, Dibyadip and Shelepov, Daniel and He, Kun and Singhania, Dipika and Wang, Robert and Yao, Angela},
  booktitle = {2022 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {21064--21074},
  year      = {2022},
  doi       = {10.1109/CVPR52688.2022.02042},
  url       = {https://arxiv.org/abs/2203.14712}
}
```
Verified: arXiv 2203.14712 (CVPR 2022); Crossref DOI.
Summary: Multi-view (incl. egocentric) video of toy-vehicle assembly/disassembly with fine/coarse actions and mistake annotations.
Relation: Standard benchmark for procedural mistake detection; motivates step-level verification.

```bibtex
@inproceedings{hazra2023egotv,
  title     = {{EgoTV}: Egocentric Task Verification from Natural Language Task Descriptions},
  author    = {Hazra, Rishi and Chen, Brian and Rai, Akshara and Kamra, Nitin and Desai, Ruta},
  booktitle = {2023 IEEE/CVF International Conference on Computer Vision (ICCV)},
  pages     = {15371--15383},
  year      = {2023},
  doi       = {10.1109/ICCV51070.2023.01414},
  url       = {https://arxiv.org/abs/2303.16975}
}
```
Verified: arXiv 2303.16975 (ICCV 2023); Crossref DOI.
Summary: Benchmark (synthetic + real) for verifying from egocentric video whether a multi-step task was done as described in language; neuro-symbolic baseline.
Relation: Formalizes our "is this step done?" check; we do it per step with a VLM on before/after photos, with user override.

```bibtex
@article{chen2023egoplan,
  title   = {{EgoPlan-Bench}: Benchmarking Multimodal Large Language Models for Human-Level Planning},
  author  = {Chen, Yi and Ge, Yuying and Ge, Yixiao and Ding, Mingyu and Li, Bohao and Wang, Rui and Xu, Ruifeng and Shan, Ying and Liu, Xihui},
  journal = {arXiv preprint arXiv:2312.06722},
  year    = {2023},
  url     = {https://arxiv.org/abs/2312.06722}
}
```
Verified: arXiv 2312.06722 abstract page (v3 June 2024; no venue on the page).
Summary: Benchmark of MLLM next-action planning from egocentric video and a goal; MLLMs fall far short of humans; EgoPlan-IT instruction-tuning data improves them.
Relation: Exactly our VLM's planning sub-problem (goal + egocentric view → next subaction); also precedent for instruction-tuning an MLLM on egocentric planning data, as our data-collection mode does.

```bibtex
@inproceedings{peddi2024captaincook4d,
  title     = {{CaptainCook4D}: A Dataset for Understanding Errors in Procedural Activities},
  author    = {Peddi, Rohith and Arya, Shivvrat and Challa, Bharath and Pallapothula, Likhitha and Vyas, Akshay and Gouripeddi, Bhavya and Wang, Jikai and Zhang, Qifan and Komaragiri, Vasundhara and Ragan, Eric and Ruozzi, Nicholas and Xiang, Yu and Gogate, Vibhav},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS), Datasets and Benchmarks Track},
  year      = {2024},
  url       = {https://arxiv.org/abs/2312.14556}
}
```
Verified: arXiv 2312.14556 (accepted to NeurIPS 2024 D&B).
Summary: 94 h of egocentric 4D cooking recordings, with recipes followed correctly or with deliberate errors; benchmarks for error recognition and step localization.
Relation: Household-cooking errors dataset; relevant to evaluating our step checks and future mistake feedback.

```bibtex
@inproceedings{song2023ego4dgoalstep,
  title     = {{Ego4D Goal-Step}: Toward Hierarchical Understanding of Procedural Activities},
  author    = {Song, Yale and Byrne, Eugene and Nagarajan, Tushar and Wang, Huiyu and Martin, Miguel and Torresani, Lorenzo},
  booktitle = {Advances in Neural Information Processing Systems 36 (NeurIPS), Datasets and Benchmarks Track},
  pages     = {38863--38886},
  year      = {2023},
  doi       = {10.52202/075280-1688}
}
```
Verified: Crossref DOI 10.52202/075280-1688; NeurIPS 2023 poster page (neurips.cc/virtual/2023/poster/73705).
Summary: Goal-step-substep annotations over Ego4D (48k step segments, 430 h).
Relation: Same goal → subtask hierarchy our planner produces.

```bibtex
@inproceedings{wong2022assistq,
  title     = {{AssistQ}: Affordance-Centric Question-Driven Task Completion for Egocentric Assistant},
  author    = {Wong, Benita and Chen, Joya and Wu, You and Lei, Stan Weixian and Mao, Dongxing and Gao, Difei and Shou, Mike Zheng},
  booktitle = {Computer Vision -- ECCV 2022},
  series    = {Lecture Notes in Computer Science},
  pages     = {485--501},
  year      = {2022},
  doi       = {10.1007/978-3-031-20059-5_28},
  url       = {https://arxiv.org/abs/2203.04203}
}
```
Verified: arXiv 2203.04203 (accepted by ECCV 2022); Crossref DOI.
Summary: Task where an egocentric assistant answers "how do I ..." with step-by-step actions grounded on the button/part to press, learned from instructional videos.
Relation: Same affordance-centric "which part to act on next" output as our point-on-part grounding.

```bibtex
@inproceedings{schoonbeek2024industreal,
  title     = {{IndustReal}: A Dataset for Procedure Step Recognition Handling Execution Errors in Egocentric Videos in an Industrial-Like Setting},
  author    = {Schoonbeek, Tim J. and Houben, Tim and Onvlee, Hans and de With, Peter H.N. and van der Sommen, Fons},
  booktitle = {2024 IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  pages     = {4353--4362},
  year      = {2024},
  doi       = {10.1109/WACV57701.2024.00431},
  url       = {https://arxiv.org/abs/2310.17323}
}
```
Verified: arXiv 2310.17323 (WACV 2024); Crossref DOI.
Summary: Multimodal egocentric recordings of an industrial-like (toy) assembly task with execution/procedural errors; defines procedure step recognition (PSR): was each step completed correctly.
Relation: PSR is the formal version of our VLM step-completion check.

```bibtex
@article{lv2024aria,
  title   = {Aria Everyday Activities Dataset},
  author  = {Lv, Zhaoyang and Charron, Nicholas and Moulon, Pierre and Gamino, Alexander and Peng, Cheng and Sweeney, Chris and Miller, Edward and Tang, Huixuan and others},
  journal = {arXiv preprint arXiv:2402.13349},
  year    = {2024},
  url     = {https://arxiv.org/abs/2402.13349}
}
```
Verified: arXiv 2402.13349 abstract page (24 authors as listed there; a search snippet noted the PDF order may differ, so check the PDF before final use).
Summary: 143 egocentric multimodal sequences recorded with Project Aria glasses, with 3D trajectories, point clouds, eye gaze and speech transcripts.
Relation: Example of glasses-based egocentric data collection with pose; our data comes from a passthrough MR headset and adds human-verified action labels.

```bibtex
@article{engel2023projectaria,
  title   = {Project Aria: A New Tool for Egocentric Multi-Modal {AI} Research},
  author  = {Engel, Jakob and Somasundaram, Kiran and Goesele, Michael and Sun, Albert and Gamino, Alexander and others},
  journal = {arXiv preprint arXiv:2308.13561},
  year    = {2023},
  url     = {https://arxiv.org/abs/2308.13561}
}
```
Verified: arXiv 2308.13561 abstract page (74 authors).
Summary: Describes Meta's Aria research glasses and tooling for recording egocentric multimodal data with calibrated poses.
Relation: The dominant hardware for egocentric data collection; we use the Quest 3 passthrough camera API, which adds display/feedback (AR) to collection.

---

## 3. Mistake / step / success detection

```bibtex
@inproceedings{lee2024error,
  title     = {Error Detection in Egocentric Procedural Task Videos},
  author    = {Lee, Shih-Po and Lu, Zijia and Zhang, Zekun and Hoai, Minh and Elhamifar, Ehsan},
  booktitle = {2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {18655--18666},
  year      = {2024},
  doi       = {10.1109/CVPR52733.2024.01765}
}
```
Verified: Crossref DOI; CVF open-access page (Lee_Error_Detection_in_Egocentric_Procedural_Task_Videos_CVPR_2024_paper).
Summary: EgoPER dataset (~28 h, five cooking tasks) with error types (omission, addition, modification, slip, correction) and a step-prototype method trained only on correct videos.
Relation: Mistake detection in household (kitchen) procedures from egocentric video.

```bibtex
@inproceedings{flaborea2024prego,
  title     = {{PREGO}: Online Mistake Detection in {PRocedural} {EGOcentric} Videos},
  author    = {Flaborea, Alessandro and D'Amely di Melendugno, Guido Maria and Plini, Leonardo and Scofano, Luca and De Matteis, Edoardo and Furnari, Antonino and Farinella, Giovanni Maria and Galasso, Fabio},
  booktitle = {2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {18483--18492},
  year      = {2024},
  doi       = {10.1109/CVPR52733.2024.01749},
  url       = {https://arxiv.org/abs/2404.01933}
}
```
Verified: arXiv 2404.01933 (CVPR 2024); Crossref DOI.
Summary: Online mistake detection comparing the recognized current action with the next action an LLM-based symbolic reasoner anticipates.
Relation: Uses an LLM to anticipate the next step, like our planner; our system turns the anticipated step into a visual instruction instead of a mistake flag.

```bibtex
@inproceedings{du2023vision,
  title     = {Vision-Language Models as Success Detectors},
  author    = {Du, Yuqing and Konyushkova, Ksenia and Denil, Misha and Raju, Akhil and Landon, Jessica and Hill, Felix and de Freitas, Nando and Cabi, Serkan},
  booktitle = {Proceedings of The 2nd Conference on Lifelong Learning Agents (CoLLAs)},
  series    = {Proceedings of Machine Learning Research},
  volume    = {232},
  pages     = {120--136},
  year      = {2023},
  url       = {https://proceedings.mlr.press/v232/du23b.html}
}
```
Verified: PMLR page v232/du23b; arXiv 2303.07280.
Summary: Frames task success detection as VQA with a fine-tuned Flamingo; generalizes better than bespoke reward models, but in-the-wild egocentric human video remains hard.
Relation: Direct precedent for our VLM "is the step done?" photo check.

```bibtex
@article{bacharidis2025vision,
  title   = {Vision-Based Mistake Analysis in Procedural Activities: A Review of Advances and Challenges},
  author  = {Bacharidis, Konstantinos and Argyros, Antonis A.},
  journal = {arXiv preprint arXiv:2510.19292},
  year    = {2025},
  url     = {https://arxiv.org/abs/2510.19292}
}
```
Verified: arXiv 2510.19292 abstract page.
Summary: Survey of datasets, metrics and methods for detecting and anticipating mistakes in procedural activities.
Relation: Single citation to cover the mistake-detection landscape.

---

## 4. AR instructions vs. traditional media, and AR visual cue design

```bibtex
@inproceedings{tang2003comparative,
  title     = {Comparative effectiveness of augmented reality in object assembly},
  author    = {Tang, Arthur and Owen, Charles and Biocca, Frank and Mou, Weimin},
  booktitle = {Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '03)},
  pages     = {73--80},
  year      = {2003},
  doi       = {10.1145/642611.642626}
}
```
Verified: Crossref DOI (CHI 2003, pp. 73-80); bibtex.github.io CHI-2003-TangOBM entry.
Summary: Early controlled experiment on the relative effectiveness of spatially overlaid AR instructions vs. traditional media in an assembly task (abstract confirmed; specific condition list and effect sizes not re-read; commonly cited for fewer errors and lower mental effort with AR, check the paper before quoting numbers).
Relation: Foundational evidence that in-situ registered instructions beat paper/screens; motivates world-anchored cues.

```bibtex
@article{henderson2011exploring,
  title   = {Exploring the Benefits of Augmented Reality Documentation for Maintenance and Repair},
  author  = {Henderson, Steven and Feiner, Steven},
  journal = {IEEE Transactions on Visualization and Computer Graphics},
  volume  = {17},
  number  = {10},
  pages   = {1355--1368},
  year    = {2011},
  doi     = {10.1109/TVCG.2010.245}
}
```
Verified: Crossref DOI (TVCG 17(10):1355-1368).
Summary: Mechanics in an armored-vehicle turret located tasks faster with registered AR than with untracked HMD text/graphics or a flat-panel manual, sometimes with less head movement, and rated AR intuitive and satisfying.
Relation: Classic evidence for registered cues that direct attention to the target location.

```bibtex
@inproceedings{funk2016interactive,
  title     = {Interactive worker assistance: comparing the effects of in-situ projection, head-mounted displays, tablet, and paper instructions},
  author    = {Funk, Markus and Kosch, Thomas and Schmidt, Albrecht},
  booktitle = {Proceedings of the 2016 ACM International Joint Conference on Pervasive and Ubiquitous Computing (UbiComp '16)},
  pages     = {934--939},
  year      = {2016},
  doi       = {10.1145/2971648.2971706}
}
```
Verified: Crossref DOI (UbiComp '16, pp. 934-939; Crossref stores only the short title "Interactive worker assistance"; full title from DBLP/Stuttgart records in search results).
Summary: Compares in-situ projection, HMD, tablet and paper instructions for manual assembly. Per a secondary summary (Nowak et al., CHI EA 2020), paper and in-situ projection were faster and more accurate than tablet and HMD; the paper's own numbers were not read.
Relation: Cautionary result that HMD guidance is not automatically better; motivates our evaluation against a non-AR baseline and careful cue design.

```bibtex
@inproceedings{renner2017attention,
  title     = {Attention guiding techniques using peripheral vision and eye tracking for feedback in augmented-reality-based assistance systems},
  author    = {Renner, Patrick and Pfeiffer, Thies},
  booktitle = {2017 IEEE Symposium on 3D User Interfaces (3DUI)},
  pages     = {186--194},
  year      = {2017},
  doi       = {10.1109/3DUI.2017.7893338}
}
```
Verified: Crossref DOI (3DUI 2017, pp. 186-194).
Summary: Compares attention-guiding techniques, including cues that work in peripheral vision and eye-tracking-based feedback, for directing users to targets with a small-FOV smart-glasses AR assistance system (assembly context); evaluated mainly on task performance.
Relation: Background for our choice of a dimming spotlight that guides attention even when the target is not centred.

```bibtex
@inproceedings{seeliger2021exploring,
  title     = {Exploring the Effect of Visual Cues on Eye Gaze During {AR}-Guided Picking and Assembly Tasks},
  author    = {Seeliger, Arne and Merz, Gerrit and Holz, Christian and Feuerriegel, Stefan},
  booktitle = {2021 IEEE International Symposium on Mixed and Augmented Reality Adjunct (ISMAR-Adjunct)},
  pages     = {159--164},
  year      = {2021},
  doi       = {10.1109/ISMAR-Adjunct54149.2021.00041},
  url       = {https://arxiv.org/abs/2108.04669}
}
```
Verified: arXiv 2108.04669; Crossref DOI.
Summary: HoloLens 2 study (n=12) of eight AR cues (in/out of view, static/dynamic, sequential/simultaneous); cue type significantly changes gaze behaviour.
Relation: Evidence that cue design matters measurably; supports comparing our mask spotlight against simpler markers.

```bibtex
@article{liu2022precueing,
  title   = {Precueing Object Placement and Orientation for Manual Tasks in Augmented Reality},
  author  = {Liu, Jen-Shuo and Tversky, Barbara and Feiner, Steven},
  journal = {IEEE Transactions on Visualization and Computer Graphics},
  volume  = {28},
  number  = {11},
  pages   = {3799--3809},
  year    = {2022},
  doi     = {10.1109/TVCG.2022.3203111}
}
```
Verified: Crossref DOI (TVCG 28(11):3799-3809); NSF PAR PDF (par.nsf.gov/servlets/purl/10388730).
Summary: Compares visualizations for cueing/precueing translation and rotation of physical objects; the best rotation cue splits information between the manipulated object and its destination.
Relation: Directly relevant to our move arcs (start-to-destination) and bent turning arrows.

```bibtex
@inproceedings{liu2022sequential,
  title     = {Precueing Sequential Rotation Tasks in Augmented Reality},
  author    = {Liu, Jen-Shuo and Tversky, Barbara and Feiner, Steven},
  booktitle = {Proceedings of the 28th ACM Symposium on Virtual Reality Software and Technology (VRST)},
  pages     = {1--11},
  year      = {2022},
  doi       = {10.1145/3562939.3565641}
}
```
Verified: Crossref DOI (VRST '22).
Summary: Studies circular-arrow rotation cues and how many future steps to precue in sequential rotation tasks.
Relation: Design reference for our bent-arrow turning cue and for chaining successive move arcs.

```bibtex
@inproceedings{cheng2022towards,
  title     = {Towards Understanding Diminished Reality},
  author    = {Cheng, Yi Fei and Yin, Hang and Yan, Yukang and Gugenheimer, Jan and Lindlbauer, David},
  booktitle = {CHI Conference on Human Factors in Computing Systems (CHI '22)},
  year      = {2022},
  doi       = {10.1145/3491102.3517452}
}
```
Verified: Crossref DOI (CHI '22, pp. 1-16).
Summary: Studies how people perceive diminishing (removing/dimming) real objects in MR and how diminishing distractors affects task performance.
Relation: Our spotlight darkens everything except the target, a diminished-reality technique for attention; this paper grounds that choice.

```bibtex
@article{dey2018systematic,
  title   = {A Systematic Review of 10 Years of Augmented Reality Usability Studies: 2005 to 2014},
  author  = {Dey, Arindam and Billinghurst, Mark and Lindeman, Robert W. and Swan, J. Edward},
  journal = {Frontiers in Robotics and AI},
  volume  = {5},
  year    = {2018},
  doi     = {10.3389/frobt.2018.00037}
}
```
Verified: Crossref DOI.
Summary: Classifies 291 AR papers / 369 user studies by area, design and measures.
Relation: Reference for standard AR user-study measures and designs.

```bibtex
@inproceedings{merino2020evaluating,
  title     = {Evaluating Mixed and Augmented Reality: A Systematic Literature Review (2009-2019)},
  author    = {Merino, Leonel and Schwarzl, Magdalena and Kraus, Matthias and Sedlmair, Michael and Schmalstieg, Dieter and Weiskopf, Daniel},
  booktitle = {2020 IEEE International Symposium on Mixed and Augmented Reality (ISMAR)},
  pages     = {438--451},
  year      = {2020},
  doi       = {10.1109/ISMAR50242.2020.00069}
}
```
Verified: Crossref DOI.
Summary: Review of 458 MR/AR evaluation papers: which methods, measures and study types are used.
Relation: Justifies our evaluation measures in an ISMAR-style paper.

---

## 5. MR systems that turn user input/corrections into training data

```bibtex
@article{jaykumar2024iteach,
  title   = {{iTeach}: In the Wild Interactive Teaching for Failure-Driven Adaptation of Robot Perception},
  author  = {Jaykumar P, Jishnu and Salvato, Cole and Bomnale, Vinaya and Wang, Jikai and Bhardwaj, Ayush and Kim, Jin-Ryong and Xiang, Yu},
  journal = {arXiv preprint arXiv:2410.09072},
  year    = {2024},
  url     = {https://arxiv.org/abs/2410.09072}
}
```
Verified: arXiv 2410.09072 abstract page (current title of v5; earlier versions were titled "iTeach: Interactive Teaching for Robot Perception using Mixed Reality").
Summary: A HoloLens 2 user sees a robot's segmentation output in situ, corrects failures (with gaze/voice), the labels are propagated by a video segmentation model, and the model is fine-tuned and redeployed.
Relation: The closest "MR correction → fine-tuning" loop we found; it corrects a perception model for a robot, we correct a VLM's plan/grounding for a human and turn each verified answer into a VLM fine-tuning sample.

```bibtex
@inproceedings{chen2025arcap,
  title     = {{ARCap}: Collecting High-Quality Human Demonstrations for Robot Learning with Augmented Reality Feedback},
  author    = {Chen, Sirui and Wang, Chen and Nguyen, Kaden and Fei-Fei, Li and Liu, C. Karen},
  booktitle = {2025 IEEE International Conference on Robotics and Automation (ICRA)},
  pages     = {8291--8298},
  year      = {2025},
  doi       = {10.1109/ICRA55743.2025.11128717},
  url       = {https://arxiv.org/abs/2410.08464}
}
```
Verified: arXiv 2410.08464; Crossref DOI (ICRA 2025); project page tml.stanford.edu/ARCap.
Summary: Portable AR data collection: shows a retargeted virtual robot during human demonstrations so novices collect executable, high-quality robot data.
Relation: AR feedback during data collection improves data quality; our data-collection mode likewise shows the model's prediction in situ so the human verifies/corrects before the sample is stored.

---

## Unverified

None of the cited entries remain unverified. Items seen but not added (not checked deeply enough or out of scope): Kosch et al. 2017 worker assistance; "Egocentric Co-Pilot" (arXiv 2603.01104); EgoOops (arXiv 2410.05343); Quandt & Freitag and Daling & Schlittmeier reviews of AR assembly; FocusAdapt (arXiv 2608.30108, ID not confirmed); ARISE (arXiv 2612.00146). DOIs for Ego4D (CVPR 2022) and Ego-Exo4D (CVPR 2024) proceedings were not looked up; the entries cite the arXiv versions.

---

## Closing synthesis

### What is established
- **AR instructions help, but not unconditionally.** Registered in-situ AR has advantages over traditional media (Tang 2003) and helps locate targets faster (Henderson & Feiner 2011), yet HMD instructions were reported slower and less accurate than paper and in-situ projection (Funk 2016, per a secondary summary). Cue design matters measurably (Renner & Pfeiffer 2017; Seeliger 2021; Liu/Tversky/Feiner 2022 for translation/rotation cues; Cheng 2022 on diminishing reality).
- **Egocentric procedural understanding is a mature CV benchmark area**: large datasets (Ego4D, Ego-Exo4D, EPIC-KITCHENS-100, Assembly101, HoloAssist, CaptainCook4D, EgoPER, IndustReal, Goal-Step) and tasks for step recognition, task verification (EgoTV, PSR), mistake detection (PREGO, EgoPER) and MLLM planning (EgoPlan-Bench). MLLMs are still far from human-level egocentric planning, and offline scores do not predict usefulness to a person (Verghese 2025).
- **LLM/VLM-driven AR assistants exist since 2023-2025**: TIM/ARGUS/ARTiST/Satori (NYU, DARPA PTG), SIGMA (MSR), XaiR (CMU, ISMAR'24), Guided Reality (UIST'25), XR-Objects (UIST'24), Sensible Agent and ProMemAssist (UIST'25), Vinci, Generative Tutorial (2026 preprint). Most use either fixed task models (TIM) or bounding boxes / 2D points / text and generated media; few combine open-vocabulary planning with precise segmentation-mask highlighting.
- **MR correction-as-supervision** is established for robotics (iTeach, ARCap) but we found no AR *human-task assistant* that logs users' accept/correct/reject verdicts on a VLM's plan and grounding as fine-tuning data.

### Closest systems and how we differ
| System | Overlap | Our difference |
|---|---|---|
| XaiR (ISMAR'24) | Headset sends pose-tagged images to server MLLM; 2D output mapped to 3D; coffee-making assistant | SAM 2 mask from VLM point, mask-shaped spotlight with dimming, move arcs and turn arrows on measured depth, per-step VLM completion check, user correction loop, fine-tuning data |
| Guided Reality (UIST'25) | LLM plans steps, picks visual guidance type, vision model locates interaction points | Open VLM (Qwen) on own GPU, part-level masks, step verification from photos, data-collection mode |
| TIM / Satori (PTG) | MLLM-based next-step reasoning in AR, user studies | Spoken arbitrary goal, no per-task perception models, explicit spatial affordance grounding |
| SIGMA (MSR) | Open-source MR task-assistance platform with LLM + vision | Quest 3 passthrough camera, grounding visuals, verification and training loop |
| CookAR (UIST'24) | Segmentation-based part highlighting on a Quest | General task planning instead of fixed affordance classes |
| iTeach / ARCap | In-situ MR feedback turns into training data | For a human assistant's VLM, not a robot policy/perception model |
| HoloAssist | Human corrections during guided tasks (instructor) | Corrections of a model's predictions, captured as labeled training samples |

### Venues and fit
- **CHI / UIST**: the main home of LLM-driven AR assistants (Satori, ARTiST, Guided Reality, XR-Objects, Sensible Agent, ProMemAssist, CookAR, PaperToPlace). Fits if the contribution is the interaction design (grounded cues, accept/correct/reject, two modes) with a controlled user study.
- **ISMAR / IEEE VR / TVCG**: AR systems and cue design (XaiR best student paper at ISMAR'24, Liu/Feiner TVCG, Seeliger ISMAR-Adjunct, Merino ISMAR review). Fits a systems + perception-to-AR rendering contribution (depth-at-capture, mask SDF spotlight, back-projection with capture pose).
- **IMWUT / UbiComp**: wearable/procedural assistants (G-VOILA, Funk 2016).
- **CVPR / ICCV / WACV / NeurIPS D&B**: if the contribution is the dataset or a fine-tuned VLM benchmark (HoloAssist, EgoTV, EgoPlan-Bench, CaptainCook4D, Verghese WACV'25).
- **CoRL / ICRA / RSS**: only if the collected data is pitched for robot learning (ARCap ICRA'25, iTeach); weaker fit otherwise.

### Typical evaluation measures
- **Objective performance**: task completion time, per-step time, error counts / error types (omission, wrong object, wrong place, order), task success rate, time to locate the target, number of assistance requests or corrections (Tang 2003; Henderson & Feiner 2011; Funk 2016; Liu 2022; Satori; ARTiST; Generative Tutorial uses time between step confirmations).
- **Subjective workload and usability**: NASA-TLX (ARTiST reports reduced cognitive load), SUS, custom Likert items (readability, intrusiveness, trust, preference), semi-structured interviews.
- **Behavioral**: eye gaze / head movement (Seeliger 2021; Henderson & Feiner 2011).
- **Model-side**: step recognition / verification accuracy, mistake-detection F1/AUC, planning accuracy on benchmarks (EgoPlan-Bench, EgoTV, IndustReal PSR); grounding accuracy (point-in-mask, IoU). Verghese 2025 cautions that these offline metrics do not predict user-in-the-loop usefulness, which argues for reporting both.
- **Typical study design**: within-subjects, 10-24 participants, AR vs baseline (paper/tablet/voice-only or Wizard-of-Oz), counterbalanced tasks.
