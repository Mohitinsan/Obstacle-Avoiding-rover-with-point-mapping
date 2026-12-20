# Obstacle Avoiding Rover with Point Mapping

An educational mobile robotics project exploring ultrasonic obstacle detection and MATLAB visualization of angle-wise distance measurements.

## Overview
The rover combines a mobile platform, ultrasonic distance sensing and a servo-mounted scanning sensor. MATLAB processes scan measurements and displays detected points on a square grid.

## Objectives
- Explore obstacle avoidance and embedded control.
- Record distance readings at different sensor angles.
- Visualize measured points in MATLAB on a square grid.
- Investigate communication reliability and measurement limitations.

## System overview
Sensor scanning → microcontroller → communication interface → MATLAB processing → grid visualization.

## Hardware and software
The project explored Arduino and ESP-based controllers, an ultrasonic sensor, a servo, an L298N motor driver and MATLAB. Final hardware and firmware revisions are pending verification.

## Repository layout
- `firmware/`: original embedded source code
- `matlab/`: mapping scripts
- `hardware/`: hardware documentation
- `results/`: verified scan logs and mapping outputs
- `documentation/`: project report

## Results and limitations
Original scan logs and screenshots are pending upload. Sensor range, invalid readings and communication reliability are important limitations to document. No numerical performance claims are made until the results are available for review.

## Status
Documentation initialized; original source code, experimental results and setup instructions pending upload.
