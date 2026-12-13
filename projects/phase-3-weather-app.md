# 🌦️ Mini-Project 3: Weather App (Async/Await & Fetch API)

> **When to build this:** Right after **Phase 4 (Day 22)**  
> **Time estimate:** 45–60 minutes  
> **Runtime:** Node.js v20+ (`node weather-app.js`) or Browser

---

## 🎯 What You Will Build
An asynchronous **Weather Dashboard CLI** that fetches live weather data from the free **Open-Meteo API** (no API key required!), handles network timeouts and HTTP errors gracefully with `try`/`catch`, falls back to local mock data if you are offline, and fetches multiple cities concurrently using `Promise.allSettled()`.

### Prerequisites (Phase 4 Concepts)
- Event Loop & non-blocking I/O (Day 18)
- Promises & `Promise.allSettled()` (Day 19)
- `async` / `await` (Day 20)
- `fetch()` API, `response.ok`, and `AbortSignal.timeout()` (Day 21)

---

## 🪜 Step-by-Step Milestones

### Milestone 1: City Coordinates & Offline Mock Fallback
Create a lookup object `CITIES` mapping city names (e.g., `"london"`, `"tokyo"`, `"new york"`) to `{ name, lat, lon }`, plus a `MOCK_WEATHER` fallback object so your app still works if the network is unavailable.

### Milestone 2: `fetchCityWeather(cityKey)` with `async`/`await`
Write an `async` function that:
1. Looks up the city coordinates (throwing a clear error if the city isn't supported).
2. Calls `fetch()` against Open-Meteo:
   `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,wind_speed_10m`
3. Uses `AbortSignal.timeout(5000)` so requests don't hang forever.
4. Checks `if (!response.ok)` and throws an `Error`.
5. Catches network errors and returns the mock fallback marked with `source: "mock-fallback"`.

### Milestone 3: Concurrent Multi-City Fetch
Write `loadDashboard(cityKeys)` using `Promise.allSettled()` to fetch weather for multiple cities in parallel without one failure crashing the entire dashboard.

### Milestone 4: Formatted Output
Display each city's temperature (`°C`), wind speed (`km/h`), and whether the data came from `"live-api"` or `"mock-fallback"`.

---

## 🖥️ Expected Output

```text
=== Phase 3: Async Weather App ===
Fetching weather for 4 cities concurrently...

[LIVE] London: 14.2°C | Wind: 18.5 km/h
[LIVE] Tokyo: 21.6°C | Wind: 9.4 km/h
[LIVE] New York: 17.8°C | Wind: 12.1 km/h
[ERROR] atlantis: City "atlantis" not found in directory.
```
*(If offline, `[LIVE]` automatically switches to `[MOCK]` so you can still test the full async flow!)*

---

## 🚀 Starter Code

Create a file named `weather-app.js`:

```javascript
// weather-app.js — Phase 3 Mini-Project (Node.js 20+)

const CITIES = {
  london: { name: "London", lat: 51.5072, lon: -0.1276 },
  tokyo: { name: "Tokyo", lat: 35.6762, lon: 139.6503 },
  "new york": { name: "New York", lat: 40.7128, lon: -74.006 },
};

const MOCK_WEATHER = {
  london: { temperature: 14.0, windSpeed: 16.2 },
  tokyo: { temperature: 22.1, windSpeed: 10.5 },
  "new york": { temperature: 18.4, windSpeed: 14.0 },
};

async function fetchCityWeather(cityKey) {
  const key = cityKey.toLowerCase().trim();
  const city = CITIES[key];

  if (!city) {
    throw new Error(`City "${cityKey}" not found in directory.`);
  }

  // TODO Milestone 2:
  // 1. Build Open-Meteo URL using city.lat and city.lon
  // 2. fetch(url, { signal: AbortSignal.timeout(5000) })
  // 3. Validate response.ok and parse JSON
  // 4. Return { city: city.name, temperature, windSpeed, source: "live-api" }
  // 5. In catch(), fall back to MOCK_WEATHER[key] with source: "mock-fallback"
}

async function loadDashboard(cityKeys) {
  // TODO Milestone 3: Use Promise.allSettled() to fetch all cities concurrently
  // and print formatted results.
}

console.log("=== Phase 3: Async Weather App ===");
loadDashboard(["london", "tokyo", "new york", "atlantis"]);
```

Run it with:
```bash
node weather-app.js
```

---

## ✅ Complete Solution

<details>
<summary>Click to reveal the complete solution (try building it yourself first!)</summary>

```javascript
// weather-app.js — Phase 3 Mini-Project (Complete Solution)

const CITIES = {
  london: { name: "London", lat: 51.5072, lon: -0.1276 },
  tokyo: { name: "Tokyo", lat: 35.6762, lon: 139.6503 },
  "new york": { name: "New York", lat: 40.7128, lon: -74.006 },
};

const MOCK_WEATHER = {
  london: { temperature: 14.0, windSpeed: 16.2 },
  tokyo: { temperature: 22.1, windSpeed: 10.5 },
  "new york": { temperature: 18.4, windSpeed: 14.0 },
};

async function fetchCityWeather(cityKey) {
  const key = cityKey.toLowerCase().trim();
  const city = CITIES[key];

  if (!city) {
    throw new Error(`City "${cityKey}" not found in directory.`);
  }

  const url = `https://api.open-meteo.com/v1/forecast?latitude=${city.lat}&longitude=${city.lon}&current=temperature_2m,wind_speed_10m`;

  try {
    const response = await fetch(url, {
      signal: AbortSignal.timeout(5000),
    });

    if (!response.ok) {
      throw new Error(`HTTP ${response.status} while fetching ${city.name}`);
    }

    const data = await response.json();
    const { temperature_2m, wind_speed_10m } = data.current;

    return {
      city: city.name,
      temperature: temperature_2m,
      windSpeed: wind_speed_10m,
      source: "live-api",
    };
  } catch (error) {
    const fallback = MOCK_WEATHER[key];
    return {
      city: city.name,
      temperature: fallback.temperature,
      windSpeed: fallback.windSpeed,
      source: "mock-fallback",
      note: error.message,
    };
  }
}

async function loadDashboard(cityKeys) {
  console.log(`Fetching weather for ${cityKeys.length} cities concurrently...\n`);

  const results = await Promise.allSettled(
    cityKeys.map((city) => fetchCityWeather(city))
  );

  results.forEach((result, index) => {
    if (result.status === "fulfilled") {
      const { city, temperature, windSpeed, source } = result.value;
      const badge = source === "live-api" ? "[LIVE]" : "[MOCK]";
      console.log(`${badge} ${city}: ${temperature}°C | Wind: ${windSpeed} km/h`);
    } else {
      console.log(`[ERROR] ${cityKeys[index]}: ${result.reason.message}`);
    }
  });
}

console.log("=== Phase 3: Async Weather App ===");
loadDashboard(["london", "tokyo", "new york", "atlantis"]);
```

</details>

---

[⬅️ Previous Project: Student Management System](phase-2-student-management-system.md) | [Next Project: Interactive To-Do App ➡️](phase-4-interactive-todo-app.md)
