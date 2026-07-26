# The Picture Palace

A movie discovery and review site built with vanilla HTML, CSS, and JavaScript, powered by [The Movie Database (TMDB)](https://www.themoviedb.org/) API.

## Features

- Browse popular movies, updated in real time from TMDB
- Search for any title
- Hover (or focus) a poster to reveal its overview, styled as a torn ticket stub
- Color-coded rating stamps (green / orange / red) based on audience score
- Loading skeletons while results are fetched
- Responsive layout down to mobile
- Accessible: visible keyboard focus, `prefers-reduced-motion` respected

## Project structure

```
├── index.html      # Page markup and layout
├── style.css       # Styling — ticket-stub cinema theme
└── script.js       # Fetches movies from TMDB and renders cards
```

## Getting started

1. Clone this repository.
2. Get a free API key from [TMDB](https://www.themoviedb.org/settings/api).
3. Open `script.js` and replace the `API_KEY` value with your own key.
4. Open `index.html` in a browser — no build step or server required.

## A note on the API key

For simplicity, this demo calls the TMDB API directly from client-side JavaScript, which means the API key is visible in the browser. This is fine for local use or a portfolio demo. For a production deployment, proxy requests through a small backend or serverless function so the key isn't shipped to users.

## Tech

- HTML5 / CSS3 (custom properties, CSS Grid)
- Vanilla JavaScript (Fetch API, no frameworks)
- Fonts: Bebas Neue, Inter, JetBrains Mono
- Data: [TMDB API](https://www.themoviedb.org/documentation/api)

## License

MIT — feel free to fork and adapt.
