# Automated Neurite Segmentation and Length Estimation

This repository contains the implementation developed as part of a Miha Lazić's Master's thesis on **automated neurite segmentation and length estimation from transmitted light microscopy images**.

## Background

In pharmaceutical research, transmitted light microscopy images are used to study the effects of drug candidates on neurons and the growth of their connections, known as **neurites**. One of the key quantitative measures is the length of neurites, which can provide insights into neuronal development and the impact of different treatments.

Currently, neurite lengths are often measured manually by experts, who annotate individual neurites by selecting a sequence of points along their paths. This process is labor-intensive and time-consuming.

## Problem Statement

Researchers commonly use **Fiji**, an extension of the open-source image processing platform ImageJ, for image analysis tasks. Although existing methods can achieve good neurite segmentation, accurately estimating neurite lengths remains challenging due to:
- overlapping neurites,
- branching structures,
- intersections and junctions,
- ambiguous neurite endpoints.

These complexities make fully automated length estimation difficult.

## Project Goal

The goal of this project is to develop a fast and reliable method for:
1. Segmenting neurites in transmitted light microscopy images.
2. Detecting neurite endpoints and branching/intersection points.
3. Estimating neurite lengths by approximating their trajectories with a set of representative points.
4. Supporting semi-automatic refinement, allowing an expert to:
   - validate the results,
   - add missing points,
   - merge neurite segments,
   - split incorrectly connected segments.

The long-term objective is to integrate the developed methodology into an **ImageJ/Fiji plugin** for practical use in pharmaceutical and biological research.

## Features

- Automated neurite segmentation.
- Detection of neurite endpoints and junctions.
- Approximate neurite length estimation.
- Semi-automatic expert correction workflow.
- Designed for future integration with ImageJ/Fiji.

## Motivation

By reducing the amount of manual annotation required for neurite analysis, this project aims to:
- accelerate the analysis of microscopy data,
- improve measurement consistency,
- support high-throughput pharmaceutical research,
- provide a practical tool for neuroscientific image analysis.

## Future Work

- Improve robustness in densely overlapping neurite networks.
- Enhance automatic detection of branching structures.
- Minimize the need for manual corrections.
- Develop a fully functional ImageJ/Fiji plugin for end users.

## License

This repository is part of a Master's thesis project. Licensing information will be added in the future by Miha Lazić.
