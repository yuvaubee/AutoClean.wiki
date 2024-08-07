# AutoClean

Project at Deggendorf Institute of Technology for the automating the post-processing of 3D-printed plants.
The parts are printed with HP MJF (Multi-Jet Fusion).

## Description
The post-processing line consists of a robot-centered layout, with four stations:
1. ***Vibrating plate***: to remove bulk powder.
2. ***Sandblasting***: to remove fine powder.
3. ***Inspection***: for quality check and sorting.
4. ***Sorting***: automated sorting according to requirements.

A six-axis manipulator is used for handling of parts from station to station.
A two-finger gripper with a dotted surface made from TPU ensures increased grasping capability with powder printed parts.

An RGBD (depth-camera) is used for recognizing images and depth.
The detection of edge algorithm is available at [edge-grasp-pose-detection](https://github.com/thd-research/edge-grasp-pose-detection).

Using **fe.screen-sim** simulation software, several layouts were tested as shown in the figures below.
