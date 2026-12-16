
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WeatherEase - Weather Forecast</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #eef4ff;
    color: #263746;
}

header {
    background: #172554;
    color: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.logo {
    font-size: 25px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 18px;
}

.hero {
    min-height: 340px;
    padding: 65px 20px;
    text-align: center;
    color: white;
    background:
      linear-gradient(120deg, rgba(30,64,175,.85), rgba(91,33,182,.75)),
      url("https://images.unsplash.com/photo-1534088568595-a066f410bcda")
      center/cover;
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 12px;
}

.hero p {
    margin-bottom: 25px;
}

.search-box {
    display: flex;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
}

.search-box input {
    padding: 14px;
    width: 260px;
    border: none;
    border-radius: 8px;
    font-size: 16px;
}

.search-box button {
    padding: 14px 22px;
    background: #facc15;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: 35px auto;
}

.section-title {
    text-align: center;
    margin-bottom: 25px;
    color: #172554;
}

.weather-card, .rain-card {
    background: white;
    padding: 25px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0,0,0,.08);
    margin-bottom: 25px;
}

.temperature {
    font-size: 55px;
    color: #2563eb;
    margin: 12px;
}

.weather-icon {
    font-size: 55px;
}

.details-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 15px;
    margin-top: 25px;
}

.detail-card {
    background: #eff6ff;
    padding: 20px;
    border-radius: 12px;
}

.detail-card h3 {
    font-size: 15px;
    margin-bottom: 10px;
    color: #475569;
}

.detail-card p {
    font-size: 22px;
    font-weight: bold;
    color: #1d4ed8;
}

.rain-value {
    font-size: 50px;
    color: #0284c7;
    font-weight: bold;
    margin: 15px 0;
}

.rain-bar {
    background: #dbeafe;
    height: 15px;
    width: 100%;
    max-width: 500px;
    margin: 15px auto;
    border-radius: 20px;
    overflow: hidden;
}

.rain-progress {
    background: #0284c7;
    height: 100%;
    width: 0%;
    border-radius: 20px;
    transition: width .5s;
}

.forecast-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 15px;
}

.forecast-card {
    background: white;
    padding: 18px 10px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 3px 10px rgba(0,0,0,.06);
}

.forecast-card h3 {
    margin-bottom: 10px;
    font-size: 15px;
}

.forecast-card p {
    margin: 7px 0;
}

footer {
    background: #172554;
    color: white;
    text-align: center;
    padding: 22px;
    margin-top: 45px;
}

#message {
    text-align: center;
    margin: 15px;
    color: #b91c1c;
}

@media(max-width:600px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav a {
        margin: 5px;
    }

    .hero h1 {
        font-size: 29px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🌤 WeatherEase</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#weather">Weather</a>
        <a href="#rain">Rain Probability</a>
        <a href="#forecast">Forecast</a>
    </nav>
</header>

<section class="hero" id="home">
    <h1>Weather Forecast Website</h1>
    <p>Check live weather and rain probability for your city.</p>

    <div class="search-box">
        <input type="text" id="cityInput" placeholder="Enter city name">
        <button onclick="searchWeather()">Search</button>
    </div>
</section>

<p id="message"></p>

<main class="container">

    <section id="weather">
        <h2 class="section-title">Current Weather</h2>

        <div class="weather-card">
            <h2 id="cityName">Visakhapatnam</h2>
            <p id="weatherDate"></p>
            <div class="weather-icon" id="weatherIcon">☀️</div>
            <div class="temperature" id="temperature">--°C</div>
            <h3 id="weatherDescription">Loading...</h3>

            <div class="details-grid">
                <div class="detail-card">
                    <h3>Feels Like</h3>
                    <p id="feelsLike">--°C</p>
                </div>

                <div class="detail-card">
                    <h3>Humidity</h3>
                    <p id="humidity">--%</p>
                </div>

                <div class="detail-card">
                    <h3>Wind Speed</h3>
                    <p id="windSpeed">-- km/h</p>
                </div>

                <div class="detail-card">
                    <h3>Visibility</h3>
                    <p id="visibility">-- km</p>
                </div>
            </div>
        </div>
    </section>

    <!-- RAIN PROBABILITY -->
    <section id="rain">
        <h2 class="section-title">🌧 Rain Probability</h2>

        <div class="rain-card">
            <h2 id="rainCity">Rain Chance - Visakhapatnam</h2>

            <div class="rain-value" id="rainValue">--%</div>

            <p id="rainDescription">Loading rain probability...</p>

            <div class="rain-bar">
                <div class="rain-progress" id="rainProgress"></div>
            </div>

            <p>Probability of precipitation in the current hour</p>
        </div>
    </section>

    <section id="forecast">
        <h2 class="section-title">Hourly Forecast</h2>
        <div class="forecast-grid" id="hourlyForecast"></div>

        <br><br>

        <h2 class="section-title">7-Day Weather Forecast</h2>
        <div class="forecast-grid" id="dailyForecast"></div>
    </section>

</main>

<footer>
    <p>© 2026 WeatherEase | Weather Forecast Website</p>
</footer>

<script>

let latitude = 17.6868;
let longitude = 83.2185;
let city = "Visakhapatnam";

function getWeatherInfo(code) {
    if (code === 0) return ["☀️", "Clear Sky"];
    if (code <= 3) return ["🌤️", "Partly Cloudy"];
    if (code <= 48) return ["🌫️", "Fog"];
    if (code <= 67) return ["🌧️", "Rain"];
    if (code <= 77) return ["❄️", "Snow"];
    if (code <= 82) return ["🌦️", "Rain Showers"];
    if (code <= 86) return ["🌨️", "Snow Showers"];
    if (code >= 95) return ["⛈️", "Thunderstorm"];
    return ["🌥️", "Cloudy"];
}

async function searchWeather() {
    const cityInput = document.getElementById("cityInput").value.trim();

    if (!cityInput) {
        document.getElementById("message").innerText =
            "Please enter a city name.";
        return;
    }

    try {
        document.getElementById("message").innerText = "Searching...";

        const response = await fetch(
            `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityInput)}&count=1&language=en&format=json`
        );

        if (!response.ok) throw new Error("City search failed.");

        const data = await response.json();

        if (!data.results || data.results.length === 0) {
            throw new Error("City not found. Please try another city.");
        }

        const result = data.results[0];

        latitude = result.latitude;
        longitude = result.longitude;
        city = result.name;

        await getWeather();

    } catch (error) {
        document.getElementById("message").innerText = error.message;
    }
}

async function getWeather() {
    try {
        document.getElementById("message").innerText =
            "Loading weather information...";

        const weatherURL =
            `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m,visibility&hourly=temperature_2m,weather_code,precipitation_probability&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise&forecast_days=7&timezone=auto`;

        const response = await fetch(weatherURL);

        if (!response.ok) {
            throw new Error("Unable to load weather information.");
        }

        const data = await response.json();

        showCurrentWeather(data);
        showRainProbability(data);
        showHourlyForecast(data);
        showDailyForecast(data);

        document.getElementById("message").innerText = "";

    } catch (error) {
        document.getElementById("message").innerText = error.message;
    }
}

function showCurrentWeather(data) {
    const current = data.current;
    const info = getWeatherInfo(current.weather_code);

    document.getElementById("cityName").innerText = city;
    document.getElementById("weatherDate").innerText =
        new Date(current.time).toLocaleString();

    document.getElementById("weatherIcon").innerText = info[0];
    document.getElementById("temperature").innerText =
        Math.round(current.temperature_2m) + "°C";

    document.getElementById("weatherDescription").innerText = info[1];
    document.getElementById("feelsLike").innerText =
        Math.round(current.apparent_temperature) + "°C";

    document.getElementById("humidity").innerText =
        current.relative_humidity_2m + "%";

    document.getElementById("windSpeed").innerText =
        current.wind_speed_10m + " km/h";

    document.getElementById("visibility").innerText =
        (current.visibility / 1000).toFixed(1) + " km";
}

function showRainProbability(data) {
    const times = data.hourly.time;
    const probabilities = data.hourly.precipitation_probability;

    const currentTime = new Date(data.current.time).getTime();

    let index = times.findIndex(time =>
        new Date(time).getTime() >= currentTime
    );

    if (index === -1) index = 0;

    const probability = probabilities[index];

    document.getElementById("rainCity").innerText =
        "Rain Chance - " + city;

    if (probability == null) {
        document.getElementById("rainValue").innerText = "--%";
        document.getElementById("rainDescription").innerText =
            "Rain probability is unavailable.";
        document.getElementById("rainProgress").style.width = "0%";
        return;
    }

    document.getElementById("rainValue").innerText =
        probability + "%";

    document.getElementById("rainProgress").style.width =
        probability + "%";

    let description;

    if (probability <= 20) {
        description = "Very low chance of rain.";
    } else if (probability <= 50) {
        description = "Moderate chance of rain.";
    } else if (probability <= 80) {
        description = "High chance of rain. Carry an umbrella.";
    } else {
        description = "Very high chance of rain. Be prepared!";
    }

    document.getElementById("rainDescription").innerText =
        description;
}

function showHourlyForecast(data) {
    const container = document.getElementById("hourlyForecast");
    container.innerHTML = "";

    const times = data.hourly.time;
    const now = new Date(data.current.time).getTime();

    let startIndex = times.findIndex(time =>
        new Date(time).getTime() >= now
    );

    if (startIndex === -1) startIndex = 0;

    for (let i = startIndex; i < startIndex + 6 && i < times.length; i++) {
        const info = getWeatherInfo(data.hourly.weather_code[i]);

        const rain = data.hourly.precipitation_probability[i];

        const card = document.createElement("div");
        card.className = "forecast-card";

        const timeLabel = new Date(times[i]).toLocaleTimeString([], {
            hour: "2-digit",
            minute: "2-digit"
        });

        const rainLabel = rain == null ? "N/A" : rain + "%";

        card.innerHTML = `
            <h3>${timeLabel}</h3>
            <p style="font-size:30px">${info[0]}</p>
            <p>${Math.round(data.hourly.temperature_2m[i])}°C</p>
            <p>${info[1]}</p>
            <p>🌧 Rain: ${rainLabel}</p>
        `;

        container.appendChild(card);
    }
}

function showDailyForecast(data) {
    const container = document.getElementById("dailyForecast");
    container.innerHTML = "";

    for (let i = 0; i < data.daily.time.length; i++) {
        const info = getWeatherInfo(data.daily.weather_code[i]);

        const card = document.createElement("div");
        card.className = "forecast-card";

        card.innerHTML = `
            <h3>${new Date(data.daily.time[i] + "T00:00:00")
                .toLocaleDateString("en-US", { weekday: "short" })}</h3>
            <p style="font-size:30px">${info[0]}</p>
            <p>${info[1]}</p>
            <p>Max: ${Math.round(data.daily.temperature_2m_max[i])}°C</p>
            <p>Min: ${Math.round(data.daily.temperature_2m_min[i])}°C</p>
        `;

        container.appendChild(card);
    }
}

document.getElementById("cityInput").addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        searchWeather();
    }
});

// Load default city
getWeather();

</script>

</body>
</html>

    if (index === -1) index = 0;

    const probability = probabilities[index];

    document.getElementById("rainCity").innerText =
        "Rain Chance - " + city;

    if (probability == null) {
        document.getElementById("rainValue").innerText = "--%";
        document.getElementById("rainDescription").innerText =
            "Rain probability is unavailable.";
        document.getElementById("rainProgress").style.width = "0%";
        return;
    }

    document.getElementById("rainValue").innerText =
        probability + "%";

    document.getElementById("rainProgress").style.width =
        probability + "%";

    let description;

    if (probability <= 20) {
        description = "Very low chance of rain.";
    } else if (probability <= 50) {
        description = "Moderate chance of rain.";
    } else if (probability <= 80) {
        description = "High chance of rain. Carry an umbrella.";
    } else {
        description = "Very high chance of rain. Be prepared!";
    }

    document.getElementById("rainDescription").innerText =
        description;
}

function showHourlyForecast(data) {
    const container = document.getElementById("hourlyForecast");
    container.innerHTML = "";

    const times = data.hourly.time;
    const now = new Date(data.current.time).getTime();

    let startIndex = times.findIndex(time =>
        new Date(time).getTime() >= now
    );

    if (startIndex === -1) startIndex = 0;

    for (let i = startIndex; i < startIndex + 6 && i < times.length; i++) {
        const info = getWeatherInfo(data.hourly.weather_code[i]);

        const rain = data.hourly.precipitation_probability[i];

        const card = document.createElement("div");
        card.className = "forecast-card";

        const timeLabel = new Date(times[i]).toLocaleTimeString([], {
            hour: "2-digit",
            minute: "2-digit"
        });

        const rainLabel = rain == null ? "N/A" : rain + "%";

        card.innerHTML = `
            <h3>${timeLabel}</h3>
            <p style="font-size:30px">${info[0]}</p>
            <p>${Math.round(data.hourly.temperature_2m[i])}°C</p>
            <p>${info[1]}</p>
            <p>🌧 Rain: ${rainLabel}</p>
        `;

        container.appendChild(card);
    }
}

function showDailyForecast(data) {
    const container = document.getElementById("dailyForecast");
    container.innerHTML = "";

    for (let i = 0; i < data.daily.time.length; i++) {
        const info = getWeatherInfo(data.daily.weather_code[i]);

        const card = document.createElement("div");
        card.className = "forecast-card";

        card.innerHTML = `
            <h3>${new Date(data.daily.time[i] + "T00:00:00")
                .toLocaleDateString("en-US", { weekday: "short" })}</h3>
            <p style="font-size:30px">${info[0]}</p>
            <p>${info[1]}</p>
            <p>Max: ${Math.round(data.daily.temperature_2m_max[i])}°C</p>
            <p>Min: ${Math.round(data.daily.temperature_2m_min[i])}°C</p>
        `;

        container.appendChild(card);
    }
}

document.getElementById("cityInput").addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        searchWeather();
    }
});

// Load default city
getWeather();

</script>

</body>
</html>
