# Research Statement

**Syeda Fiza Rubab**  
Ph.D. Candidate (Dissertation Successfully Defended), Yeungnam University, South Korea  
**Efficient, Robust, and Trustworthy Visual Perception for Real-World AI**

| Efficient vision | Robust perception | Trustworthy AI |
| --- | --- | --- |
| Parameter-free token pruning; adaptive compute; latency, memory, and energy | Geometry-aware augmentation; adverse-weather segmentation; leakage-aware domain-shift evaluation | Explanation faithfulness; failure analysis; evidence-grounded reporting |

My research develops computer-vision systems that use computation efficiently, remain dependable when conditions change, and reveal the evidence behind their decisions. I have successfully defended my Ph.D. dissertation, *Towards Trustworthy Visual Perception for Safety-Critical Applications*, at Yeungnam University. Degree completion is expected in February 2027, and I am available for postdoctoral research from March 2027. My work joins efficient Vision Transformers, controllable generative augmentation, domain-generalization evaluation, and explainable visual perception.

## Selected contributions

As a co-first author of **“Strong Baselines Expose Augmentation Leakage in Single-Domain Generalized Object Detection” (AAAI 2027 Main Technical Track, accepted; not yet published)**, I examine how augmentation leakage and the choice of baseline affect claims of generalization. This work motivates evaluation protocols that separate genuine robustness gains from artifacts of an experimental setup. In **Dyna-ViT (CVPR Findings 2026)**, I developed parameter-free token selection before the Vision Transformer encoder to reduce unnecessary computation while preserving the backbone. In **SafeDrive (CVPR Workshop on Autonomous Driving 2026)**, I developed depth- and edge-conditioned diffusion augmentation to study semantic-segmentation robustness in adverse weather and nighttime scenes. In **FireDetXplainer (IEEE Access, 2024)**, I investigated explainable wildfire detection and the visual evidence supporting predictions.

## Research direction 1: Efficient and adaptive visual computation

Vision Transformers process many image patches that contribute little to a decision. Building on Dyna-ViT, I will study when token selection can allocate computation according to image content, task difficulty, environmental conditions, and hardware constraints. I plan to extend this idea to dense prediction, video, and multimodal models. I will measure accuracy at matched compute, latency, memory use, and energy, and test whether efficiency mechanisms remain reliable under distribution shift.

## Research direction 2: Robust perception and valid augmentation

Perception systems trained on clear-weather images can fail in fog, rain, nighttime illumination, and other uncommon conditions. Building on SafeDrive, I will develop controllable, geometry-preserving simulation of difficult scenes and assess the gap between synthetic and real imagery. My AAAI work adds a complementary methodological question: do apparent gains persist when augmentation leakage is controlled and strong baselines are used? I will prioritize label validity, diagnostic value, and measurable robustness over visual realism alone.

## Research direction 3: Explainable safety evaluation

I will test whether visual explanations are faithful, stable, and useful when the input distribution changes or a model fails. This includes studying how token pruning and synthetic training alter the evidence a model uses. I am also interested in grounded vision-language descriptions of hazards and structured failure reports for human reviewers. Grounding, uncertainty estimation, calibration, and verification will be central to evaluating any generated explanation.

## Postdoctoral research vision

These directions form one research agenda: efficient models must remain reliable after computation is reduced; augmentation must preserve scene geometry and labels; and evaluation must uncover failures hidden by leakage, weak baselines, or misleading explanations. I seek collaborations in autonomous perception, domain generalization, generative simulation, efficient deep learning, robotics, and safety-critical computer vision. My goal is to build visual systems that identify the most useful information, remain dependable in changing environments, and communicate evidence that people can assess.

**Contact:** fizasyed@yu.ac.kr · https://fizasyed-code.github.io/  
**Status:** Dissertation successfully defended · Ph.D. completion expected February 2027 · Available March 2027
