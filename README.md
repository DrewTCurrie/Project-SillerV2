# Project Siller V2

Project Siller V2 is a computer-vision analytics platform for estimating FRC scoring outcomes from broadcast video.

## Project Scope

For the 2026 FRC game REBUILT, robots score foam balls ("FUEL") into an elevated HUB. Official data reports alliance-level totals but does not provide direct, event-level attribution from video. Project Siller V2 focuses on:

- Detecting FUEL scoring events from livestream footage
- Calibrating detected events against official totals from The Blue Alliance (TBA) API
- Improving consistency and repeatability compared to manual scouting workflows

## System Architecture

The platform is composed of:

1. A local vision worker
2. A secure backend service
3. A public dashboard

All computer-vision inference runs locally. Only summarized match results are transmitted externally.

## Detection and Estimation Pipeline

1. Detect the HUB using an object detector (YOLO-style model)
2. Stabilize HUB localization across frames
3. Detect FUEL within a HUB-centered region of interest
4. Generate candidate scoring events using temporal consistency checks
5. Select the most likely event set constrained by official alliance totals

This constrained selection step aligns predictions with known match outcomes while retaining confidence information from the vision model.

## Deliverables and Evaluation

Primary deliverable:
- Automated alliance-level FUEL scoring validated against official match totals

Evaluation metrics:
- Mean Absolute Error (MAE)
- Median percent error
- Candidate-event false-positive rate
- Robustness under HUB occlusion
- Processing latency per match

Target performance:
- MAE <= 2 FUEL per match
- Median percent error <= 5%
- Stable accuracy across multiple matches and events

## Risks and Mitigation

- Limited labeled data: region-of-interest restriction and augmentation
- Occlusions and broadcast overlays: stabilization and visibility gating
- Double counting: debounce logic and temporal filtering

## Roadmap

1. Backend scaffold, logging, and TBA integration
2. HUB detection and stabilization
3. FUEL detection and candidate-event logic
4. Constrained selection and evaluation harness
5. Error reduction and robustness tuning
6. Multi-event evaluation and documentation

## Future Work

If data quality is sufficient, the system can be extended from alliance-level totals to robot-level scoring estimates using probabilistic attribution and temporal filtering across matches.
