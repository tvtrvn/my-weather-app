# My Weather App

A simple, single-page weather app built with **React 19** and **Vite**. It lets users search for any city in the world and view its current temperature, humidity, wind speed, and a matching weather icon. Data is fetched from the [OpenWeatherMap API](https://openweathermap.org/api).

![Tech](https://img.shields.io/badge/React-19-61dafb) ![Tech](https://img.shields.io/badge/Vite-8-646cff) ![Tech](https://img.shields.io/badge/Node-%E2%89%A518-339933)

---

## Table of contents

1. [Features](#features)
2. [How to use the app](#how-to-use-the-app)
3. [Getting started](#getting-started)
4. [Available scripts](#available-scripts)
5. [Project structure](#project-structure)
6. [Code walkthrough](#code-walkthrough)
7. [Customizing the app](#customizing-the-app)
8. [Troubleshooting](#troubleshooting)

---

## Features

- Search current weather by city name.
- Auto-loads **Toronto** on first render as a default.
- Shows temperature in °C, humidity (%), and wind speed (km/h).
- Switches the displayed icon based on the weather condition returned by the API (clear, clouds, drizzle, rain, snow, mist).
- Friendly error alerts when the city is empty or not found.

---

## How to use the app

Once the app is running (see [Getting started](#getting-started)):

1. Open the app in your browser at `http://localhost:5500`.
2. The weather for **Toronto** is shown by default.
3. Type a city name (e.g. `London`, `Tokyo`, `Hanoi`) into the search box.
4. Click the magnifier icon to fetch the weather for that city.
5. The weather icon, temperature, location, humidity, and wind speed update on screen.

If the city doesn't exist or the field is empty, you'll see a browser `alert` telling you what's wrong.

---

## Getting started

### Prerequisites

- **Node.js** ≥ 18 (any recent LTS works).
- An **OpenWeatherMap API key**. Sign up for free at <https://openweathermap.org/api> and grab your key from the API keys page.

### Installation

```bash
git clone <your-repo-url>
cd my-weather-app
npm install
```

### Configure the API key

The app reads the API key from a Vite environment variable named `VITE_APP_ID`. Create a `.env.local` file in the project root with the following content:

```bash
VITE_APP_ID=your_openweathermap_api_key_here
```

> Vite only exposes env vars that are **prefixed with `VITE_`** to the client. Restart `npm run dev` after editing this file.

### Run the dev server

```bash
npm run dev
```

The app starts on `http://localhost:5500` (this port is set in `vite.config.js`).

---

## Available scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server with hot module replacement. |
| `npm run build` | Build a production bundle into `dist/`. |
| `npm run preview` | Serve the built `dist/` locally to test the production build. |
| `npm run lint` | Run ESLint over the project. |

---

## Project structure

```
my-weather-app/
├── index.html              # HTML entry point loaded by Vite
├── vite.config.js          # Vite + React plugin config (sets port to 5500)
├── eslint.config.js        # ESLint flat config
├── package.json            # Dependencies & npm scripts
├── .env.local              # Your API key (not committed)
├── public/                 # Static assets served at the site root
│   ├── favicon.svg
│   └── icons.svg
└── src/
    ├── main.jsx            # React app bootstrap
    ├── App.jsx             # Top-level component
    ├── index.css           # Global styles
    ├── assets/             # PNG icons for weather, search, etc.
    └── components/
        ├── Weather.jsx     # The main weather UI + data-fetching logic
        └── Weather.css     # Styles for the Weather component
```

---

## Code walkthrough

This section walks through every meaningful file in the project so you can see exactly how the pieces fit together.

### `index.html`

Vite uses `index.html` at the project root as the entry point. It loads `src/main.jsx` as an ES module.

```1:13:my-weather-app/index.html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Weather app - tvtrvn</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

- `<div id="root"></div>` is where React mounts the app.
- The `<script type="module">` tag tells the browser to load `main.jsx` as an ES module; Vite transforms JSX on the fly.

### `vite.config.js`

```1:10:my-weather-app/vite.config.js
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
  server: {
    port: 5500,
  }
})
```

- `@vitejs/plugin-react` enables JSX, Fast Refresh, and React-specific transforms.
- `server.port: 5500` makes `npm run dev` listen on port `5500` instead of Vite's default `5173`.

### `src/main.jsx`

```1:10:my-weather-app/src/main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

- `createRoot(...)` creates a React 18+/19 root attached to the `#root` element.
- `<StrictMode>` enables extra runtime checks (only in development) for things like unsafe lifecycles and effect double-invocation. It does nothing in production.
- Importing `./index.css` here applies global styles app-wide.

### `src/index.css`

```1:16:my-weather-app/src/index.css

@import url('https://fonts.googleapis.com/css2?family=Science+Gothic:wght@100..900&display=swap');


*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Science Gothic", sans-serif;
}

.app{
  min-height: 100vh;
  display: grid;
  background: #e2d4ff;
}
```

- Imports the **Science Gothic** font from Google Fonts.
- The universal selector `*` resets margins/paddings and applies the font.
- `.app` fills the viewport (`min-height: 100vh`), uses CSS grid to vertically/horizontally center its child, and gives the page a pale purple background.

### `src/App.jsx`

```1:12:my-weather-app/src/App.jsx
import Weather from "./components/Weather"

const App = () => {
  return (
    <div className='app'>
      <Weather/>

    </div>
  )
}

export default App
```

- The root component renders a single `<Weather/>` widget inside a `div.app` container so the page-level CSS can center it.

### `src/components/Weather.jsx`

This is the heart of the app. Let's break it apart piece by piece.

#### 1. Imports

```1:10:my-weather-app/src/components/Weather.jsx
import { useEffect, useRef, useState } from 'react'
import clear_icon from '../assets/clear.png'
import cloud_icon from '../assets/cloud.png'
import drizzle_icon from '../assets/drizzle.png'
import humidity_icon from '../assets/humidity.png'
import rain_icon from '../assets/rain.png'
import search_icon from '../assets/search.png'
import snow_icon from '../assets/snow.png'
import wind_icon from '../assets/wind.png'
import './Weather.css'
```

- React hooks: `useEffect`, `useRef`, `useState`.
- All weather-related PNG icons are imported so Vite bundles them and gives back URLs we can use as `<img src=...>`.
- `Weather.css` provides the component-specific styles.

#### 2. State and refs

```16:18:my-weather-app/src/components/Weather.jsx
    const inputRef = useRef()

    const [weatherData, setWeatherData] = useState(false);
```

- `inputRef` is a ref attached to the search `<input>` so we can read its current value without controlled state.
- `weatherData` holds the parsed API response (or `false` when there's nothing to show yet / on error). When it's truthy, the UI renders the weather details.

#### 3. Icon lookup table

```20:45:my-weather-app/src/components/Weather.jsx
    const allIcons = {
        "01d" : clear_icon,
        "01n" : clear_icon,

        "02d" : cloud_icon,
        "02n" : cloud_icon,
        "03d" : cloud_icon,
        "03n" : cloud_icon,

        "04d" : drizzle_icon,
        "04n" : drizzle_icon,

        "09d" : rain_icon,
        "09n" : rain_icon,
        "10d" : rain_icon,
        "10n" : rain_icon,
        "11d" : rain_icon,
        "11n" : rain_icon,

        "13d" : snow_icon,
        "13n" : snow_icon,

        "50d" : drizzle_icon,
        "50n" : drizzle_icon,

    }
```

OpenWeatherMap returns icon codes like `01d` (clear, day) or `10n` (rain, night). This object maps each code to one of our local PNGs so we can render a custom icon style instead of the API's default art.

#### 4. The `search` function

```47:82:my-weather-app/src/components/Weather.jsx
    const search = async (city)=>{

        if (city === "") {
            alert("Enter City Name");
            return;
        }

        try {
            const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${import.meta.env.VITE_APP_ID}`;

            const response = await fetch(url);

            const data = await response.json();

            if (!response.ok) {
                alert(data.message);
                return;
            }

            console.log(data);

            const icon = allIcons[data.weather[0].icon] || clear_icon;

            setWeatherData({
                humidity: data.main.humidity,
                windSpeed: data.wind.speed,
                temperature: Math.floor(data.main.temp),
                location: data.name,
                icon: icon
            })
            
        } catch (error) {
            setWeatherData(false);
            console.error("Error in fetching weather data");
        }
    }
```

What it does, line by line:

- Guards against an empty city name with a quick `alert`.
- Builds the OpenWeatherMap URL using:
  - `q=${city}` — the user's input.
  - `units=metric` — temperatures in Celsius, wind in m/s (the app labels it as km/h; see [Customizing](#customizing-the-app) to fix that).
  - `appid=${import.meta.env.VITE_APP_ID}` — reads the API key from `.env.local`.
- Fetches the URL and parses the JSON response.
- If the response is not OK (e.g. `404 city not found`), alerts the user with the API's error message.
- Maps the returned icon code to a local PNG, falling back to the clear icon if the code isn't in our table.
- Calls `setWeatherData(...)` with only the fields we actually display. `Math.floor` rounds the temperature down.
- On any thrown error, it resets `weatherData` to `false` so the UI hides the weather card and logs the error to the console.

#### 5. Loading default weather on mount

```84:86:my-weather-app/src/components/Weather.jsx
    useEffect(()=>{
        search("Toronto");
    },[])
```

`useEffect` with an empty dependency array runs once after the component mounts. This kicks off an initial search for Toronto so users see something other than an empty card on first load.

#### 6. The JSX UI

```90:120:my-weather-app/src/components/Weather.jsx
    return (
    <div className='weather'>
        <div className='search-bar'>
            <input ref={inputRef} type="text" placeholder="Search"/>
            <img src={search_icon} alt="" onClick={()=>search(inputRef.current.value)}/>
        </div>

        {weatherData?<>
        <img src={weatherData.icon} alt="" className='weather-icon'/>
        <p className='temperature'>{weatherData.temperature}°C</p>
        <p className='location'>{weatherData.location}</p>
        <div className="weather-data">
            <div className="col">
                <img src={humidity_icon} alt="" />
                <div>
                    <p>{weatherData.humidity} %</p>
                    <span>Humidity</span>
                </div>
            </div>
            <div className="col">
                <img src={wind_icon} alt="" />
                <div>
                    <p>{weatherData.windSpeed} Km/h</p>
                    <span>Wind Speed</span>
                </div>
            </div>
        </div>
        </>:<></>}

    </div>
    )
```

- The **search bar**: an uncontrolled `<input>` (read via `inputRef`) plus a clickable magnifier icon that calls `search(inputRef.current.value)`.
- The **conditional block** (`weatherData ? … : <></>`) only renders the weather card when we actually have data.
- Inside the card:
  - The big weather icon for the current condition.
  - Temperature (`°C`) and city name.
  - A `.weather-data` row with two columns: humidity (`%`) and wind speed (`Km/h`), each prefixed with a small icon.

### `src/components/Weather.css`

Styles the weather card:

- `.weather` — a gradient (`#2f4680 → #500ae4`) card that's centered (`place-self: center`) inside the grid set up by `.app`.
- `.search-bar` — flex row with rounded input and a circular icon button.
- `.temperature` / `.location` — large white typography.
- `.weather-data` — a flex row split into two `.col`s for humidity and wind speed.

### `eslint.config.js`

Flat ESLint config (ESLint 9 style) that:

- Ignores `dist/`.
- Applies recommended rules from `@eslint/js`, the React Hooks plugin, and the React Refresh plugin for Vite.
- Allows unused vars whose names start with an uppercase letter or underscore (handy for component imports and constants).

---

## Customizing the app

A few easy improvements you can make:

- **Default city.** Change `search("Toronto")` inside `useEffect` in `Weather.jsx` to any city you like.
- **Units.** OpenWeatherMap's `units=metric` returns wind in **m/s**, but the UI labels it `Km/h`. Either:
  - Multiply `data.wind.speed` by `3.6` before storing it, or
  - Change the label to `m/s`.
- **Fahrenheit.** Swap `units=metric` for `units=imperial` and update the `°C` label.
- **Press Enter to search.** Add `onKeyDown={(e) => e.key === 'Enter' && search(inputRef.current.value)}` to the `<input>`.
- **Port.** Change `server.port` in `vite.config.js` if `5500` is already in use.

---

## Troubleshooting

**"Invalid API key" / `401` alert.**
Your `VITE_APP_ID` is missing or wrong. OpenWeatherMap keys can take a few minutes to activate after you sign up. Double-check `.env.local` and restart `npm run dev`.

**"city not found" / `404` alert.**
The city name was misspelled or doesn't exist in the API. Try a common spelling (e.g. `Sao Paulo`, `New York`).

**The `import.meta.env.VITE_APP_ID` value is `undefined`.**
- The env var must be prefixed with `VITE_` (Vite security feature).
- The file must be in the project root, not inside `src/`.
- Restart the dev server after creating/editing `.env.local`.

**Port 5500 already in use.**
Edit `server.port` in `vite.config.js` or run `npm run dev -- --port 3000`.

---

Happy hacking! Pull requests and improvements welcome.
