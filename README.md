# 🎮 Game Strategy Simulation Model: CS:GO Analytics Suite

[![Live Demo](https://img.shields.io/badge/View_Live_Project-FF9900?style=for-the-badge&logo=render&logoColor=white)](https://cs-go-strategy.onrender.com/)

Welcome to the **Game Strategy Simulation Model**, an advanced, data-driven esports command center. 

This application bridges the gap between raw match data and actionable tactical execution. It utilizes machine learning to predict match outcomes, applies strict mathematical algorithms to manage team economies, and features a custom interactive rendering engine to simulate complex map pathing.

> **Note:** The source code for this project is kept private. Click the "Live Demo" badge above to interact with the deployed application!

---

## 📖 Project Description

Professional esports matches involve highly complex, real-time variables. Teams constantly struggle to optimize limited $16,000 budgets and often execute predictable, static playcalls. 

This simulation model solves that problem by acting as an algorithmic "Coach." By inputting live game states (players alive, health, armor, bomb status), the suite outputs highly accurate win probabilities, dynamically allocates the optimal weapons and utility for all five players, and visually maps out the safest or fastest routes to execute a site take—complete with post-plant positioning logic.

---

## 🚀 Core Features

### 1. AI Tactical Predictor
* **Live Match State Processing:** Calculates CT vs. T win probabilities using an XGBoost Machine Learning model trained on extensive historical round data.
* **Behavioral Coach:** Utilizes the Google Gemini API to translate mathematical game states into natural language coaching directives, predicting enemy playstyles.
* **Tactical Risk Meter:** Generates a real-time 0-100% gradient risk analysis and highlights critical map choke points for upcoming engagements.

### 2. Algorithmic Economy Planner
* **Smart Budget Distribution:** Automatically allocates resources across a 5-man roster based on strict in-game rules (e.g., maximum $16,000 wallet limit).
* **Hierarchical Purchasing:** Algorithmically prioritizes Kevlar and Defuse Kits before calculating primary weapons and leftover utility budgets.
* **Role Assignment:** Dynamically assigns roles (Sniper, Entry/Rifler, Support, Eco) based on individual budgets. Snipers automatically prioritize smoke grenades, while Entry players prioritize flashbangs.

### 3. Interactive Map Router (A* Pathfinding)
* **Mathematical Routing:** Uses the A* (A-Star) algorithm over a digitized 80x80 coordinate matrix to calculate the exact pixel path from spawn to the objective.
* **Dynamic Splitting Engine:** Overcomes standard "5-man deathball" strategies by calculating up to 3 simultaneous paths for executes (e.g., 2-3 Splits or 1-1-3 Individual Spreads).
* **Smart Cover Splicing:** The "Safest Route" algorithm alters the matrix math to penalize Danger Zones and magnetically hug walls. Players do not walk through walls; the path dynamically splices directly into pre-defined safe cover nodes.
* **Execution Animation Engine:** A custom JavaScript `<canvas>` engine animates players in real-time. Defusers route directly to the bomb, while Snipers and Support players dynamically diverge to hold protective crossfires in safe zones.

---

## 🛠️ Technology Stack

* **Backend Server:** Python, Flask
* **Machine Learning:** XGBoost, Scikit-Learn, Pandas (Dataset Parsing)
* **Pathfinding:** A* Algorithm Matrix Math (`pathfinding` library)
* **Generative AI:** Google Gemini API
* **Frontend UI:** HTML5, CSS3, Vanilla JavaScript
* **Visual Rendering:** HTML5 `<canvas>` Animation Engine
* **Deployment:** Render Serverless Hosting
