# 🧭 PathPilot – AI-Powered Career Development Platform

UnsaidTalks Hackathon (29 Nov 2026) MVP. Takes a student from career confusion to a personalised, trackable learning journey.

## 🎥 Demo video
**[Add your Google Drive screen-recording link here]** (mandatory)

## Features
1. **Onboarding** – education, year, interests, skills, goal, weekly hours, target weeks
2. **Career exploration** – 6 tech paths scored against your profile (match %)
3. **Skill assessment** – 0–3 self-rating per core skill
4. **Skill-gap analysis** – strengths vs gaps + AI insight
5. **Personalised roadmap** – weeks, hours and tasks computed from your gaps, hours/week and timeline (warns if it won't fit)
6. **Project recommendations** – beginner → capstone, level rises as you progress
7. **Progress dashboard** – task tracking, mastered skills, next step
8. **Adaptive** – finishing tasks auto-upgrades a skill and recalculates the plan
9. **Interview prep** – questions and checklist per career
10. **AI mentor chat** – optional Gemini LLM (your own API key); built-in rule-based guidance engine as offline fallback

## AI tools used
- Google Gemini API (`gemini-2.0-flash`), optional, user-supplied key, called from the browser
- Built-in scoring/planning engine (no external service) for matching, gap analysis and roadmap generation

## Run
No build step. Open `index.html` in a browser, or host free on GitHub Pages (Settings → Pages → main branch).

## Tech
Vanilla HTML/CSS/JavaScript, localStorage for persistence.

## Structure
```
index.html   # entire app
README.md
```
