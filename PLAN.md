# Filter generated video

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
An automatic reviewer that rejects generated or fake clips that break physics or ignore the action, before robots train on them.

## Has anyone done it?
Taken. Yes for the broad job: NVIDIA's free Cosmos Evaluator passes or fails generated clips before training. Checking that the clip matches the robot's action is still only in papers, but there are now several of them, not one.

## What is still missing
A maintained product that checks whether a generated robot clip follows its action and also catches bad contact and impossible object motion. The replay papers check the robot's motion but not the objects, and the video judges check the objects but not the action. I found no vendor selling the removal of AI-made footage from web video for world-model training, only general detection papers and Kairos doing it in house. I did not confirm whether Config or RLWRLD use these filters in what they sell.

## The simplest thing people would do instead
Ask a general vision-language model to judge each clip and spot-check by hand, run NVIDIA's free checker, or use an ordinary simulator.

## How it could be tested
Needs a rented GPU. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
