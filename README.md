# My Vocab (PWA MVP)

## Included
- iPhone home-screen installable PWA (serve over HTTPS)
- 8 starter entries from the conversation
- Random English→Japanese / Japanese→English quiz
- Adaptive review intervals (simple heuristic): 1, 3, 7, 14, 30, 60 days
- Add/edit/search words
- JSON bulk import/export and local browser storage

## Run locally
Open `index.html` in a browser for basic use. For PWA install/offline caching, serve this folder over HTTPS (or localhost).

## iPhone install
1. Host the folder on an HTTPS static host (e.g. GitHub Pages).
2. Open the site in Safari on iPhone.
3. Share → Add to Home Screen.

## ChatGPT import today
Ask ChatGPT: "My Vocab用JSONで、word, meaning, detail, exampleの配列にして".
Copy the JSON into the "ChatGPT用の一括登録" box in the app.

## True automatic ChatGPT Actions integration
Not connected in this MVP. It requires a public HTTPS API endpoint, authentication, persistent cloud storage, and a ChatGPT GPT Action configured with an OpenAPI schema. This bundle does not contain credentials or a deployed endpoint. Do not publish secret keys in frontend code.
