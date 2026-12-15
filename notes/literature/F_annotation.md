# F. Human-in-the-loop annotation: efficiency, biases, data engines, learning from corrections

Area: model-assisted annotation and its efficiency and biases; data engines; learning from corrections for
LLMs/VLMs/robots; LLM/VLM labels instead of humans; in-situ / egocentric annotation; crowdsourcing quality control;
measuring label quality. Every entry below was checked against a real page (arXiv abs, ACL Anthology, CVF/PMLR/ICLR
proceedings, ACM DOI listing via DBLP/Crossref, PMC, publisher page). The summary numbers were read from the paper's
abstract or full text (ar5iv HTML) unless stated.

Groups: A. data engines and verification speed (vision) | B. pre-annotation / anchoring in labelling |
C. automation bias / over-reliance (HCI) | D. LLM/VLM labels vs human labels, distillation |
E. learning from corrections / deployment data | F. in-situ / egocentric annotation |
G. crowdsourcing QC and label-quality measurement | H. self-training feedback loops (risk of learning own habits)

---

## A. Data engines and the cost of verification vs drawing

```bibtex
@article{kirillov2023segment,
  title   = {Segment Anything},
  author  = {Kirillov, Alexander and Mintun, Eric and Ravi, Nikhila and Mao, Hanzi and Rolland, Chloe and Gustafson, Laura and Xiao, Tete and Whitehead, Spencer and Berg, Alexander C. and Lo, Wan-Yen and Doll{\'a}r, Piotr and Girshick, Ross},
  journal = {arXiv preprint arXiv:2304.02643},
  note    = {ICCV 2023},
  year    = {2023},
  url     = {https://arxiv.org/abs/2304.02643}
}
```
Verified: arXiv abs page (title, 12 authors); data-engine numbers read from the ar5iv full text.
Summary: Three-stage data engine (assisted-manual, semi-automatic, fully automatic) producing SA-1B (1.1B masks).
In the assisted-manual stage annotators clicked with SAM in the loop and fixed masks with brush/eraser; time per
mask fell from 34 s to 14 s as the model was retrained (6.5x faster than COCO polygon masks, ~2x slower than
extreme-point boxes); masks per image rose 20 → 44. In the semi-automatic stage (annotators add what the model
missed) time went back up to 34 s/mask. Annotators were told to move on if a mask took >30 s.
Relation: The canonical "model-in-the-loop, retrain, repeat" data engine; our app is a data engine for a VLM
planner/pointer whose human verifies in place. Note the semi-automatic stage: when the easy cases are pre-filled,
human time per remaining label goes up again - expect accept-only clicks to be cheap and corrections expensive.

```bibtex
@inproceedings{ravi2025sam,
  title     = {{SAM} 2: Segment Anything in Images and Videos},
  author    = {Ravi, Nikhila and Gabeur, Valentin and Hu, Yuan-Ting and Hu, Ronghang and Ryali, Chaitanya and Ma, Tengyu and Khedr, Haitham and R{\"a}dle, Roman and Rolland, Chloe and Gustafson, Laura and Mintun, Eric and Pan, Junting and Alwala, Kalyan Vasudev and Carion, Nicolas and Wu, Chao-Yuan and Girshick, Ross and Doll{\'a}r, Piotr and Feichtenhofer, Christoph},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  note      = {arXiv:2408.00714},
  url       = {https://arxiv.org/abs/2408.00714}
}
```
Verified: arXiv abs page (authors); ICLR 2025 proceedings page (venue); ar5iv full text for data-engine numbers.
Summary: Video data engine in three phases: SAM per frame 37.8 s/frame → SAM + SAM 2 Mask 7.4 s/frame (5.1x)
→ full SAM 2 in the loop 4.5 s/frame (8.4x), with only ~19% of frames edited in phase 3. A separate set of
annotators verifies every masklet as satisfactory/unsatisfactory; unsatisfactory ones go back for refinement; auto
masklets pass the same check. Quality vs phase 1 measured as mask alignment (IoU > 0.75: 86.4% / 89.1%).
Relation: Strong evidence that "edit the model's proposal" can be several times faster at comparable quality,
and an example of a separate verification pass - the pattern we want for our blind second-label subset.

```bibtex
@inproceedings{papadopoulos2016we,
  title     = {We Don't Need No Bounding-Boxes: Training Object Class Detectors Using Only Human Verification},
  author    = {Papadopoulos, Dim P. and Uijlings, Jasper R. R. and Keller, Frank and Ferrari, Vittorio},
  booktitle = {Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {854--863},
  year      = {2016},
  url       = {https://openaccess.thecvf.com/content_cvpr_2016/html/Papadopoulos_We_Dont_Need_CVPR_2016_paper.html}
}
```
Verified: CVF open access page and arXiv 1602.08405 (ar5iv full text for numbers).
Summary: Detector proposes boxes, humans only answer yes/no, detector retrains, repeat. A yes/no verification took
1.6 s on average (2.4 s for a richer 5-way variant) vs the cited 26 s to draw a box (42 s with quality control);
total annotation time cut 6-9x for detectors close to fully supervised. Verification errors: 14.8% wrong "yes",
8.5% wrong "no", errors concentrated on small objects; "a slight bias towards Yes, i.e. humans tend to be
slightly more lenient" than the IoU criterion.
Relation: Closest classic analogue of our "accept with one click" loop, including the per-label speed gain AND
a measured accept (yes) bias. Their method of scoring human verifications against ground truth is a template for
our blind subset.

```bibtex
@inproceedings{papadopoulos2017extreme,
  title     = {Extreme Clicking for Efficient Object Annotation},
  author    = {Papadopoulos, Dim P. and Uijlings, Jasper R. R. and Keller, Frank and Ferrari, Vittorio},
  booktitle = {Proceedings of the IEEE International Conference on Computer Vision (ICCV)},
  pages     = {4930--4939},
  year      = {2017},
  url       = {https://openaccess.thecvf.com/content_iccv_2017/html/Papadopoulos_Extreme_Clicking_for_ICCV_2017_paper.html}
}
```
Verified: CVF open access page; arXiv 1708.02750.
Summary: Annotators click four extreme points instead of dragging a box: 7 s per box, about 5x faster than
conventional box drawing, with boxes of similar quality.
Relation: Reference cost for "labelling from scratch" with a click interface; a desk point/box label from scratch
should be timed against such numbers.

```bibtex
@inproceedings{bearman2016what,
  title     = {What's the Point: Semantic Segmentation with Point Supervision},
  author    = {Bearman, Amy and Russakovsky, Olga and Ferrari, Vittorio and Fei-Fei, Li},
  booktitle = {European Conference on Computer Vision (ECCV)},
  year      = {2016},
  note      = {arXiv:1506.02106},
  url       = {https://arxiv.org/abs/1506.02106}
}
```
Verified: arXiv abs page (v5) and ar5iv text for timings.
Summary: Measures crowd click times: median 2.4 s to click the first instance of a class, 0.9 s per additional
instance; with per-image overhead, 22.1 s/image for one point per class, only 1.1-1.2x the cost of image-level
labels and >10x cheaper than full per-pixel supervision.
Relation: Our label is a point plus a subtask string; this is the reference time for producing a point from scratch
(the expensive part at the desk is usually reading the scene/task, not the click).

```bibtex
@inproceedings{benenson2019large,
  title     = {Large-Scale Interactive Object Segmentation With Human Annotators},
  author    = {Benenson, Rodrigo and Popov, Stefan and Ferrari, Vittorio},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {11700--11709},
  year      = {2019},
  url       = {https://openaccess.thecvf.com/content_CVPR_2019/html/Benenson_Large-Scale_Interactive_Object_Segmentation_With_Human_Annotators_CVPR_2019_paper.html}
}
```
Verified: CVF open access page; arXiv 1903.10830.
Summary: Large real-annotator study of click-based interactive segmentation (2.5M instances on Open Images);
masks about 3x faster than polygon drawing with better quality; also studies how real annotators' clicks differ
from simulated ones.
Relation: Evidence for model-assisted speed-ups measured with real annotators (not simulated users) - our study
must also use real participants' timings.

```bibtex
@inproceedings{acuna2018efficient,
  title     = {Efficient Interactive Annotation of Segmentation Datasets With {Polygon-RNN++}},
  author    = {Acuna, David and Ling, Huan and Kar, Amlan and Fidler, Sanja},
  booktitle = {Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {859--868},
  year      = {2018},
  url       = {https://openaccess.thecvf.com/content_cvpr_2018/html/Acuna_Efficient_Interactive_Annotation_CVPR_2018_paper.html}
}
```
Verified: CVF open access page; arXiv 1803.09693.
Summary: Model predicts polygon vertices that the human corrects; ~50% fewer annotator clicks in interactive mode
on Cityscapes, and online fine-tuning on the annotator's corrections speeds up annotation on new domains.
Relation: Early "correct the model's proposal + fine-tune on corrections" loop; same structure as ours.

```bibtex
@article{kuznetsova2020open,
  title   = {The Open Images Dataset {V4}: Unified Image Classification, Object Detection, and Visual Relationship Detection at Scale},
  author  = {Kuznetsova, Alina and Rom, Hassan and Alldrin, Neil and Uijlings, Jasper and Krasin, Ivan and Pont-Tuset, Jordi and Kamali, Shahab and Popov, Stefan and Malloci, Matteo and Kolesnikov, Alexander and Duerig, Tom and Ferrari, Vittorio},
  journal = {International Journal of Computer Vision},
  year    = {2020},
  doi     = {10.1007/s11263-020-01316-z},
  url     = {https://arxiv.org/abs/1811.00982}
}
```
Verified: arXiv abs page (12 authors, "Accepted to IJCV 2020", DOI); verification protocol from the arXiv text via search.
Summary: Image-level labels are machine-proposed and then human-verified (present / absent); majority of 7 crowd
annotators, or 1-3 internal annotators depending on class difficulty. Boxes drawn with extreme clicking (~7.4 s/box).
Verification nearly removes false positives but cannot recover labels the machine never proposed.
Relation: Verification-only pipelines inherit the proposer's recall: humans in our accept-only path never add
what the model did not suggest. Their redundancy-by-difficulty rule is a cheap QC design.

## B. Pre-annotation, anchoring and accept bias in labelling

```bibtex
@inproceedings{fort2010influence,
  title     = {Influence of Pre-Annotation on {POS}-Tagged Corpus Development},
  author    = {Fort, Kar{\"e}n and Sagot, Beno{\^i}t},
  booktitle = {Proceedings of the Fourth Linguistic Annotation Workshop (LAW IV)},
  pages     = {56--63},
  year      = {2010},
  url       = {https://aclanthology.org/W10-1807/}
}
```
Verified: ACL Anthology page (authors, venue, pages). Findings only from the abstract as quoted in search results
(PDF text could not be extracted here).
Summary: Controlled experiments with taggers of varying accuracy; pre-annotation improves annotation speed and
quality (even a not-so-accurate tagger helps), but biases toward the pre-annotation do appear and must be taken
into account.
Relation: Early demonstration that pre-annotation helps speed yet biases; supports using several model
qualities (or injected errors) to measure how much the pre-label steers people.

```bibtex
@inproceedings{berzak2016anchoring,
  title     = {Anchoring and Agreement in Syntactic Annotations},
  author    = {Berzak, Yevgeni and Huang, Yan and Barbu, Andrei and Korhonen, Anna and Katz, Boris},
  booktitle = {Proceedings of the 2016 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  pages     = {2215--2224},
  year      = {2016},
  doi       = {10.18653/v1/D16-1239},
  url       = {https://aclanthology.org/D16-1239/}
}
```
Verified: ACL Anthology page; arXiv 1605.04481 abstract and ar5iv full text for the design and numbers.
Summary: Same 360 sentences annotated three ways: from scratch + human review ("Human Gold") vs human review of
Turbo parser output vs review of RBG parser output. Each parser scores higher on the gold derived from its own
output (avg +2.63 UAS / +3.88 LAS), parser-based golds overstate performance (~34-36% error reduction vs Human
Gold), and blind judges preferred Human Gold (~58-64%), most strongly where the reviewer approved parser-specific
output.
Relation: The key design template for our anchoring check: label a subset from scratch, blind to the model, and
compare (i) agreement and (ii) model scores on in-situ-verified vs blind labels. Also warns that evaluating our
fine-tuned model on its own verified labels will overestimate it.

```bibtex
@article{lingren2014evaluating,
  title   = {Evaluating the Impact of Pre-Annotation on Annotation Speed and Potential Bias: Natural Language Processing Gold Standard Development for Clinical Named Entity Recognition in Clinical Trial Announcements},
  author  = {Lingren, Todd and Deleger, Louise and Molnar, Katalin and Zhai, Haijun and Meinzen-Derr, Jareen and Kaiser, Megan and Stoutenborough, Laura and Li, Qi and Solti, Imre},
  journal = {Journal of the American Medical Informatics Association},
  volume  = {21},
  number  = {3},
  pages   = {406--413},
  year    = {2014},
  doi     = {10.1136/amiajnl-2013-001837},
  url     = {https://pmc.ncbi.nlm.nih.gov/articles/PMC3994857}
}
```
Verified: PMC full-text page (authors, abstract results); DBLP/Crossref record.
Summary: Dictionary-based pre-annotation saved 13.85-21.5% annotation time per entity type; no statistically
significant change in inter-annotator agreement or annotator performance, i.e. no detectable bias.
Relation: Counter-example: bias is not inevitable, but here the gain was modest and pre-annotations were
high-precision dictionary matches - unlike plausible-but-wrong VLM outputs. Their statistical test of bias
(IAA and performance vs gold, with vs without pre-annotation) is reusable.

```bibtex
@inproceedings{desmond2021increasing,
  title     = {Increasing the Speed and Accuracy of Data Labeling Through an {AI} Assisted Interface},
  author    = {Desmond, Michael and Ashktorab, Zahra and Brachman, Michelle and Brimijoin, Kristina and Duesterwald, Evelyn and Dugan, Casey and Finegan-Dollak, Catherine and Muller, Michael and Joshi, Narendra Nath and Pan, Qian and Sharma, Aabhas},
  booktitle = {26th International Conference on Intelligent User Interfaces (IUI '21)},
  pages     = {392--401},
  year      = {2021},
  doi       = {10.1145/3397481.3450698},
  url       = {https://arxiv.org/abs/2104.04122}
}
```
Verified: arXiv abs page (author order as above) + ar5iv full text (numbers); ACM DOI and pages from search.
NOTE: the DBLP/researchr key (DesmondMADDBFBS21) suggests the ACM version orders authors differently
(Desmond, Muller, Ashktorab, Dugan, Duesterwald, Brimijoin, Finegan-Dollak, Brachman, Sharma, ...) - check the ACM
page if citing the IUI version.
Summary: 54-participant study of label recommendations: accuracy 0.72 unassisted vs 0.79 / 0.78 with weak /
strong assistant; modest speed gains (9.36 s vs 8.81 s per item). When the assistant's top prediction was wrong,
participants still agreed with it in 11% (weak) / 26% (strong) of trials; agreement with the top suggestion was
45% / 64%; using "view more" (correct label not in shortlist) dropped accuracy to 60-66%.
Relation: Direct numbers on accepting wrong suggestions, rising with assistant strength - our VLM is "strong"
in the sense of being plausible. Supports logging accept-when-wrong on a blind subset.

```bibtex
@article{schroeder2025just,
  title   = {Just Put a Human in the Loop? Investigating {LLM}-Assisted Annotation for Subjective Tasks},
  author  = {Schroeder, Hope and Roy, Deb and Kabbara, Jad},
  journal = {arXiv preprint arXiv:2507.15821},
  year    = {2025},
  url     = {https://arxiv.org/abs/2507.15821}
}
```
Verified: arXiv abs page.
Summary: Pre-registered experiment, 410 annotators, >7,000 annotations: showing LLM suggestions did not speed
annotators up, raised their confidence, annotators strongly adopted the suggestions, the label distribution shifted
significantly, and evaluating LLMs on LLM-assisted labels significantly inflated measured performance.
Relation: The exact risk in our paper ("the model learns its own habits") plus the evaluation trap: our test set
must be labelled without model suggestions.

```bibtex
@article{beck2025bias,
  title   = {Bias in the Loop: How Humans Evaluate {AI}-Generated Suggestions},
  author  = {Beck, Jacob and Eckman, Stephanie and Kern, Christoph and Kreuter, Frauke},
  journal = {arXiv preprint arXiv:2509.08514},
  year    = {2025},
  url     = {https://arxiv.org/abs/2509.08514}
}
```
Verified: arXiv abs page.
Summary: Randomized experiment with 2,784 participants reviewing AI pre-annotations; manipulated early suggestion
quality, correction burden and incentives. Requiring corrections for flagged errors reduced engagement and
increased acceptance of incorrect suggestions; attitudes toward AI predicted performance (skeptics caught more
errors; automation-favourable participants over-relied).
Relation: Correction cost drives acceptance of wrong answers - in our app, correcting a point / subtask in place
must be cheap, or users will accept instead. Measure participants' AI attitude as a covariate.

```bibtex
@inproceedings{akter2025costs,
  title     = {Costs and Benefits of {AI}-Enabled Topic Modeling in {P-20} Research: The Case of School Improvement Plans},
  author    = {Akter, Syeda Sabrina and Hunter, Seth and Woo, David and Anastasopoulos, Antonios},
  booktitle = {Proceedings of the 20th Workshop on Innovative Use of NLP for Building Educational Applications (BEA 2025)},
  pages     = {460--476},
  year      = {2025},
  doi       = {10.18653/v1/2025.bea-1.34},
  url       = {https://aclanthology.org/2025.bea-1.34/}
}
```
Verified: ACL Anthology page.
Summary: User study of LLM-assisted qualitative coding: LLM assistance increases efficiency and lowers cost but
may introduce anchoring bias "that awareness prompts alone fail to mitigate".
Relation: Simply warning participants ("check carefully") is not enough as a mitigation in our protocol.

```bibtex
@article{gutierrez2025does,
  title   = {Does {AI} Assistance Preserve or Collapse Disagreement? A Study of Pre-Annotations in Ambiguous Video Labeling},
  author  = {Guti{\'e}rrez, Juan and Guti{\'e}rrez-Garc{\'i}a, Victor and Blanco-Murillo, Jos{\'e} Luis},
  journal = {arXiv preprint arXiv:2510.21798},
  note    = {Pluralistic Alignment Workshop at ICML 2026},
  year    = {2025},
  url     = {https://arxiv.org/abs/2510.21798}
}
```
Verified: arXiv abs page (v3, comment lists the ICML 2026 workshop).
Summary: Counterbalanced pilot (18 annotators, 180 sessions) with CLIP-based temporal pre-annotations: mean time
-23.11% (median per-annotator gain 35%); assistance raised inter-annotator consistency; authors caution that a
self-including consensus cannot rule out subtler semantic anchoring.
Relation: Higher agreement under assistance can mean convergence on the model rather than on truth - agreement
must be computed against blind labels, not between assisted annotators.

```bibtex
@article{kassemsbeyti2026model,
  title   = {From Model Uncertainty to Human Attention: Localization-Aware Visual Cues for Scalable Annotation Review},
  author  = {Kassem Sbeyti, Moussa and Holstein, Joshua and Spitzer, Philipp and Klein, Nadja and Satzger, Gerhard},
  journal = {arXiv preprint arXiv:2605.12303},
  year    = {2026},
  url     = {https://arxiv.org/abs/2605.12303}
}
```
Verified: arXiv abs page.
Summary: 120-participant study of reviewing model-proposed boxes: showing localization uncertainty made reviewers
faster and more accurate, shifting effort to uncertain boxes and away from well-localized ones; without cues,
subtly misplaced but confidently labelled boxes are under-inspected.
Relation: A concrete mitigation for spatial outputs like our point/mask: show uncertainty (or SAM mask score)
so users inspect the risky answers.

## C. Automation bias and over-reliance on AI suggestions

```bibtex
@article{parasuraman2010complacency,
  title   = {Complacency and Bias in Human Use of Automation: An Attentional Integration},
  author  = {Parasuraman, Raja and Manzey, Dietrich H.},
  journal = {Human Factors},
  volume  = {52},
  number  = {3},
  pages   = {381--410},
  year    = {2010},
  doi     = {10.1177/0018720810376055},
  url     = {https://pubmed.ncbi.nlm.nih.gov/21077562/}
}
```
Verified: PubMed record and SAGE DOI page (abstract).
Summary: Review/integrative model: automation bias causes omission and commission errors with imperfect aids,
occurs in novices and experts, is not prevented by training or instructions, and is driven by attention,
especially under multi-task load.
Relation: Our users verify while doing the household task (multi-task load), which the model predicts increases
complacency - an argument for measuring accept bias in situ, not assuming desk results transfer.

```bibtex
@article{goddard2012automation,
  title   = {Automation Bias: A Systematic Review of Frequency, Effect Mediators, and Mitigators},
  author  = {Goddard, Kate and Roudsari, Abdul and Wyatt, Jeremy C.},
  journal = {Journal of the American Medical Informatics Association},
  volume  = {19},
  number  = {1},
  pages   = {121--127},
  year    = {2012},
  doi     = {10.1136/amiajnl-2011-000089},
  url     = {https://pmc.ncbi.nlm.nih.gov/articles/PMC3240751}
}
```
Verified: PMC and OUP article pages (abstract).
Summary: Systematic review (74 included studies) of automation bias in clinical decision support; mediators
include experience, trust, workload and time pressure; proposed mitigators: training, accountability, and
interface design (e.g. where advice is shown).
Relation: Supports accountability-style mitigations (e.g. telling users a random subset will be re-labelled
blind) and reporting workload/time pressure.

```bibtex
@inproceedings{bansal2021does,
  title     = {Does the Whole Exceed its Parts? The Effect of {AI} Explanations on Complementary Team Performance},
  author    = {Bansal, Gagan and Wu, Tongshuang and Zhou, Joyce and Fok, Raymond and Nushi, Besmira and Kamar, Ece and Ribeiro, Marco Tulio and Weld, Daniel},
  booktitle = {Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems},
  year      = {2021},
  doi       = {10.1145/3411764.3445717},
  url       = {https://arxiv.org/abs/2006.14779}
}
```
Verified: arXiv abs page; Microsoft Research and UW IDL pages (venue, DOI).
Summary: With an AI about as accurate as humans, explanations did not improve human-AI team accuracy over
showing confidence; explanations increased acceptance of the AI's recommendation regardless of correctness.
Relation: Showing more rationale (e.g. our plan text) may raise acceptance of wrong points; confidence display is
at least as useful.

```bibtex
@article{bucinca2021trust,
  title   = {To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on {AI} in {AI}-assisted Decision-making},
  author  = {Bu{\c{c}}inca, Zana and Malaya, Maja Barbara and Gajos, Krzysztof Z.},
  journal = {Proceedings of the ACM on Human-Computer Interaction},
  volume  = {5},
  number  = {CSCW1},
  pages   = {Article 188},
  year    = {2021},
  url     = {https://arxiv.org/abs/2102.09692}
}
```
Verified: arXiv abs page and PDF header (PACM HCI 5, CSCW1, Article 188); ar5iv text for numbers.
Summary: 199 participants; three cognitive forcing designs (AI shown on demand; user decides first, then sees AI
and may update; 30 s wait) vs simple explainable AI. When the AI was wrong, agreement with it on the key
sub-decision fell from 64% to 48% with forcing; overreliance was reduced but not eliminated, and the most
effective designs were liked least.
Relation: "Decide first" (user points before seeing the model's point) is a direct design for a calibration
subset in our app; the usability cost explains why it should be a subset, not the default.

```bibtex
@article{vasconcelos2023explanations,
  title   = {Explanations Can Reduce Overreliance on {AI} Systems During Decision-Making},
  author  = {Vasconcelos, Helena and J{\"o}rke, Matthew and Grunde-McLaughlin, Madeleine and Gerstenberg, Tobias and Bernstein, Michael S. and Krishna, Ranjay},
  journal = {Proceedings of the ACM on Human-Computer Interaction},
  volume  = {7},
  number  = {CSCW1},
  pages   = {Article 129},
  year    = {2023},
  doi     = {10.1145/3579605},
  url     = {https://arxiv.org/abs/2212.06823}
}
```
Verified: arXiv abs page; Stanford HCI publication page (venue, DOI).
Summary: Five studies (N=731): people strategically decide whether to check the AI; overreliance falls when
verification is cheap relative to solving the task and when stakes/incentives are higher.
Relation: Theory for why in-situ verification might reduce over-reliance: seeing the highlighted object in the
real room while acting makes checking cheap - a hypothesis our blind subset can test vs desk correction.

## D. Labels from LLMs/VLMs instead of (or with) humans

```bibtex
@inproceedings{wang2021want,
  title     = {Want To Reduce Labeling Cost? {GPT-3} Can Help},
  author    = {Wang, Shuohang and Liu, Yang and Xu, Yichong and Zhu, Chenguang and Zeng, Michael},
  booktitle = {Findings of the Association for Computational Linguistics: EMNLP 2021},
  pages     = {4195--4205},
  year      = {2021},
  doi       = {10.18653/v1/2021.findings-emnlp.354},
  url       = {https://aclanthology.org/2021.findings-emnlp.354}
}
```
Verified: ACL Anthology page; arXiv 2108.13487.
Summary: GPT-3 labels cost 50-96% less than human labels for a downstream model to reach the same performance;
mixing GPT-3 pseudo-labels with human labels works best under a limited budget.
Relation: Defines baseline (c) "larger-model labels, no human" and the comparison axis (performance per cost);
also motivates a hybrid baseline.

```bibtex
@article{gilardi2023chatgpt,
  title   = {{ChatGPT} Outperforms Crowd Workers for Text-Annotation Tasks},
  author  = {Gilardi, Fabrizio and Alizadeh, Meysam and Kubli, Ma{\"e}l},
  journal = {Proceedings of the National Academy of Sciences},
  volume  = {120},
  number  = {30},
  pages   = {e2305016120},
  year    = {2023},
  url     = {https://arxiv.org/abs/2303.15056}
}
```
Verified: arXiv abs page; PMC record (PNAS volume/article number).
Summary: Zero-shot ChatGPT beat MTurk crowd workers on 4 of 5 text-annotation tasks (~25 pp on average) at
<$0.003 per annotation, with higher intercoder agreement.
Relation: A strong "no human" baseline is plausible for easy semantic labels; our point grounding in cluttered
real rooms is where we expect it to fail - the experiment must show where.

```bibtex
@inproceedings{liu2023visual,
  title     = {Visual Instruction Tuning},
  author    = {Liu, Haotian and Li, Chunyuan and Wu, Qingyang and Lee, Yong Jae},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  volume    = {36},
  year      = {2023},
  url       = {https://arxiv.org/abs/2304.08485}
}
```
Verified: arXiv abs page; NeurIPS 2023 proceedings page.
Summary: LLaVA: language-only GPT-4 generates multimodal instruction-following data used to train an open VLM.
Relation: The standard practice of distilling a larger model's outputs into a smaller VLM - our baseline (c).

```bibtex
@article{deitke2024molmo,
  title   = {Molmo and {PixMo}: Open Weights and Open Data for State-of-the-Art Vision-Language Models},
  author  = {Deitke, Matt and Clark, Christopher and Lee, Sangho and Tripathi, Rohun and Yang, Yue and Park, Jae Sung and others},
  journal = {arXiv preprint arXiv:2409.17146},
  year    = {2024},
  url     = {https://arxiv.org/abs/2409.17146}
}
```
Verified: arXiv abs page (50 authors; first six listed).
Summary: Argues the best open VLMs effectively distil closed VLMs via synthetic data; PixMo datasets, including a
2D pointing dataset, were collected without external VLMs.
Relation: Directly supports the value of human-collected pointing data over distilled labels for a pointing VLM.

```bibtex
@inproceedings{yuan2024robopoint,
  title     = {{RoboPoint}: A Vision-Language Model for Spatial Affordance Prediction in Robotics},
  author    = {Yuan, Wentao and Duan, Jiafei and Blukis, Valts and Pumacay, Wilbert and Krishna, Ranjay and Murali, Adithyavairavan and Mousavian, Arsalan and Fox, Dieter},
  booktitle = {Proceedings of The 8th Conference on Robot Learning (CoRL)},
  series    = {PMLR},
  volume    = {270},
  pages     = {4005--4020},
  year      = {2025},
  url       = {https://proceedings.mlr.press/v270/yuan25c.html}
}
```
Verified: PMLR page (authors, volume, pages); arXiv 2406.10721.
Summary: Instruction-tunes a VLM to output image points for spatial affordances using an automatic synthetic data
pipeline; reports +21.8% spatial affordance accuracy over GPT-4o / PIVOT; demonstrates AR assistance.
Relation: Closest task (point prediction for actions); the "synthetic data, no human" alternative to our
human-verified data. (Proceedings year 2025, conference held Nov 2024.)

```bibtex
@inproceedings{wang2024human,
  title     = {Human-{LLM} Collaborative Annotation Through Effective Verification of {LLM} Labels},
  author    = {Wang, Xinru and Kim, Hannah and Rahman, Sajjadur and Mitra, Kushan and Miao, Zhengjie},
  booktitle = {Proceedings of the CHI Conference on Human Factors in Computing Systems (CHI '24)},
  pages     = {303:1--303:21},
  year      = {2024},
  doi       = {10.1145/3613904.3641960},
  url       = {https://doi.org/10.1145/3613904.3641960}
}
```
Verified: DBLP / OpenAlex records and Megagon Labs project page (full text not read).
Summary: LLM labels + explanations; a verifier scores them and humans re-annotate only the lowest-scoring items;
user study compares re-annotation with no LLM output, LLM labels, and labels + explanations.
Relation: Hybrid baseline idea: route only uncertain predictions to humans; also a design for where to spend the
user's attention in our app.

```bibtex
@inproceedings{li2023coannotating,
  title     = {{CoAnnotating}: Uncertainty-Guided Work Allocation between Human and Large Language Models for Data Annotation},
  author    = {Li, Minzhi and Shi, Taiwei and Ziems, Caleb and Kan, Min-Yen and Chen, Nancy and Liu, Zhengyuan and Yang, Diyi},
  booktitle = {Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  pages     = {1487--1505},
  year      = {2023},
  doi       = {10.18653/v1/2023.emnlp-main.92},
  url       = {https://aclanthology.org/2023.emnlp-main.92}
}
```
Verified: ACL Anthology page; arXiv 2310.15638.
Summary: Allocates instances between LLM and humans using LLM uncertainty (self-reported confidence or entropy
across samples); up to 21% better than random allocation.
Relation: Same as above; uncertainty-based routing is the active-learning-style alternative to "verify everything".

```bibtex
@inproceedings{tan2024large,
  title     = {Large Language Models for Data Annotation and Synthesis: A Survey},
  author    = {Tan, Zhen and Li, Dawei and Wang, Song and Beigi, Alimohammad and Jiang, Bohan and Bhattacharjee, Amrita and Karami, Mansooreh and Li, Jundong and Cheng, Lu and Liu, Huan},
  booktitle = {Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  pages     = {930--957},
  year      = {2024},
  doi       = {10.18653/v1/2024.emnlp-main.54},
  url       = {https://aclanthology.org/2024.emnlp-main.54}
}
```
Verified: ACL Anthology page; arXiv 2402.13446.
Summary: Survey of LLM-generated annotations: generation, assessment and use for training (text-focused).
Relation: Background citation for baseline (c).

```bibtex
@inproceedings{safaei2025active,
  title     = {Active Learning for Vision-Language Models},
  author    = {Safaei, Bardia and Patel, Vishal M.},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  year      = {2025},
  url       = {https://arxiv.org/abs/2410.22187}
}
```
Verified: arXiv abs page ("Accepted to WACV 2025"); WACV 2025 CVF PDF link in search results.
Summary: Active learning for CLIP-style VLMs: select samples to label by calibrated entropy combined with
neighbour-aware uncertainty; beats prior AL methods on image classification.
Relation: Active-learning context: our app labels whatever the user encounters (no selection); an uncertainty-
selected desk-labelling baseline would be the AL comparison. (Note: AL work for generative VLM instruction tuning
is thin; this is classification-focused.)

## E. Learning from corrections and from deployment

```bibtex
@inproceedings{ross2011reduction,
  title     = {A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning},
  author    = {Ross, St{\'e}phane and Gordon, Geoffrey J. and Bagnell, J. Andrew},
  booktitle = {Proceedings of the Fourteenth International Conference on Artificial Intelligence and Statistics (AISTATS)},
  series    = {PMLR},
  volume    = {15},
  pages     = {627--635},
  year      = {2011},
  url       = {https://proceedings.mlr.press/v15/ross11a.html}
}
```
Verified: PMLR page; arXiv 1011.0686.
Summary: DAgger: collect expert labels on the states the learner's own policy visits and aggregate them;
addresses distribution shift of training only on expert data.
Relation: Theoretical motivation for on-policy data: labels collected on the model's own predictions in the
situations it actually meets (our in-situ loop) target its real error distribution.

```bibtex
@inproceedings{kelly2019hgdagger,
  title     = {{HG-DAgger}: Interactive Imitation Learning with Human Experts},
  author    = {Kelly, Michael and Sidrane, Chelsea and Driggs-Campbell, Katherine and Kochenderfer, Mykel J.},
  booktitle = {2019 International Conference on Robotics and Automation (ICRA)},
  pages     = {8077--8083},
  year      = {2019},
  doi       = {10.1109/ICRA.2019.8793698},
  url       = {https://arxiv.org/abs/1810.02890}
}
```
Verified: arXiv abs/PDF; bibliographic records (researchr/bibbase) for ICRA pages and DOI.
Summary: The human expert lets the learner act and takes over only when needed; the interventions become training
data; better label quality and safety than standard DAgger.
Relation: Our "accept unless wrong, then correct" is human-gated labelling; note the implicit-accept caveat:
non-intervention is treated as approval, which is exactly where accept bias enters.

```bibtex
@inproceedings{hancock2019learning,
  title     = {Learning from Dialogue after Deployment: Feed Yourself, Chatbot!},
  author    = {Hancock, Braden and Bordes, Antoine and Mazar{\'e}, Pierre-Emmanuel and Weston, Jason},
  booktitle = {Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics (ACL)},
  year      = {2019},
  doi       = {10.18653/v1/P19-1358},
  url       = {https://aclanthology.org/P19-1358/}
}
```
Verified: ACL Anthology page; arXiv 1901.05415.
Summary: A deployed dialogue agent estimates user satisfaction, turns good conversations into new training
examples and asks for feedback when it thinks it erred; improves PersonaChat performance.
Relation: Early "collect training data during use" system; our app does this with explicit verification.

```bibtex
@article{scheurer2023training,
  title   = {Training Language Models with Language Feedback at Scale},
  author  = {Scheurer, J{\'e}r{\'e}my and Campos, Jon Ander and Korbak, Tomasz and Chan, Jun Shern and Chen, Angelica and Cho, Kyunghyun and Perez, Ethan},
  journal = {arXiv preprint arXiv:2303.16755},
  year    = {2023},
  url     = {https://arxiv.org/abs/2303.16755}
}
```
Verified: arXiv abs page (v3) and FAR.AI page (authors).
Summary: Imitation learning from Language Feedback (ILF): human written feedback on model outputs is used to
produce refinements that the model is fine-tuned on.
Relation: Learning from corrections of the model's own outputs for LLMs; our corrected subtasks are the analogue.

```bibtex
@inproceedings{gao2024aligning,
  title     = {Aligning {LLM} Agents by Learning Latent Preference from User Edits},
  author    = {Gao, Ge and Taymanov, Alexey and Salinas, Eduardo and Mineiro, Paul and Misra, Dipendra},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  volume    = {37},
  year      = {2024},
  url       = {https://arxiv.org/abs/2404.15269}
}
```
Verified: arXiv abs (DOI 10.48550/arXiv.2404.15269); NeurIPS 2024 poster page.
Summary: PRELUDE/CIPHER learns user preferences from users' edits of agent outputs; cost metric = user edit
distance, which decreases as the agent learns.
Relation: User edits as a learning signal, and "edit cost" as a metric: our analogue is correction rate / point
displacement over sessions.

```bibtex
@inproceedings{shi2024yell,
  title     = {Yell At Your Robot: Improving On-the-Fly from Language Corrections},
  author    = {Shi, Lucy Xiaoyang and Hu, Zheyuan and Zhao, Tony Z. and Sharma, Archit and Pertsch, Karl and Luo, Jianlan and Levine, Sergey and Finn, Chelsea},
  booktitle = {Robotics: Science and Systems (RSS)},
  year      = {2024},
  doi       = {10.15607/RSS.2024.XX.025},
  url       = {https://arxiv.org/abs/2403.12910}
}
```
Verified: arXiv abs page (authors); RSS 2024 proceedings page (DOI).
Summary: Humans interrupt a hierarchical robot policy with verbal corrections; the high-level (language) policy
adapts on the fly and is then fine-tuned on the corrections (success 15% → 45%).
Relation: Very close in structure: corrections to a high-level subtask policy, given during task execution, used
as fine-tuning data.

```bibtex
@inproceedings{zha2024distilling,
  title     = {Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections},
  author    = {Zha, Lihan and Cui, Yuchen and Lin, Li-Heng and Kwon, Minae and Gonzalez Arenas, Montserrat and Zeng, Andy and Xia, Fei and Sadigh, Dorsa},
  booktitle = {2024 IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2024},
  doi       = {10.1109/ICRA57147.2024.10610455},
  url       = {https://arxiv.org/abs/2311.10678}
}
```
Verified: arXiv (DOI 10.48550/arXiv.2311.10678); Crossref record for ICRA DOI; project page.
Summary: DROC: an LLM-based robot planner distils generalizable knowledge from users' language corrections and
retrieves it for new tasks; needs about half the corrections of baselines.
Relation: LLM task planner improved from in-the-loop corrections (via memory, not fine-tuning) - an alternative use
of our correction data worth citing as related work.

## F. In-situ, egocentric and AR annotation

```bibtex
@inproceedings{damen2018scaling,
  title     = {Scaling Egocentric Vision: The {EPIC-KITCHENS} Dataset},
  author    = {Damen, Dima and Doughty, Hazel and Farinella, Giovanni Maria and Fidler, Sanja and Furnari, Antonino and Kazakos, Evangelos and Moltisanti, Davide and Munro, Jonathan and Perrett, Toby and Price, Will and Wray, Michael},
  booktitle = {European Conference on Computer Vision (ECCV)},
  year      = {2018},
  url       = {https://arxiv.org/abs/1804.02748}
}
```
Verified: arXiv abs page (authors, annotation method).
Summary: 55 h of unscripted kitchen video from 32 participants; participants narrated their own videos after
recording, "reflecting true intention", and crowd workers built ground truth from the narrations.
Relation: The actor-as-annotator idea (the person doing the task knows the intended subtask) - but done after
the fact at a desk; we do it in the moment.

```bibtex
@inproceedings{grauman2022ego4d,
  title     = {{Ego4D}: Around the World in 3,000 Hours of Egocentric Video},
  author    = {Grauman, Kristen and Westbury, Andrew and Byrne, Eugene and others},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages     = {18995--19012},
  year      = {2022},
  url       = {https://arxiv.org/abs/2110.07058}
}
```
Verified: arXiv abs page (first authors); CVF listing (pages, from search).
Summary: 3,670 h of egocentric video with dense narrations and other annotations, >250,000 annotator-hours.
Relation: Shows the scale (and human-hour cost) of post-hoc egocentric annotation - the cost our in-situ
approach tries to avoid.

```bibtex
@inproceedings{wang2023holoassist,
  title     = {{HoloAssist}: an Egocentric Human Interaction Dataset for Interactive {AI} Assistants in the Real World},
  author    = {Wang, Xin and Kwon, Taein and Rad, Mahdi and Pan, Bowen and Chakraborty, Ishani and Andrist, Sean and Bohus, Dan and Feniello, Ashley and Tekin, Bugra and Frujeri, Felipe Vieira and Joshi, Neel and Pollefeys, Marc},
  booktitle = {Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)},
  year      = {2023},
  url       = {https://arxiv.org/abs/2309.17024}
}
```
Verified: arXiv abs page (authors); CVF ICCV 2023 PDF link.
Summary: 166 h of HoloLens 2 recordings from 350 instructor-performer pairs; an instructor watches the performer's
egocentric view live and corrects/intervenes; action and conversation annotations (mistakes, interventions).
Relation: Closest dataset to our setting (MR headset, task guidance, corrections), but the corrections come from a
human instructor and labels are added post hoc.

```bibtex
@inproceedings{laielli2019labelar,
  title     = {{LabelAR}: A Spatial Guidance Interface for Fast Computer Vision Image Collection},
  author    = {Laielli, Michael and Smith, James and Biamby, Giscard and Darrell, Trevor and Hartmann, Bjoern},
  booktitle = {Proceedings of the 32nd Annual ACM Symposium on User Interface Software and Technology (UIST '19)},
  pages     = {987--998},
  year      = {2019},
  doi       = {10.1145/3332165.3347927},
  url       = {https://doi.org/10.1145/3332165.3347927}
}
```
Verified: DBLP/Crossref records via search; Berkeley tech report page (UCB/EECS-2019-58). (Tech report lists
James Smith first; DBLP lists Laielli first - check the ACM page.)
Summary: AR-tracked persistent 3D bounding volumes placed in situ, boxes projected automatically into captured
images; 12-participant study shows a better detection-performance vs collection-time trade-off than existing
approaches.
Relation: Prior evidence that in-situ AR labelling beats capture-then-label in human time per useful sample.

```bibtex
@inproceedings{qian2022arnnotate,
  title     = {{ARnnotate}: An Augmented Reality Interface for Collecting Custom Dataset of {3D} Hand-Object Interaction Pose Estimation},
  author    = {Qian, Xun and He, Fengming and Hu, Xiyun and Wang, Tianyi and Ramani, Karthik},
  booktitle = {Proceedings of the 35th Annual ACM Symposium on User Interface Software and Technology (UIST '22)},
  year      = {2022},
  doi       = {10.1145/3526113.3545663},
  url       = {https://doi.org/10.1145/3526113.3545663}
}
```
Verified: Purdue lab project page and ruofeidu.com citation record (authors, DOI).
Summary: End users collect labelled hand-object pose data with an AR headset: they place a virtual box, then
manipulate the real object following an AR animation, so labels exist at capture time instead of post-hoc 2D labelling.
Relation: In-situ labelling by the person doing the interaction, on an AR headset - direct precedent.

```bibtex
@article{stanescu2026seeing,
  title   = {Seeing through the Eyes of {AI}: Situated Explainability in Augmented Reality},
  author  = {Stanescu, Ana and Skreinig, Lucchas Ribeiro and Langlotz, Tobias and Zollmann, Stefanie and Mohr, Peter and Schmalstieg, Dieter and Billinghurst, Mark and Kalkofen, Denis},
  journal = {arXiv preprint arXiv:2610.03232},
  year    = {2026},
  url     = {https://arxiv.org/abs/2610.03232}
}
```
Verified: arXiv abs page (abstract has no quantitative results; the in-situ data-capture detail came from the
search snippet of the full text).
Summary: Shows AI explainability (detector behaviour) in AR in the user's workspace; users can then immediately
capture training data from the same view where the model failed.
Relation: Very recent and close: inspect the model in situ, then collect data where it fails. Cite as concurrent work.

## G. Crowdsourcing quality control and measuring label quality

```bibtex
@inproceedings{snow2008cheap,
  title     = {Cheap and Fast -- But is it Good? Evaluating Non-Expert Annotations for Natural Language Tasks},
  author    = {Snow, Rion and O'Connor, Brendan and Jurafsky, Daniel and Ng, Andrew},
  booktitle = {Proceedings of the 2008 Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  pages     = {254--263},
  year      = {2008},
  url       = {https://aclanthology.org/D08-1027/}
}
```
Verified: ACL Anthology page.
Summary: MTurk non-expert labels on five NLP tasks agree highly with expert gold, especially when several are
combined; proposes per-worker bias correction.
Relation: Classic justification for redundancy and gold comparison as QC.

```bibtex
@inproceedings{sheng2008get,
  title     = {Get Another Label? Improving Data Quality and Data Mining Using Multiple, Noisy Labelers},
  author    = {Sheng, Victor S. and Provost, Foster and Ipeirotis, Panagiotis G.},
  booktitle = {Proceedings of the 14th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD)},
  pages     = {614--622},
  year      = {2008},
  doi       = {10.1145/1401890.1401965},
  url       = {https://archive.nyu.edu/handle/2451/25882}
}
```
Verified: NYU archive record; Crossref DOI.
Summary: Repeated labelling of selected items can beat labelling more new items when labels are noisy; selective
relabelling beats random relabelling.
Relation: Frames our budget question (one in-situ label per frame vs double labels on a subset); supports spending
part of the budget on a second label.

```bibtex
@article{dawid1979maximum,
  title   = {Maximum Likelihood Estimation of Observer Error-Rates Using the {EM} Algorithm},
  author  = {Dawid, A. P. and Skene, A. M.},
  journal = {Journal of the Royal Statistical Society: Series C (Applied Statistics)},
  volume  = {28},
  number  = {1},
  pages   = {20--28},
  year    = {1979},
  doi     = {10.2307/2346806}
}
```
Verified: RePEc/IDEAS record (volume, pages, DOI).
Summary: EM estimation of each observer's error rates without known truth.
Relation: Standard model for per-annotator reliability if we have several participants labelling overlapping frames.

```bibtex
@article{artstein2008inter,
  title   = {Inter-Coder Agreement for Computational Linguistics},
  author  = {Artstein, Ron and Poesio, Massimo},
  journal = {Computational Linguistics},
  volume  = {34},
  number  = {4},
  pages   = {555--596},
  year    = {2008},
  doi     = {10.1162/coli.07-034-R2},
  url     = {https://aclanthology.org/J08-4004/}
}
```
Verified: ACL Anthology page.
Summary: Survey of agreement coefficients (kappa, pi, Krippendorff's alpha), their assumptions, and weighted
coefficients for graded disagreement.
Relation: Reference for reporting agreement on our subtask labels (nominal) and points (use a distance-weighted
or within-mask criterion).

```bibtex
@inproceedings{northcutt2021pervasive,
  title     = {Pervasive Label Errors in Test Sets Destabilize Machine Learning Benchmarks},
  author    = {Northcutt, Curtis G. and Athalye, Anish and Mueller, Jonas},
  booktitle = {Thirty-fifth Conference on Neural Information Processing Systems Datasets and Benchmarks Track},
  year      = {2021},
  url       = {https://arxiv.org/abs/2103.14749}
}
```
Verified: arXiv abs page; NeurIPS 2021 D&B listing.
Summary: At least ~3.3% of test labels across 10 common benchmarks are wrong (~6% ImageNet val); small test-label
error rates can flip model rankings.
Relation: Our test set (and the comparison between data sources) must be labelled carefully and blind, or the
differences we report may be within label noise.

## H. Feedback loops: training on your own outputs

```bibtex
@inproceedings{arazo2020pseudo,
  title     = {Pseudo-Labeling and Confirmation Bias in Deep Semi-Supervised Learning},
  author    = {Arazo, Eric and Ortego, Diego and Albert, Paul and O'Connor, Noel E. and McGuinness, Kevin},
  booktitle = {2020 International Joint Conference on Neural Networks (IJCNN)},
  year      = {2020},
  doi       = {10.1109/IJCNN48605.2020.9207304},
  url       = {https://arxiv.org/abs/1908.02983}
}
```
Verified: arXiv abs page; Crossref DOI.
Summary: Naive pseudo-labelling overfits to the model's own wrong predictions (confirmation bias); mixup and a
minimum number of truly labelled samples per batch counter it.
Relation: Accepted-but-wrong answers in our data are pseudo-labels with a human stamp; mixing in blind
human labels is the analogous mitigation.

```bibtex
@article{shumailov2024ai,
  title   = {{AI} Models Collapse When Trained on Recursively Generated Data},
  author  = {Shumailov, Ilia and Shumaylov, Zakhar and Zhao, Yiren and Papernot, Nicolas and Anderson, Ross and Gal, Yarin},
  journal = {Nature},
  volume  = {631},
  pages   = {755--759},
  year    = {2024},
  doi     = {10.1038/s41586-024-07566-y}
}
```
Verified: Nature article page and Oxford ORA record.
Summary: Training generative models on their own generated data over generations loses the tails of the
distribution ("model collapse").
Relation: The long-run version of our risk: repeated rounds of accept-mostly data could narrow the model's
behaviour; argues for tracking diversity and keeping independent human data in each round.

---

## Unverified

None of the entries above are unverified. Caveats on partly verified details:
- `fort2010influence`: existence, venue and pages verified on ACL Anthology; the findings are from the abstract text
  as quoted in search results (the PDF could not be read here). Read the PDF before quoting numbers.
- `wang2024human`: verified from DBLP/OpenAlex/project page, full text not read.
- `desmond2021increasing` and `laielli2019labelar`: author order differs between sources (see notes).
- `ravi2025sam`: key uses the ICLR 2025 year (the task's key style would also allow `ravi2024sam` for the arXiv version).
- `stanescu2026seeing`: the "capture training data right after inspecting" detail comes from a search snippet of the
  full text, not from the abstract.
- Venue of `kirillov2023segment` (ICCV 2023) is from my knowledge, not re-checked on the CVF page; the arXiv entry
  is verified. Use `@inproceedings{..., booktitle={ICCV}, pages={4015--4026}}` only after checking CVF.

---

## Closing synthesis

### 1. Verification / editing vs labelling from scratch: numbers

| Source | From scratch | Model-assisted (verify / edit) | Gain |
|---|---|---|---|
| Papadopoulos 2016 (boxes) | 26 s/box draw (42 s with QC) | 1.6 s per yes/no verification | 6-9x total annotation time |
| Papadopoulos 2017 (boxes) | ~35 s conventional box | 7 s extreme clicking (no model) | ~5x |
| Bearman 2016 (points) | full masks >10x the cost | point: 2.4 s first click, 22.1 s/image incl. overhead | point ~1.1-1.2x image-level label |
| SAM 2023 (masks) | COCO polygons ~6.5x slower | 34 → 14 s/mask with model in loop; back to 34 s when only the hard leftovers remain | 6.5x vs COCO |
| SAM 2 2024 (video masks) | 37.8 s/frame (SAM per frame) | 4.5 s/frame, ~19% of frames edited | 8.4x |
| Benenson 2019 | polygons | interactive clicks | ~3x |
| Polygon-RNN++ 2018 | polygons | correct predicted vertices | ~50% fewer clicks |
| Lingren 2014 (clinical NER) | manual | dictionary pre-annotation | 13.85-21.5% time saved, no bias detected |
| Desmond 2021 (text labels) | 9.36 s/item | 8.81 s/item | small speed gain, +6% accuracy |
| Gutiérrez 2025 (video segments) | manual | CLIP pre-annotation | -23% mean time |
| Schroeder 2025 (subjective text) | manual | LLM suggestions | no speed gain |
| Wang 2021 (GPT-3 labels) | human labels | no human | 50-96% cost reduction for equal downstream perf. |

Takeaways: (i) pure accept/reject is roughly an order of magnitude faster than drawing (1.6 s vs 26 s); (ii) the gain
shrinks to ~1.2-3x when people must edit, and can vanish for subjective/semantic labels; (iii) once easy items are
auto-labelled, the remaining human work per label gets more expensive (SAM semi-automatic stage). For our paper the
quantity to report is downstream model quality per human-minute, with human minutes logged for every condition.
Note for in-situ: the person is doing the task anyway, so the marginal time of an accept is near zero; this must be
measured (task time with vs without verification), not assumed.

### 2. Anchoring / accept bias: evidence, how it was measured, mitigations

Evidence that it exists: slight "yes" bias and 14.8% wrong-yes rate in box verification (Papadopoulos 2016);
clear anchoring in edited parses, inflating the parser's own scores (Berzak 2016); 11-26% agreement with wrong top
suggestions, higher for the stronger assistant (Desmond 2021); strong adoption and shifted label distributions with
LLM suggestions, plus inflated evaluation (Schroeder 2025); requiring corrections increases acceptance of wrong
suggestions (Beck 2025); awareness prompts do not fix it (Akter 2025); explanations raise acceptance regardless of
correctness (Bansal 2021); automation bias resists training and grows under multi-task load (Parasuraman & Manzey
2010). Counter-evidence: no measurable bias with high-precision dictionary pre-annotation (Lingren 2014).

How it was measured:
- Same items labelled in parallel conditions (scratch vs edited from model A vs model B), then (a) score models
  against each gold, (b) blind pairwise quality judgements by an extra annotator (Berzak 2016).
- Accept rate / agreement with the suggestion conditional on the suggestion being wrong, against ground truth
  (Papadopoulos 2016; Desmond 2021; Buçinca 2021).
- Randomized manipulation of suggestion quality (including deliberately bad early suggestions) and of correction
  burden; metrics accuracy, over-correction, under-correction (Beck 2025).
- Label-distribution shift and inter-annotator consistency with vs without assistance (Schroeder 2025; Gutiérrez
  2025) - note that higher agreement under assistance is not evidence of quality.
- With/without pre-annotation IAA and accuracy vs gold, tested for significance (Lingren 2014).

Mitigations reported: decide-first / on-demand / delayed AI ("cognitive forcing", Buçinca 2021 - reduces but does
not remove over-reliance, disliked by users); making verification cheap relative to solving (Vasconcelos 2023);
showing spatial uncertainty to direct attention (Kassem Sbeyti 2026); keeping correction cheap (Beck 2025);
accountability and interface placement (Goddard 2012); routing only uncertain items to humans (Wang 2024; Li 2023);
mixing in independent ground-truth labels when training on model-derived labels (Arazo 2020; Shumailov 2024);
independent second-pass verification of every item (SAM 2 data engine).

Suggested design for our blind second-label subset:
1. Random 10-20% of in-situ frames (stratified by accept / correct / reject), labelled at a desk by a second person
   from scratch, without the model's answer or the first label (Berzak's "Human Gold"); a small part double-blind
   labelled by two people to get the human ceiling (agreement between two blind labellers).
2. Metrics: point inside the object's mask / pixel distance; subtask exact or judged-equivalent match;
   Krippendorff's alpha or kappa for subtasks (Artstein & Poesio 2008). Report accept-when-wrong (commission error)
   and correct-when-right-already (over-correction) rates.
3. Injected errors (perturbed points or wrong subtasks) on a small fraction of answers to measure accept-when-wrong
   directly in situ (cf. Beck 2025's manipulated suggestion quality); disclose in consent, reveal afterwards.
4. Optionally a decide-first subset (user points before the model's point is shown) to measure anchoring on the
   point itself (Buçinca 2021 "update" design).
5. Evaluate every trained model on a held-out test set labelled blind (never with model suggestions), since assisted
   labels inflate the scores of the model that produced them (Berzak 2016; Schroeder 2025; Northcutt 2021).

### 3. Recommended baseline set

Equalize human time (log minutes per condition) and plot fine-tuned model quality vs human-minutes:
- B0: base model, no fine-tuning (lower bound).
- B1: desk labelling from scratch of the same recorded photos (point + subtask) - the conventional pipeline
  (Bearman/Papadopoulos-style click interface, timed).
- B2: desk correction of the model's pre-labels (same accept / correct / reject actions as the headset, timed) -
  isolates "in situ" from "model-assisted".
- B3: larger-VLM labels with no human (distillation; Wang 2021, LLaVA, RoboPoint), cost = 0 human-minutes; report
  its accuracy against the blind test set.
- B4 (hybrid, recommended): larger-VLM labels + human verification only of low-confidence items (Wang 2024; Li
  2023) - the strongest cost-aware competitor.
- Ours: in-situ verified data; plus ablations (i) accepted-only vs corrected-only samples, (ii) with the blind
  second-label subset used to filter or reweight, (iii) the model's own unverified answers (pure self-training,
  Arazo 2020) to show what human verification adds.
- Optional: uncertainty-selected desk labelling (active learning; Safaei & Patel 2025) at equal budget.
