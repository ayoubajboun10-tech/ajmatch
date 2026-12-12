# AJMATCH

A lightweight responsive football scores dashboard built with plain HTML, CSS and JavaScript. No Node.js or build step required.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. For GitHub Pages, upload the contents of this folder to the root of your repository and enable Pages from the `main` branch.

## Included in this starter
- Responsive desktop/mobile layout
- Overview, live scores, matches, leagues and favorites pages
- Search across demo teams and competitions
- Match status filters
- Save favorites with browser localStorage
- Dark/light theme
- English, French and Arabic navigation labels (RTL layout)
- Moroccan Botola Pro included

## Important: data status
The displayed matches and scores are **illustrative demo data**, not live results. The interface is ready to be connected to a football API, but this ZIP does not contain an API key and does not claim to provide live data.

## Secure API integration (recommended next step)
Use a Supabase Edge Function as a server-side proxy:
1. Create a Supabase project.
2. Store your API-Football key as an Edge Function secret named `API_FOOTBALL_KEY`.
3. Have the Edge Function call the football provider and return only the fields the frontend needs.
4. Update `app.js` to fetch from your deployed function URL.
5. Never put the provider key in `app.js`, HTML, GitHub, or any public frontend file.

A starter folder for the Edge Function can be added when you are ready to connect your own Supabase project and API key.

## Project structure
- `index.html` — page structure
- `style.css` — responsive visual design
- `app.js` — demo data, navigation, filters, search, favorites and theme
