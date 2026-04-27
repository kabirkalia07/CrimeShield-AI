# 🛡️ CrimeShield AI — Predictive Crime Alert System

CrimeShield AI is a state-of-the-art predictive policing dashboard and AI Agent pipeline designed for the Delhi Police and municipal authorities. It integrates multiple AI Agents to process raw crime data, detect anomalies, analyze temporal and spatial patterns, and automatically dispatch high-priority alerts to Beat Officers via WhatsApp.

## 🌟 Live Demo

The user interface for the predictive agent is available as a single-page interactive HTML mockup. 

👉 **Just open `index.html` in your web browser to view the interactive demo.**

### Demo Features:
- **Delhi Crime Map**: Visualizes historical incidents and predicted hotzones across major sectors (Sector 18, Dwarka, etc.).
- **CrewAI Pipeline Visualizer**: Animates the AI reasoning process step-by-step.
- **Terminal Simulator**: Displays live logs showing the Data Cleaning Specialist, Spatial Analyst, and Predictive Intelligence Agents executing their tasks.
- **WhatsApp Integration**: Simulates the automated generation of WhatsApp messages to Beat Officers for immediate deployment.

---

## 🧠 AI Agent Pipeline Architecture (CrewAI)

The system relies on a 5-stage sequential AI pipeline, powered by CrewAI:

1. **Profiling (The "What")**
   - **Agent**: Data Cleaning Specialist
   - **Task**: Establishes baseline crime rates from raw counts (e.g., Theft vs. Assault).
2. **Multivariate Analysis (The "Where & When")**
   - **Agent**: Spatial Analyst + Temporal Analyst
   - **Task**: Maps intersections of crime types, geographic sectors, and timeframes.
3. **Anomaly Detection (The "Bad Data" trap)**
   - **Agent**: Data Cleaning Specialist
   - **Task**: Identifies and drops impossible records (e.g., GPS coordinates in the ocean, invalid timestamps).
4. **Feature Creation (The "Time Extraction")**
   - **Agent**: Temporal Analyst
   - **Task**: Splits raw timestamps into actionable predictive columns (`Hour`, `Is_Night_Shift`, `DayOfWeek`).
5. **Feature Selection & Dispatch (The "Final Focus")**
   - **Agent**: Predictive Intelligence Analyst
   - **Task**: Isolates the strongest predictive signals and generates targeted dispatch alerts.

---

## 🛠️ Server Integration Guide

If you are looking to deploy this frontend dashboard with the live Python CrewAI backend, please read the included documentation:

👉 **[`Integration_Guide.md`](Integration_Guide.md)**

It contains the necessary Python/Flask boilerplate and the exact `crew_agent.py` code needed to stream agent execution logs directly to the dashboard using Server-Sent Events (SSE).

---

## 🚀 Setup for GitHub Pages

Because the entire mockup is contained within `index.html`, this repository can be immediately hosted for free using **GitHub Pages**.

1. Upload this folder to a new GitHub repository.
2. Go to your repository's **Settings** > **Pages**.
3. Under **Build and deployment**, set the source to `Deploy from a branch` and select the `main` branch.
4. Your fully interactive mockup will be live on the web within minutes!
