# SpeakMate AI – Energy Engineering Edition

A single-file responsive website for energy engineers learning English and Thai.

## Features
- Dashboard, AI speaking room, daily energy news (sample data), engineering library
- My English: vocabulary, grammar quiz, pronunciation, advanced phrases, daily plan
- Conversation practice with corrections, polished sentences and new phrases
- Thai for beginners: lessons, letters, tones, quiz, Thai practice
- English / Burmese interface switch

## Run locally
Open `index.html` in Chrome or Edge.

## Publish on GitHub Pages
1. Create a new repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site appears at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` after a minute or two.

## Notes
- Outside Claude, the tutors use built-in answers and correction rules. Voice input uses the browser (Chrome or Edge work best).
- To make the news dashboard update daily, replace the `NEWS` array in `index.html` with data from a news API or a small backend.
- For a fully open-ended AI tutor, call a language-model API from a server you control. Never put an API key in `index.html`.
