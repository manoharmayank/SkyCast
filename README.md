# SkyCast

SkyCast is a lightweight weather web app that lets you search for a city and view its current temperature, humidity, wind speed, pressure, and weather conditions using the OpenWeatherMap API.

## Features

- Search weather by city name
- Display current temperature and feels-like temperature
- Show humidity, pressure, and wind speed
- Display weather condition and icon
- Change the page background based on the weather condition

## Project structure

- `index.html` – app layout
- `style.css` – styling for the weather UI
- `script.js` – weather fetch logic and background switching
- `images/` – local assets used by the app

## How to run

### Option 1: Open directly in a browser

1. Open `index.html` in your browser.
2. Enter a city name and click the button to fetch weather data.

### Option 2: Run a local web server

From the project folder, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Live demo

Visit the app here:

https://sky-cast-eight-alpha.vercel.app

## API key

This app uses a hardcoded OpenWeatherMap API key in `script.js`. If the key stops working or you want to use your own account, replace the value in the script:

```javascript
const apiKey = "YOUR_API_KEY";
```

## Notes

- This is a front-end-only app.
- Internet access is required to fetch weather data from OpenWeatherMap.
- The app works best as a simple static site demonstration.
