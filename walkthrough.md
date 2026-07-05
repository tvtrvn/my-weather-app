# My Weather App — Complete Codebase Walkthrough

A comprehensive guide for anyone (especially a first-time reader) who wants to understand every part of this small React application: what it does, how it works, where each piece lives, and what every term means.

---

## 1. Introduction

This is a single-page weather application built as a personal learning project. The user types the name of a city, the app calls the public **OpenWeatherMap API**, and the page displays the city's current weather as a clean dark-gradient card.

The displayed information is intentionally minimal so the UI is uncluttered:

| Field | Example value | Source |
|---|---|---|
| Weather icon | Cloud / Clear / Rain / Snow / Drizzle PNG | Mapped from the API's icon code |
| Temperature | `12°C` | `main.temp` from the API, floored |
| Location | `Toronto` | `name` from the API |
| Humidity | `64 %` | `main.humidity` from the API |
| Wind speed | `18 Km/h` | `wind.speed` (m/s) × 3.6 |

On first load, the app auto-runs a search for **Toronto** so the user always sees something instead of an empty card.

Although the codebase is tiny (one main component, ~125 lines of JSX), it covers a surprising number of foundational React/Vite concepts: hooks (`useState`, `useEffect`, `useRef`), `import.meta.env` for secrets, the `fetch` API, async/await, conditional rendering, and an asset-import pattern that lets Vite bundle PNGs.

---

## 2. High-Level Architecture

There is no backend. The browser talks directly to OpenWeatherMap, and the API key is embedded in the bundle at build time via a Vite environment variable.

```
+----------------------------+
|       User's Browser       |
|  React 19 + Vite 8 bundle  |
|  (localhost:5500 or CDN)   |
+-------------+--------------+
              |
              | HTTPS GET
              |  api.openweathermap.org/data/2.5/weather
              |  ?q={city}&units=metric&appid={VITE_APP_ID}
              v
+----------------------------+
|     OpenWeatherMap API     |
|  (third-party REST service)|
+----------------------------+
```

**Request lifecycle in plain English:**

1. The user opens the app in a browser. React mounts `<App />` which renders `<Weather />`.
2. `Weather`'s `useEffect` fires on mount and calls `search("Toronto")`.
3. `search` builds a URL containing the city and the `VITE_APP_ID` API key, then calls `fetch`.
4. OpenWeatherMap responds with a JSON blob. The function picks out humidity, temperature, location, wind speed, and an icon code.
5. The icon code (e.g. `04n`) is mapped via the `allIcons` lookup table to one of the eight local PNGs bundled by Vite.
6. `setWeatherData({...})` stores the result. React re-renders. The weather card appears.
7. The user types a different city, clicks the search icon (or submits the form), and `search` runs again with the new value.

---

## 3. Tech Stack at a Glance

| Layer | Technology | Purpose |
|---|---|---|
| UI framework | React 19 | Component model, hooks, JSX |
| Build tool | Vite 8 | Dev server, JSX transform, asset bundling, env var injection |
| Bundler plugin | `@vitejs/plugin-react` | Fast Refresh + React-specific transforms |
| Language | JavaScript (ESM) | Plain JS — no TypeScript |
| Styling | Hand-written CSS | Two stylesheets: global `index.css`, component-scoped `Weather.css` |
| Font | Google Fonts (Science Gothic) | Imported via `@import url(...)` in `index.css` |
| Data source | OpenWeatherMap REST API | `GET /data/2.5/weather` |
| Linting | ESLint 9 (flat config) | `@eslint/js` recommended + React Hooks + React Refresh rules |
| Package manager | npm | Standard `package.json` / `package-lock.json` |

There is no router (single page), no state library (one `useState`), no test framework, and no backend.

---

## 4. Project Layout

```
my-weather-app/
├── index.html              # HTML entry point loaded by Vite
├── vite.config.js          # Vite + React plugin config (port 5500)
├── eslint.config.js        # ESLint flat config
├── package.json            # Dependencies and npm scripts
├── package-lock.json
├── .env.local              # Local-only API key (not committed)
├── README.md               # Quickstart and project overview
├── AGENTS.md / CLAUDE.md   # Notes for AI coding agents (GitNexus instructions)
├── public/                 # Static assets served from site root
│   ├── favicon.svg
│   └── icons.svg
└── src/
    ├── main.jsx            # React entry: createRoot + StrictMode + <App />
    ├── App.jsx             # Top-level component, wraps <Weather />
    ├── index.css           # Global reset, font, page background
    ├── assets/             # PNG icons (bundled by Vite, not in /public)
    │   ├── clear.png
    │   ├── cloud.png
    │   ├── drizzle.png
    │   ├── humidity.png
    │   ├── rain.png
    │   ├── search.png
    │   ├── snow.png
    │   └── wind.png
    └── components/
        ├── Weather.jsx     # The entire app: state, fetch, JSX
        └── Weather.css     # Card, search bar, and data-row styling
```

**`public/` vs `src/assets/`:** Files in `public/` are copied verbatim to the dist root and referenced by absolute path (`/favicon.svg`). Files in `src/assets/` are *imported* in JavaScript — Vite fingerprints them, inlines small ones as base64, and rewrites the import to the final URL. This app uses `src/assets/` for the icon PNGs so it can reference them like `import clear_icon from '../assets/clear.png'`.

---

## 5. How to Run Locally

### Prerequisites

- **Node.js 18 or later** (any recent LTS).
- An **OpenWeatherMap API key** — free at <https://openweathermap.org/api>. New keys can take up to ~10 minutes to activate.

### Step 1: Install dependencies

```bash
cd my-weather-app
npm install
```

### Step 2: Configure the API key

Create a file named `.env.local` in the project root:

```bash
VITE_APP_ID=your_openweathermap_api_key_here
```

Why `VITE_APP_ID` and not `APP_ID`? Vite only exposes environment variables to the client bundle if they are **prefixed with `VITE_`**. This is a deliberate safety rail — it makes it harder to accidentally ship a server-only secret to the browser.

The file is named `.env.local` (not `.env`) so it is git-ignored by default in most templates. Important: a Vite client-side env var is *not actually secret* — anyone who opens the deployed bundle can read it. OpenWeatherMap free-tier keys are scoped enough that this is acceptable; do not put a paid key here.

### Step 3: Start the dev server

```bash
npm run dev
```

The app opens at `http://localhost:5500`. The port comes from `vite.config.js`:

```js
server: {
  port: 5500,
}
```

Vite watches the filesystem and uses **HMR (Hot Module Replacement)** — saving a `.jsx` or `.css` file updates the browser without losing component state.

---

## 6. How to Deploy

The project produces a fully static bundle (HTML, JS, CSS, PNGs), so any static host works.

### Build

```bash
npm run build
```

This writes a production bundle to `dist/`. Open `dist/index.html` in a browser via a local server (not `file://`) or run:

```bash
npm run preview
```

### Vercel (recommended)

1. Push the repo to GitHub.
2. Go to <https://vercel.com>, click **Add New Project**, import the repo.
3. Vercel auto-detects Vite. Confirm: build command `npm run build`, output `dist`.
4. Under **Environment Variables**, add `VITE_APP_ID` with your OpenWeatherMap key.
5. Deploy.

### Netlify

1. **New site from Git** → pick the repo.
2. Build command `npm run build`, publish directory `dist`.
3. Site settings → **Environment variables** → add `VITE_APP_ID`.

### GitHub Pages

GitHub Pages serves from the repo root or `/docs`, and project pages are served from `/<repo-name>/`. To make Vite emit asset paths that work there, add `base: '/<repo-name>/'` to `vite.config.js` before building, push `dist/` to a `gh-pages` branch, and enable Pages on that branch.

---

## 7. Code Deep-Dive

### `index.html`

```html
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

Vite treats `index.html` as the entry point. The `<script type="module" src="/src/main.jsx">` line tells the browser to load `main.jsx` as an ES module. In dev, Vite serves it transformed on demand; in `build`, Vite hashes and minifies it into `dist/assets/`.

The empty `<div id="root">` is the DOM node React mounts onto.

### `vite.config.js`

```js
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5500,
  }
})
```

- `react()` plugin enables JSX, Fast Refresh, and React-specific Babel transforms.
- `server.port: 5500` overrides Vite's default `5173`. Useful here because `5500` is the Live Server VS Code default.
- `defineConfig(...)` is just a typed wrapper — it gives the user IntelliSense on the config object but is functionally identical to `export default { ... }`.

### `src/main.jsx`

```jsx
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

The React 18+ entry pattern:

- `createRoot(...)` enables concurrent rendering features.
- `<StrictMode>` activates extra runtime checks **only in development**: detection of unsafe lifecycle methods, deprecated API usage, and intentional double-invocation of effects to surface side-effect bugs. It is a no-op in production.
- Importing `./index.css` at the top causes Vite to inline the CSS into a `<style>` tag (dev) or extract it into a hashed CSS file (build).

### `src/index.css`

```css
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

- Loads **Science Gothic** from Google Fonts. The `wght@100..900` syntax pulls all weights (variable font).
- The universal selector resets browser margins/paddings, switches the box model to `border-box`, and applies the font globally.
- `.app` is the page wrapper. `min-height: 100vh` ensures it fills the viewport; `display: grid` makes its single child (`<Weather/>`) easy to center via the child's `place-self: center` declaration.

### `src/App.jsx`

```jsx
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

A trivial wrapper. Its job is to provide the `.app` container so the Weather card lands centered on the pale-purple page background.

### `src/components/Weather.jsx`

This file is the entire app. It is broken into six logical sections below.

#### 7.1 Imports

```jsx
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

Each PNG `import` is a Vite asset import. At build time, Vite copies the file to `dist/assets/clear.<hash>.png` and replaces the import with the hashed URL string. At dev time, Vite serves the file on the fly and the import resolves to a localhost URL. Either way, `clear_icon` ends up as a regular string you can pass to `<img src={clear_icon}>`.

#### 7.2 State and refs

```jsx
const inputRef = useRef()
const [weatherData, setWeatherData] = useState(false);
```

**`useRef()`** returns a mutable container `{ current: ... }` that persists across renders without triggering re-renders when changed. Attaching `<input ref={inputRef}>` lets React fill `inputRef.current` with the underlying DOM `<input>` element. We read its `.value` directly instead of going through controlled state — a tiny optimization for a search box where keystroke-level re-renders add nothing.

**`useState(false)`** initializes `weatherData` to the boolean `false`. Why `false` rather than `null`? It is used purely as a truthy/falsy gate in JSX (`weatherData ? <Card/> : null`); either value would work.

Once the API returns, `weatherData` holds an object: `{ humidity, windSpeed, temperature, location, icon }`.

#### 7.3 Icon lookup table

```jsx
const allIcons = {
  "01d": clear_icon, "01n": clear_icon,
  "02d": cloud_icon, "02n": cloud_icon,
  "03d": cloud_icon, "03n": cloud_icon,
  "04d": drizzle_icon, "04n": drizzle_icon,
  "09d": rain_icon, "09n": rain_icon,
  "10d": rain_icon, "10n": rain_icon,
  "11d": rain_icon, "11n": rain_icon,
  "13d": snow_icon, "13n": snow_icon,
  "50d": drizzle_icon, "50n": drizzle_icon,
}
```

OpenWeatherMap returns an icon code in `data.weather[0].icon`. The codes follow the pattern `<group><d|n>`, where `d` is day and `n` is night:

| Code group | Condition | Mapped PNG in this app |
|---|---|---|
| `01` | Clear sky | `clear.png` |
| `02` / `03` | Few / scattered / broken clouds | `cloud.png` |
| `04` | Overcast / drizzle (loosely treated as drizzle here) | `drizzle.png` |
| `09` / `10` / `11` | Shower, rain, thunderstorm | `rain.png` |
| `13` | Snow | `snow.png` |
| `50` | Mist | `drizzle.png` (no mist asset available) |

The mapping is intentional but lossy: there are only eight PNGs, so some distinct weather conditions share an icon.

Note: this object is currently defined *inside* the component body, so a fresh object is allocated every render. Moving it outside the component (or wrapping in `useMemo`) would be a minor optimization.

#### 7.4 The `search` function

```jsx
const search = async (city) => {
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

    const icon = allIcons[data.weather[0].icon] || clear_icon;

    setWeatherData({
      humidity: data.main.humidity,
      windSpeed: Math.round(data.wind.speed * 3.6),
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

Step-by-step:

1. **Empty-string guard.** Avoids issuing an obviously-bad request when the input is blank.
2. **URL assembly.**
   - `q=${city}` — the search query.
   - `units=metric` — temperature in Celsius and wind in metres per second.
   - `appid=${import.meta.env.VITE_APP_ID}` — the API key. `import.meta.env` is Vite's compile-time replacement for `process.env` in the browser.
3. **Fetch and parse.** `await fetch(url)` returns a `Response`. `await response.json()` parses the body. Both are awaited so the function reads top-to-bottom.
4. **Non-OK responses.** OpenWeatherMap returns `404` with `{cod: "404", message: "city not found"}`. The check `!response.ok` covers any 4xx/5xx status. The message is forwarded to a native `alert`.
5. **Icon resolution.** `allIcons[data.weather[0].icon]` looks up our local PNG. The `|| clear_icon` fallback handles the (rare) case where OpenWeatherMap introduces a new code we don't have a mapping for.
6. **Wind conversion.** API returns m/s. `× 3.6` converts to km/h. `Math.round` keeps the displayed number tidy.
7. **Temperature flooring.** `Math.floor` always rounds down — `19.7°` displays as `19°`. Using `Math.round` would be slightly more accurate, but the difference is cosmetic.
8. **Error handling.** A thrown error (network failure, CORS issue, malformed JSON) flips `weatherData` back to `false`, hiding the card. The reason is logged but not shown to the user — a friendlier app would surface a toast or error state.

#### 7.5 Default-on-mount effect

```jsx
useEffect(() => {
  search("Toronto");
}, [])
```

Empty dependency array → runs exactly once after the component mounts. This avoids the "blank card on first paint" experience.

Under React 19 + `<StrictMode>` in development, effects intentionally run **twice** in dev to surface side-effect bugs. That means the dev server fires two `search("Toronto")` requests on first load. This does not happen in production builds.

#### 7.6 JSX UI

```jsx
return (
  <div className='weather'>
    <form className='search-bar' onSubmit={(e) => { e.preventDefault(); search(inputRef.current.value); }}>
      <input ref={inputRef} type="text" placeholder="Search"/>
      <button type="submit" className="search-btn" aria-label="Search">
        <img src={search_icon} alt="" />
      </button>
    </form>

    {weatherData ? <>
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
    </> : <></>}
  </div>
)
```

Three things worth noting:

- The search bar is a real `<form>` with `onSubmit`. That means pressing **Enter** while typing also submits — a nicer touch than only handling the icon click.
- `<button type="submit">` has `aria-label="Search"` for screen readers since the visible content is just an icon image.
- `{weatherData ? <>…</> : <></>}` — a React fragment short-circuit. When `weatherData` is `false`, nothing renders below the search bar.

### `src/components/Weather.css`

```css
.weather {
  place-self: center;
  padding: 40px;
  border-radius: 10px;
  background-image: linear-gradient(45deg, #2f4680, #500ae4);
  display: flex;
  flex-direction: column;
  align-items: center;
}
```

`.weather` is the navy-to-violet gradient card. `place-self: center` works because the parent `.app` is a CSS grid, so the child can position itself in both axes with a single property.

```css
.search-bar { display: flex; align-items: center; gap: 12px; }
.search-bar input { height: 50px; border: none; outline: none; border-radius: 40px; padding-left: 25px; color: #626262; background: #ebfffc; font-size: 18px; }
.search-bar img { width: 50px; padding: 15px; border-radius: 50%; background: #ebfffc; cursor: pointer; }
.search-btn { border: none; background: none; padding: 0; cursor: pointer; }
```

The search bar is a flex row. The input has a pill shape; the icon sits inside a circular button so the two feel paired.

```css
.temperature { color: #fff; font-size: 80px; line-height: 1; }
.location { color: #fff; font-size: 40px; }
.weather-data { width: 100%; margin-top: 40px; color: #fff; display: flex; justify-content: space-between; }
.weather-data .col { display: flex; align-items: flex-start; gap: 12px; font-size: 22px; }
.weather-data .col span { display: block; font-size: 16px; }
.weather-data .col img { width: 26px; margin-top: 10px; }
```

The two info columns (humidity / wind) split the card width via `justify-content: space-between`.

### `eslint.config.js`

A flat ESLint 9 config that:

- Ignores `dist/`.
- Applies recommended rules from `@eslint/js`.
- Applies React Hooks rules (`exhaustive-deps`, `rules-of-hooks`).
- Applies React Refresh's `only-export-components` rule to keep Fast Refresh happy.
- Permits unused identifiers that match `^[A-Z_]` so component imports and uppercase constants don't trigger warnings.

---

## 8. Data Flow End-to-End

The full journey from "open the tab" to "see Toronto's weather" looks like this:

```
Browser                React/Weather             OpenWeatherMap
   |                        |                          |
   |-- load index.html      |                          |
   |   load main.jsx        |                          |
   |                        |                          |
   |   App mounts           |                          |
   |   Weather mounts ----->|                          |
   |                        |-- useEffect fires        |
   |                        |   search("Toronto")      |
   |                        |   fetch(API url) ------> |
   |                        |                          |-- query lookup
   |                        |<-- 200 JSON ------------ |
   |                        |   parse data.weather[0]  |
   |                        |   map icon code -> PNG   |
   |                        |   setWeatherData({...})  |
   |   <Weather/> re-renders|                          |
   |   card appears         |                          |
   |                        |                          |
   |   user types "London"  |                          |
   |   submits form ------->|                          |
   |                        |   search("London")       |
   |                        |   fetch(API url) ------> |
   |                        |<-- 200 JSON ------------ |
   |                        |   setWeatherData({...})  |
   |   card re-renders      |                          |
```

The Redux/route layer that you'd see in a bigger app is collapsed here into a single `useState` and a single function. That is the right call for an app of this size — adding state libraries would be pure ceremony.

---

## 9. OpenWeatherMap API Reference

The app only calls one endpoint:

```
GET https://api.openweathermap.org/data/2.5/weather
    ?q={city}
    &units=metric
    &appid={VITE_APP_ID}
```

**Query parameters used:**

| Param | Example | Notes |
|---|---|---|
| `q` | `Toronto` | City name. Also accepts `"London,GB"` for disambiguation. |
| `units` | `metric` | `metric` = Celsius + m/s. `imperial` = Fahrenheit + mph. `standard` = Kelvin + m/s. |
| `appid` | `abc123…` | The free-tier API key. Required. |

**Relevant response fields used by this app:**

```json
{
  "weather": [{ "icon": "04n", "main": "Clouds", "description": "overcast clouds" }],
  "main":    { "temp": 12.34, "humidity": 64 },
  "wind":    { "speed": 5.1 },
  "name":    "Toronto",
  "cod":     200
}
```

| API field | Used as | Display formula |
|---|---|---|
| `weather[0].icon` | Icon lookup key | `allIcons[code] \|\| clear_icon` |
| `main.temp` | Temperature | `Math.floor(temp) + "°C"` |
| `main.humidity` | Humidity | `humidity + " %"` |
| `wind.speed` | Wind speed | `Math.round(speed * 3.6) + " Km/h"` |
| `name` | Location label | rendered as-is |

The app ignores many other useful fields (`feels_like`, `pressure`, `visibility`, `sunrise`, `sunset`, `weather[0].description`). They are straightforward to add — see "Common Tasks" below.

---

## 10. UI / Visual Design

The visual language is intentionally minimal: one tall gradient card on a soft pastel page.

| Element | Style |
|---|---|
| Page background | `#e2d4ff` (pale purple/lavender) |
| Card background | Diagonal gradient `#2f4680 → #500ae4` (navy → deep violet) |
| Card radius | `10px` |
| Search input | Pill shape (`border-radius: 40px`), light-mint fill (`#ebfffc`), 18px text |
| Search button | Circular icon button, same mint fill |
| Temperature | 80px white, line-height 1 |
| Location | 40px white |
| Humidity / Wind values | 22px white, with 16px caption below |

Typography: **Science Gothic** (variable weight, loaded from Google Fonts) for all text.

The layout strategy is simple:
1. The outer `.app` is a CSS grid filling the viewport.
2. The card centers itself inside the grid via `place-self: center`.
3. The card itself is a column flexbox (`flex-direction: column; align-items: center`) so each piece of content (search bar, big icon, temperature, location, info row) stacks naturally.

There is no breakpoint-based responsive design. On a narrow screen the card simply shrinks within the grid cell. For production you would probably add a `max-width` and a `@media` rule for small phones.

---

## 11. Plain-English Glossary

**API key:** A unique string that identifies you to the OpenWeatherMap service. Treated like a password by the server. In this app it lives in `.env.local` and is injected at build time via `import.meta.env.VITE_APP_ID`.

**Asset import (Vite):** A JavaScript `import` statement that targets a non-JS file (`.png`, `.svg`, `.css`). Vite handles bundling and replaces the imported binding with a URL string at build time.

**Component (React):** A function (or class) that returns JSX. `Weather` is a component. Components are the unit of reuse and rendering in React.

**Controlled vs uncontrolled input:** A *controlled* `<input>` has its value bound to React state — typing fires `onChange` which calls `setState`. An *uncontrolled* input lives in the DOM; React reads its value via a `ref` when needed. This app uses an uncontrolled input via `inputRef`.

**Dev server (Vite):** A local HTTP server that serves your source files transformed on demand. Provides instant startup and HMR.

**ECMAScript module (ESM):** The standard module system (`import` / `export`). Vite, modern browsers, and Node.js all support it natively.

**Fast Refresh:** React's flavor of HMR. Lets you edit a component and see the change in the browser without losing the component's local state. Enabled by `@vitejs/plugin-react`.

**Flat ESLint config:** ESLint's modern config format (`eslint.config.js`) that replaces the older `.eslintrc.*` files. Each rule set is an entry in an exported array.

**Fragment (`<>…</>`):** A React element that has no DOM representation. Used here to group the weather-card subtree under the conditional without adding an extra wrapper `<div>`.

**`fetch`:** The built-in browser API for making HTTP requests. Returns a `Response` that you await again for `.json()` / `.text()` / `.blob()`.

**HMR (Hot Module Replacement):** A dev-time mechanism that swaps changed modules in a running app without a full page reload.

**Hook:** A function whose name starts with `use` that lets functional React components opt into framework features. This app uses `useState`, `useEffect`, and `useRef`.

**`import.meta.env`:** Vite's compile-time replacement for environment variables in the browser bundle. Only variables prefixed with `VITE_` are exposed.

**JSX:** A JavaScript syntax extension that looks like HTML. `<Weather />` compiles down to `React.createElement(Weather)`.

**OpenWeatherMap icon code:** A short string returned in `weather[0].icon` of the API response (e.g., `04n`). The first two digits indicate condition group, the trailing `d` or `n` indicates day or night.

**Ref:** An object `{ current: value }` returned by `useRef`. Useful for holding mutable data that should not trigger re-renders, or for grabbing a reference to a DOM node.

**StrictMode:** A development-only React component that enables extra runtime checks. Intentionally double-mounts effects to surface bugs.

**Vite environment variable prefix (`VITE_`):** Only variables starting with this prefix are exposed to the client bundle. A safety rail to prevent accidental leakage of server-side secrets.

---

## 12. Common Tasks

### Change the default city

Edit the `useEffect` in `Weather.jsx`:

```jsx
useEffect(() => { search("Toronto"); }, [])
//                ^^^^^^^^^ change here
```

### Switch to Fahrenheit

In `search`, change `units=metric` to `units=imperial`, drop the `* 3.6` wind conversion (the API now returns mph), and update the `°C` label in JSX to `°F`.

### Add the "feels like" temperature

The API already returns `main.feels_like`. Pull it into `setWeatherData(...)` and add a new `<p>` or `<div>` in the JSX. Example:

```jsx
setWeatherData({
  // …existing fields…
  feelsLike: Math.floor(data.main.feels_like),
})
```

```jsx
<p className='feels-like'>Feels like {weatherData.feelsLike}°C</p>
```

### Add a loading state

Right now the card simply doesn't render until data arrives. To surface a "Searching..." text:

```jsx
const [loading, setLoading] = useState(false);

const search = async (city) => {
  setLoading(true);
  try { /* …existing… */ }
  finally { setLoading(false); }
}
```

Then in the JSX, render the spinner/text when `loading` is `true`.

### Show a friendlier error

Replace the two `alert(...)` calls with a piece of error state (`useState`) and render it conditionally inside the card. The current behavior interrupts the user with a browser modal — a banner inside the card is less jarring.

### Memoize the icon map

`allIcons` is rebuilt every render. Move it above the component body (it doesn't reference any state) so it's allocated exactly once at module load:

```jsx
const allIcons = { /* … */ };
const Weather = () => { /* … */ }
```

---

## 13. Troubleshooting

**"Invalid API key" / `401` alert.**
Your `VITE_APP_ID` is missing or wrong. OpenWeatherMap keys can take a few minutes (sometimes hours) to activate after sign-up. Double-check `.env.local` and **restart `npm run dev`** — env vars are only read at server start.

**"city not found" / `404` alert.**
The city name was misspelled or doesn't exist in OpenWeatherMap's database. Try a common spelling (e.g. `Sao Paulo`, `New York`) or specify a country code: `"London,GB"`.

**`import.meta.env.VITE_APP_ID` is `undefined`.**
- The env var must be prefixed with `VITE_` (Vite security feature).
- The file must be in the project root, not inside `src/`.
- The file must be named `.env`, `.env.local`, or `.env.development` (or `.production`).
- You must restart the dev server after creating or editing it.

**Port 5500 already in use.**
Either kill the other process, edit `server.port` in `vite.config.js`, or override on the command line:

```bash
npm run dev -- --port 3000
```

**The effect runs twice on mount in development.**
Expected. React 19's `<StrictMode>` intentionally double-invokes effects in dev to surface side-effect bugs. This does not happen in production builds. If two API calls per load is a problem during development specifically, remove `<StrictMode>` from `main.jsx` — but leave it in for the safety it provides.

**Icon shows the wrong image.**
OpenWeatherMap's icon codes are exhaustive; the local `allIcons` table covers the common ones. If a code is missing, the fallback `|| clear_icon` kicks in. To support a new code, add another entry to `allIcons` mapping it to the right PNG.

**CORS error in the console.**
OpenWeatherMap allows browser requests, so CORS errors here usually mean the API URL was malformed (e.g. missing the `appid` parameter) and the server returned a non-JSON response without CORS headers. Inspect the network tab to see the exact request.

**Production build shows a blank page on a subpath (e.g. GitHub Pages).**
By default Vite assumes the app is hosted at the domain root. To deploy under `/<repo-name>/`, set `base: '/<repo-name>/'` in `vite.config.js` before running `npm run build`.

---

Happy hacking.
