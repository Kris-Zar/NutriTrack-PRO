# Contributing to NutriTrack PRO

Follow the [local setup](README.md#run-locally), then create a branch from the latest `main`. Keep each pull request focused on one change.

## Check your changes

- **Frontend** · Run `npm ci` and `npm run build` in `frontend/`. Check affected screens at desktop and mobile widths.
- **Backend** · Start the API and use [Swagger UI](http://localhost:8000/docs) to exercise changed routes. Include an invalid input case.
- **Meal tracking** · Create a sample profile, add a meal, check the dashboard totals, then delete the meal and verify the totals update.
- **Image analysis** · Distinguish the fixed example from a live Gemini result. Use a non-sensitive test image and report which mode you tested.

## Open a pull request

Explain the problem, the change, and how you verified it. Include before-and-after screenshots for visual changes. Mention any new environment variables and document them in the relevant example file.

Review your diff for credentials, private data, and generated files. Redact keys and connection strings from logs and screenshots.
