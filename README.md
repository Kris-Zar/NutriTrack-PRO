<div align="center">

# 🥗 NutriTrack PRO

**Log a meal by hand or from a photo. See how it changes your day.**

[![Open NutriTrack](https://img.shields.io/badge/Open_NutriTrack-91D20B?style=for-the-badge&logo=render&logoColor=111111)](https://nutritrack-frontend-behf.onrender.com/)
[![React](https://img.shields.io/badge/React-18181B?style=for-the-badge&logo=react)](frontend/src/App.js)
[![FastAPI](https://img.shields.io/badge/FastAPI-18181B?style=for-the-badge&logo=fastapi)](backend/server.py)
[![Gemini](https://img.shields.io/badge/Gemini-18181B?style=for-the-badge&logo=googlegemini)](#log-from-a-photo)

[Try a sample meal](#try-a-sample-meal) · [Architecture](#how-it-works) · [Run locally](#run-locally) · [Configuration](#configuration) · [Deploy](#deploy-on-render)

</div>

A berry oat bowl takes up **26%** of the demo’s daily calorie target. The dashboard shows what that leaves for the rest of the day, alongside separate goals for protein, carbohydrates and fat.

[![Live dashboard after logging a sample breakfast showing 520 of 2,000 calories and three macro progress bars](docs/nutritrack-dashboard.jpg)](https://nutritrack-frontend-behf.onrender.com/)

## Try a sample meal

Open the [live demo](https://nutritrack-frontend-behf.onrender.com/) and choose **Log Meals → Breakfast → Manual Entry**. Use these fictional values to reproduce the screenshot.

| Food | Serving | Calories | Protein | Carbs | Fat |
|:---|:---|---:|---:|---:|---:|
| Berry oat bowl (demo) | 1 serving | 520 kcal | 26 g | 68 g | 16 g |

Select **Log Food**, then open **Dashboard**. With an empty log and the default 2,000 kcal target, you’ll see **1,480 calories remaining**. Open **Foods** to find the entry by date or remove it. To try different targets, set an activity level and goal in **Profile**.

> The public demo uses temporary storage. Render may take a minute to wake the API, and a restart clears profiles and meals. Use sample data and non-sensitive images.

## Log from a photo

Choose a meal type, switch to **Image Analysis**, then select **Choose Image** and **Analyze Food Image**. Review the estimated serving and macros before logging. A photo can hide ingredients such as cooking oil, and portion sizes are hard to judge without a reference.

![NutriTrack Log Meals screen with Breakfast selected and the Image Analysis upload panel open](docs/nutritrack-photo.jpg)

**What’s live** · Profile, Log Meals, Dashboard and Foods support the meal tracking workflow. The minerals and vitamins panel shows example values. Planner, Recipes, Progress and Fasting currently display “Coming Soon.”

## How it works

```mermaid
flowchart TD
    A[Manual entry] --> D[Review meal details]
    B[Food photo] --> C[FastAPI image analysis]
    C -->|Gemini estimate or demo example| D
    D -->|Log Food| E[FastAPI meal log]
    E --> F[(Memory or MongoDB)]
    F --> G[Daily totals]
    F --> H[Food history]
    style D fill:#93d318,color:#121212,stroke:#659508
    style G fill:#19191c,color:#b4ee4e,stroke:#93d318
```

The [React and Tailwind interface](frontend/src/App.js) calls the [FastAPI backend](backend/server.py) under `/api`. Image analysis and storage can be configured independently.

| Feature | Default local behavior | Optional integration |
|---|---|---|
| Photo analysis | A fixed **Demo grain bowl** when the key or SDK is missing | Gemini estimates nutrients from the uploaded image |
| Meal history | In-memory records reset on restart | MongoDB retains profiles and meals across restarts |

The browser keeps a generated user ID in local storage. Clearing site data or switching browsers changes the ID. It provides no authentication. Add authentication and ownership checks before storing private data in a shared deployment.

## Run locally

Use Python 3.11+ and Node.js 22 with npm. You can try the core workflow without external credentials.

```sh
git clone https://github.com/Kris-Zar/NutriTrack-PRO.git
cd NutriTrack-PRO
```

### 1. Start the API

From the repository root, run the following in PowerShell.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirement.txt
.\.venv\Scripts\python.exe -m uvicorn server:app --reload
```

<details>
<summary>macOS and Linux</summary>

```sh
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirement.txt
.venv/bin/python -m uvicorn server:app --reload
```

</details>

Check [API health](http://localhost:8000/api/health) or explore the [interactive API docs](http://localhost:8000/docs).

### 2. Start the web app

Open a second terminal at the repository root.

```sh
cd frontend
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000), create a sample profile, and log a meal. Check the dashboard totals, then find the entry in Foods.

## Configuration

Copy [backend/.env.example](backend/.env.example) to `backend/.env` to override the defaults. Restart the API after edits. Keep credentials out of Git and the frontend.

| Backend variable | Purpose |
| --- | --- |
| `GOOGLE_API_KEY` | Enables real photo estimates. Create a key in [Google AI Studio](https://aistudio.google.com/apikey). |
| `GEMINI_MODEL` | Overrides the default `gemini-3.8-flash`. Select an image-capable model available to your project. |
| `DEMO_MODE` | Set to `true` for temporary storage, including when using Gemini. |
| `MONGO_URL` | MongoDB connection string. Set this and `DEMO_MODE=false` for persistence. Without a URL, storage stays in memory. |
| `DB_NAME` | MongoDB database name, default `nutritrack`. |
| `CORS_ORIGINS` | Comma-separated frontend origins without spaces or trailing slashes. |

The [frontend environment file](frontend/.env.example) only needs `REACT_APP_BACKEND_URL` when the API runs somewhere other than `http://localhost:8000`. Use the base URL without `/api`. Rebuild the frontend after changing it.

## Deploy on Render

Connect a fork to Render as a Blueprint using [render.yaml](render.yaml). It creates a Python web service and a static site, then passes the API hostname to the frontend build.

1. Set the storage variables and optional Gemini credentials on **nutritrack-api**.
2. Set `CORS_ORIGINS` to the deployed frontend origin.
3. Check `/api/health` on the API service. The Gemini flags confirm configuration and SDK availability. Test a photo to verify model access.

## Contributing

See the [contribution guide](CONTRIBUTING.md) for local checks and pull request expectations.

Created by **Gyanendra** · Developed by **Parth**
