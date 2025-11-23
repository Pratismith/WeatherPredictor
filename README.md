# AJAX Weather App

A small, beginner-friendly single-file **AJAX Weather App** that uses the free **Open‑Meteo** APIs (no API key required) to convert a typed city name into latitude/longitude and then fetch the current weather. Ideal for learning AJAX, `fetch()`, and DOM updates.

---

## Demo

Open the `index.html` file in your browser, type a city (e.g. `Mumbai`, `London`, `New York`) and click **Get Weather**. The page will show the current temperature, weather condition and wind information — all without reloading the page.

> This project is intentionally implemented as a single `index.html` file so beginners can copy-paste and run immediately.

---

## Features

* Geocoding (city name → latitude/longitude) using Open‑Meteo geocoding API
* Current weather retrieval using Open‑Meteo forecast API (`current_weather=true`)
* No API keys required
* Clean, minimal UI and clear error messages
* Keyboard support (press Enter to search)

---

## Files

* `index.html` — The entire app (HTML, CSS, JS) in one file. Copy this file to any folder and open it in the browser.

---

## How it works (short)

1. User enters a city name.
2. App calls `https://geocoding-api.open-meteo.com/v1/search?name={city}` to get coordinates.
3. From the first geocoding result, the app calls `https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current_weather=true&timezone=auto`.
4. App reads `current_weather` and displays temperature (°C), weather code (with a short description), wind speed and direction.

---

## Usage / Running locally

1. Create a folder on your computer.
2. Save the single-file app as `index.html` inside the folder.
3. Open `index.html` in any modern browser (Chrome, Firefox, Edge).
4. Type a city name and click **Get Weather** or press Enter.

*No server or build tools required.*

---

## Example code snippets

**Geocoding request (used in the app):**

```js
const geoUrl = 'https://geocoding-api.open-meteo.com/v1/search?name=' + encodeURIComponent(city) + '&count=1&language=en&format=json';
const geoResp = await fetch(geoUrl);
const geoData = await geoResp.json();
// geoData.results[0] contains place info including latitude & longitude
```

**Weather request (used in the app):**

```js
const weatherUrl = `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true&timezone=auto`;
const weatherResp = await fetch(weatherUrl);
const weatherJson = await weatherResp.json();
// weatherJson.current_weather contains temperature, windspeed, weathercode, etc.
```

---


---

## Contributing

This project is intentionally small and beginner-friendly. Feel free to open issues or submit pull requests if you:

* Fix bugs
* Improve styling or accessibility
* Add features from the improvement list

---

## License

This project is licensed under the MIT License. See `LICENSE` in this repository (or include the following text):

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```





