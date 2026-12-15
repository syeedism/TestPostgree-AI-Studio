# TestPostgree AI Studio workspace

This public repository is an isolated copy of the app for importing into AI Studio and experimenting with UI and platform features. It was copied from `syeedism/TestPostgree`'s `render-deploy` branch at commit `efba869`. It does not sync with the production repository; changes here cannot affect production unless you deliberately port them.

## Keep production data and core safe

- This workspace uses placeholder Firebase settings. Do not put production Firebase credentials, database URLs, API keys, or user data here.
- Do not connect this copy to the production Firebase project or PostgreSQL database, and do not deploy this copy to Render.
- The main app's data and backend are handled by `server/`, `src/db/`, `firestore.rules`, and `firebase-applet-config.json`. Avoid changing or porting these files for UI-only work.
- For UI changes, focus on `src/components/`, `src/App.tsx`, `src/index.css`, and `public/`.
- Keep this repository's changes separate. When ready, review and port only the intended changes to `syeedism/TestPostgree`; do not overwrite or mirror the whole repository.

These are workflow guardrails, not technical file locks. The production repository remains separate and unchanged by edits made here.

## Local development

Install dependencies with `npm ci`, then run `npm run dev`. The app needs separate sandbox services and credentials for features that use a database, Firebase, email, or third-party APIs. Do not use production credentials for local or AI Studio previews.

`render.yaml` is retained as a reference for the main app's deployment setup. Do not create a Render Blueprint from this workspace.
