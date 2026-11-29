# VoiceBridge – A Voice-First Student Opportunity Platform

**Live Demo:** [https://hijaz-07.github.io/voicebridge-prototype/]
**Video Walkthrough:** [YOUR YOUTUBE LINK HERE]

## 💡 The Problem
College students have diverse skills—some know Python, some are great at design, others have project ideas. However, they lack a centralized platform to find affordable peer mentors, earn money by teaching, or find collaborators for their projects. Existing platforms require tedious typing, form-filling, and navigating complex dashboards.

## 🚀 The Solution
VoiceBridge is a mobile-first, **voice-driven** platform. Students don't need to type search queries; they can simply speak their goals. 
We focus on four core pathways:
- **LEARN:** Find peer mentors from other colleges.
- **EARN:** Share your skills and run paid sessions.
- **BUILD:** Find teammates for projects.
- **GROW:** Discover challenges and opportunities beyond campus.

The voice search supports English, Malayalam, Hindi, and Tamil to ensure accessibility for all Indian students.

## 🛠️ How to Run Locally (Docker)
This project is fully containerized. To run it on a fresh clone:

1. Make sure Docker Desktop is running.
2. In the project root, run:
   ```bash
   docker compose up --build
Open http://localhost:8080 in your browser.

💻 Tech Stack
Frontend: HTML5, CSS3, Vanilla JavaScript (Mobile-first, responsive).

Voice API: Web Speech API (SpeechRecognition) for natural language input.

Deployment: Docker (Nginx Alpine image) & GitHub Pages.

⚠️ Prototype Note
This is a front-end prototype for the Scaler x WisprFlow Hackathon. Voice recognition relies on browser support (best experienced on Google Chrome). Payment flows and backend verification (e.g., GitHub verification for projects) are mocked for demonstration purposes.
