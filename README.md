# AI Honking and Noise Pollution Detection System

A Modern Web Application project that detects vehicle honking using roadside
microphones and audio classification, reads the number plate with a camera,
and shows the noisiest areas of the city on a live dashboard.

**Live demo:** https://muse.ai/s/honking-detection-demo-xkxf72rbxyhixwxu/A4v-kB2PytnnMoGwkO7GlETzCH5JAuzOua7yrmZqSG4

## Problem
- Unnecessary honking is a major source of noise pollution in Indian cities.
- Silence zones (hospitals, schools) are rarely enforced.
- Traffic police cannot monitor every junction manually.

## Solution / Features
- Roadside microphones detect honks via audio classification (vehicle type + dB level).
- Camera captures the number plate and creates a violation report.
- Dashboard ranks the noisiest areas and tracks honks per day.
- Silence-zone alerts for hospital/school areas.

## Tech Stack
React · Python (audio ML) · Node.js · MongoDB · REST API

## Base Papers
1. Maity et al., "AClassiHonk: A System Framework to Annotate and Classify Vehicular Honk from Road Traffic", Environmental Monitoring and Assessment, Springer 2024. DOI: 10.1007/s10661-024-13101-3
2. Maity et al., "Real-Time Car Honk Detection for On-the-Go Application using Lightweight Deep Learning Model", IEEE ANTS 2024. DOI: 10.1109/ANTS63515.2024.10898423
3. Yuan et al., "An Auditory-Visual Cooperative Perception Method for Honking Vehicle Localization", PLOS ONE 2025. DOI: 10.1371/journal.pone.0337352

## Run the demo locally
Open `index.html` in any browser. It is a self-contained simulation
(sample data) of the live noise dashboard and honk feed.

---
Bhushan Mahavir Niprul · Third Year B.Tech, AI & DS · Yashoda Technical Campus, Satara
