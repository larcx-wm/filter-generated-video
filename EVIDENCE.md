# What was found: Filter generated video

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Good. NVIDIA says ANYbotics generated over 1,500 clips to train inspection robots and validated outputs on Encord's platform, and that Porsche uses its data pipeline through Voxel51: https://blogs.nvidia.com/blog/cosmos-open-train-evaluate-deploy-world-models/ (vendor claims). In RoboCurate's test, unfiltered generated data gave 22.7% average success, two video-only physics judges gave 22.8% and 23.0%, and checking the action gave 29.3%: https://arxiv.org/html/2602.18742

## Who might pay
Robot teams that train on generated clips with actions attached, and companies that sell such clips. Driving and inspection teams are already served by NVIDIA's free tool with Voxel51 or Encord on top.

## What the second check changed
The broad answer holds, but the first answer kept the promise at 3 partly because the action check rested mainly on one paper. That is no longer true. A December 2026 paper repeats the finding with a different method: adding all generated clips cut average success in simulation from 51% to 41%, while adding only clips whose actions replay correctly raised it to 67%. One of its authors is also at Config, a company that sells robot training data. Two more papers from October and November 2026 filter generated robot clips by simulator replay or by touch checks. The contact-error gap is closing too: RoboJudge and RoboProbe both score physical mistakes in robot clips. So the need looks more real, but the leftover is crowded with published methods that a robot team can copy, NVIDIA lets users add their own checks, and I found no buyer asking for a separate product. That moves the promise from 3 to 2. One caution on NVIDIA's tool: its physics scorer learned from general video quality labels, and its model card says no further upkeep of that scorer is planned.

## Closest matches
- [Curating Synthetic Robot Data via Replay Consistency](https://arxiv.org/html/2612.08489) (paper, same): Replays the actions guessed from a generated clip in a learned model of the robot and keeps the clip only if the motion matches; it reports large gains over using every clip, but the real-robot test was small and the method cannot spot objects moving impossibly.
- [Grounded-Dreamer](https://arxiv.org/abs/2610.13164) (paper, same): Generates robot videos and actions, replays them in a rebuilt simulator and keeps only those that finish the task.
- [VeriTouch](https://arxiv.org/abs/2611.30572) (paper, same): Generates robot video with touch signals and filters out clips where touch, contact force and visible contact do not agree, before training.
- [RoboJudge](https://arxiv.org/abs/2610.27782) (paper, near): Trains a judge on 12,000 robot-style videos to score physics and instruction following; its agreement with people was 0.719, which was 0.089 better than the best general commercial model tested.
- [RoboProbe](https://arxiv.org/abs/2611.32152) (paper, near): Scores generated robot clips for five specific faults, including bad contact, vanishing objects and objects passing through each other, and reports beating the other judges it tested.
- [PhyJudge-9B](https://huggingface.co/NU-World-Model-Embodied-AI/phyjudge-9B) (open source, near): Offers a free downloadable judge, under an open licence, that scores generated video for physical plausibility.
- [NVIDIA physical plausibility model card](https://github.com/NVIDIA/cosmos-evaluator/blob/main/checks/utils/models/physical_plausibility_evaluator/model_cards/physical_plausibility_evaluator.md) (open source, same): Says the physics scorer is a small classifier on top of V-JEPA 2.1 trained on general video quality labels, that users can retrain it, and that no ongoing retraining or maintenance is planned.
- [NVIDIA Cosmos Evaluator](https://github.com/NVIDIA/cosmos-evaluator) (open source, same): Maintained free toolkit that checks generated video for invented motion, wrong object positions, missing requested attributes and implausible motion; the last check uses V-JEPA 2.1 with a small classifier, and its documentation says a pass does not guarantee that physical laws hold.
- [NVIDIA Cosmos data-generation blueprints](https://developer.nvidia.com/blog/build-training-ready-physical-ai-datasets-with-two-prompts-in-nvidia-cosmos/) (company, same): Generates driving, robot and rare-event clips, runs Cosmos Evaluator on them, and in the rare-event recipe retries failed clips and labels the ones that pass for training.
- [Voxel51 on Nebius](https://nebius.com/customer-stories/voxel51) (company, same): A vendor story describing a pipeline where every generated clip goes through Cosmos Evaluator and only those that clear the bar go to people for review before joining a training set.
- [RoboCurate](https://arxiv.org/abs/2602.18742) (paper, same): Works out the action in a generated robot clip, replays it in a simulator and keeps the clip only if the two motions match, using a V-JEPA 2 based classifier; authors are from KAIST and the robot company RLWRLD.
- [WorldPhy / WorldPhyReward](https://arxiv.org/abs/2611.34130) (paper, near): Trains a judge on 12,000+ human ratings to score robot clips on six physical points; its scores correlate 0.62 with people, against 0.43 for the best earlier video judge tested.
- [Kairos](https://arxiv.org/html/2606.16533) (in house, near): A world-model team trained its own detector to keep AI-generated web video above a set score out of relevant training stages, which covers the 'fake footage' version of this idea.

## Turned out not to match
- Voxel51 on Nebius: marked 'same', but the page lists checks for invented content, traffic signals and scene coherence, not a physics check. It proves clips are filtered before training, not that they are filtered for physics.
- WorldPhyReward: the abstract confirms the 12,000+ human ratings and better agreement with people, but the exact 0.62 against 0.43 figures are not in the abstract, which is all I opened.

## World model companies whose pages mention it
- [RLWRLD](https://www.rlwrld.ai/en/rldx-1) (does it in house): Its synthetic-data pipeline runs generated robot videos through a quality and motion filter that keeps only clips that follow the instruction and look physically plausible before training.
- [AgiBot (智元机器人)](https://www.agibot.com/news/newsroom/agibot-s-genie-envisioner-sim-2-0-ranks-71) (does it in house): A reward model automatically screens runs generated by the world model and passes only the good ones back into policy training; it is described as judging usefulness, not specifically broken physics.

## LLM companies it came from
Qodo, Probably, Tynapse, Sensor.dev, ByteAsk, Axiom, CodeRabbit, Haast
