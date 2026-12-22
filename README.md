# NutriTrack PRO

[**Open NutriTrack**](https://nutritrack-frontend-behf.onrender.com/) · [Local setup](#run-locally) · [Configuration](#configuration) · [Contributing](CONTRIBUTING.md)

Log a meal by typing in the details or uploading a food photo. NutriTrack uses Google Gemini to estimate calories, protein, carbohydrates, and fat. Review the estimate before logging it, then see how the meal fits your daily targets.

> The public app uses live image analysis and temporary storage. The first request can take a minute while the API wakes up. Profiles and meals reset when the server restarts. Use sample data and avoid uploading sensitive photos.

## A day in NutriTrack

| View | What you can do |
| --- | --- |
| Profile | Set your activity level and fitness goal to calculate daily targets. |
| Log Meals | Choose a meal type, then enter nutrition values manually or estimate them from a photo. |
| Dashboard | Compare daily calories and macros with your targets and check your meal count. |
| Foods | Browse entries by date and remove incorrect logs. |

Photo estimates depend on visible ingredients and portion size. For packaged foods, use the label to check the numbers.

## How it works

The [React frontend](frontend/src/App.js) uses Tailwind CSS and calls the [FastAPI backend](backend/server.py) under `/api`. The backend handles two independent tasks.

- **Image analysis** sends the uploaded image to Gemini when a server-side key and the SDK are available. Without either, the endpoint returns a fixed “Demo grain bowl” example.
- **Storage** keeps profiles and meals in memory by default. Connect MongoDB to retain them across restarts.

The browser stores a generated user ID in local storage. Clearing site data or changing browsers gives you a different ID. This ID provides no authentication. Add authentication and ownership checks before storing private user data in a shared deployment.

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
