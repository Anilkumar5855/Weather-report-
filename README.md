
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WeatherEase Pro</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    color: white;
    background: linear-gradient(135deg, #061F1B, #0B3D35, #102D3A);
    min-height: 100vh;
}

header {
    background: #041D19;
    padding: 20px;
    text-align: center;
    border-bottom: 1px solid #176B59;
}

header h1 {
    color: #5EF2C2;
}

nav {
    margin-top: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-size: 14px;
}

nav a:hover {
    color: #5EF2C2;
}

.hero {
    min-height: 300px;
    padding: 50px 20px;
    background: linear-gradient(135deg, #061F1B, #0B3D35, #102D3A);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h2 {
    font-size: 32px;
    color: #5EF2C2;
    margin-bottom: 12px;
}

.hero p {
    margin-bottom: 25px;
}

.search-box {
    display: flex;
    width: 90%;
    max-width: 500px;
    gap: 10px;
}

.search-box input {
    flex: 1;
    padding: 14px;
    border: none;
    border-radius: 8px;
    outline: none;
    font-size: 16px;
}

button {
    padding: 14px 22px;
    background: #00C9A7;
    color: #04251E;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: #5EF2C2;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: 30px auto;
}

h2.section-title {
    color: #5EF2C2;
    margin-bottom: 20px;
    text-align: center;
}

.weather-card {
    background: linear-gradient(135deg, #105447, #123C43);
    padding: 30px;
    border-radius: 15px;
    text-align: center;
    margin-bottom: 25px;
    border: 1px solid #278C73;
}

.weather-icon {
    font-size: 65px;
    margin: 15px;
}

.temperature {
    font-size: 55px;
    font-weight: bold;
    color: #5EF2C2;
}

.details {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 15px;
}

.detail-card {
    background: #105447;
    padding: 22px;
    border-radius: 12px;
    text-align: center;
    border: 1px solid #278C73;
}

.detail-card h3 {
    color: #5EF2C2;
    margin-bottom: 10px;
}

.detail-card p {
    font-size: 20px;
}

.forecast {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 12px;
}

.forecast-card {
    background: #105447;
    padding: 18px;
    border-radius: 12px;
    text-align: center;
    border: 1px solid #278C73;
}

.forecast-card .icon {
    font-size: 30px;
    margin: 10px;
}

.rain-box {
    background: #105447;
    padding: 25px;
    border-radius: 12px;
    margin-top: 20px;
}

.progress {
    background: #244C46;
    height: 18px;
    border-radius: 20px;
    margin-top: 15px;
    overflow: hidden;
}

.progress-bar {
    background: linear-gradient(90deg, #00C9A7, #5EF2C2);
    height: 100%;
    width: 0%;
    transition: 0.5s;
}

.about {
    background: #041D19;
    padding: 30px;
    text-align: center;
    margin-top: 40px;
}

footer {
    background: #020F0D;
    padding: 20px;
    text-align: center;
    color: #5EF2C2;
}

#message {
    margin-top: 15px;
    color: #FFD580;
}

@media(max-width: 600px) {
    .hero h2 {
        font-size: 25px;
    }

    .search-box {
        flex-direction: column;
    }

    nav a {
        display: inline-block;
        margin: 7px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🌦 WeatherEase Pro</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#today">Today</a>
        <a href="#hourly">Hourly</a>
        <a href="#weekly">7 Days</a>
        <a href="#about">About</a>
    </nav>
</header>

<section class="hero" id="home">
    <h2>Weather Forecast</h2>
    <p>Check live weather updates for any city</p>

    <div class="search-box">
        <input type="text" id="cityInput"
        placeholder="Enter city name">

        <button onclick="searchWeather()">Search</button>
    </div>

    <p id="message"></p>
</section>

<div class="container" id="today">

    <h2 class="section-title">Current Weather</h2>

    <div class="weather-card">
        <h2 id="city">Visakhapatnam</h2>
        <div class="weather-icon" id="weatherIcon">☀️</div>
        <div class="temperature" id="temperature">--°C</div>
        <h3 id="description">Loading weather...</h3>
        <p id="feels">Feels Like: --°C</p>
    </div>

    <div class="details">
        <div class="detail-card">
            <h3>💧 Humidity</h3>
            <p id="humidity">--%</p>
        </div>

        <div class="detail-card">
            <h3>🌬 Wind Speed</h3>
            <p id="wind">-- km/h</p>
        </div>

        <div class="detail-card">
            <h3>🌧 Rain Probability</h3>
            <p id="rainChance">--%</p>
        </div>

        <div class="detail-card">
            <h3>🌧 Rainfall</h3>
            <p id="rainfall">-- mm</p>
        </div>

        <div class="detail-card">
            <h3>🌅 Sunrise</h3>
            <p id="sunrise">--</p>
        </div>

        <div class="detail-card">
            <h3>🌇 Sunset</h3>
            <p id="sunset">--</p>
        </div>
    </div>

    <div class="rain-box">
        <h2>🌧 Rainwater Level Monitor</h2>
        <p>Current rainfall: <span id="rainLevel">0</span> mm</p>

        <div class="progress">
            <div class="progress-bar" id="rainProgress"></div>
        </div>
        <p>Rainfall scale: 0 - 20 mm</p>
    </div>

</div>

<div class="container" id="hourly">
    <h2 class="section-title">Hourly Forecast</h2>
    <div class="forecast" id="hourlyForecast"></div>
</div>

<div class="container" id="weekly">
    <h2 class="section-title">7 Days Weather Forecast</h2>
    <div class="forecast" id="weeklyForecast"></div>
</div>

<section class="about" id="about">
    <h2>About WeatherEase Pro</h2>
    <br>
    <p>
        WeatherEase Pro provides current weather,
        hourly forecasts, weekly forecasts and
        rainfall updates for different cities.
    </p>
</section>

<footer>
    <p>© 2026 WeatherEase Pro | Weather Information Website</p>
</footer>

<script>

function getWeatherInfo(code) {

    const weather = {
        0: ["Clear Sky", "☀️"],
        1: ["Mainly Clear", "🌤"],
        2: ["Partly Cloudy", "⛅"],
        3: ["Cloudy", "☁️"],
        45: ["Foggy", "🌫"],
        48: ["Foggy", "🌫"],
        51: ["Light Drizzle", "🌦"],
        53: ["Drizzle", "🌦"],
        55: ["Heavy Drizzle", "🌧"],
        61: ["Light Rain", "🌧"],
        63: ["Moderate Rain", "🌧"],
        65: ["Heavy Rain", "🌧"],
        71: ["Light Snow", "❄️"],
        73: ["Snow", "❄️"],
        75: ["Heavy Snow", "❄️"],
        80: ["Rain Showers", "🌦"],
        81: ["Heavy Showers", "🌧"],
        82: ["Violent Showers", "⛈"],
        95: ["Thunderstorm", "⛈"]
    };

    return weather[code] || ["Unknown Weather", "🌡️"];
}

async function searchWeather() {

    const cityName = document.getElementById("cityInput").value.trim();

    if (!cityName) {
        document.getElementById("message").innerText =
            "Please enter a city name.";
        return;
    }

    loadWeather(cityName);
}

async function loadWeather(cityName) {

    const message = document.getElementById("message");
    message.innerText = "Loading weather data...";

    try {

        const geoURL =
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityName)}&count=1&language=en&format=json`;

        const geoResponse = await fetch(geoURL);
        const geoData = await geoResponse.json();

        if (!geoData.results || geoData.results.length === 0) {
            message.innerText = "City not found. Try another city.";
            return;
        }

        const place = geoData.results[0];
        const lat = place.latitude;
        const lon = place.longitude;

        const weatherURL =
        `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,wind_speed_10m&hourly=temperature_2m,precipitation_probability,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset&forecast_days=7&timezone=auto`;

        const response = await fetch(weatherURL);
        const data = await response.json();

        const current = data.current;
        const daily = data.daily;

        document.getElementById("city").innerText =
            place.name + (place.country ? ", " + place.country : "");

        const info = getWeatherInfo(current.weather_code);

        document.getElementById("weatherIcon").innerText = info[1];
        document.getElementById("description").innerText = info[0];

        document.getElementById("temperature").innerText =
            Math.round(current.temperature_2m) + "°C";

        document.getElementById("feels").innerText =
            "Feels Like: " + Math.round(current.apparent_temperature) + "°C";

        document.getElementById("humidity").innerText =
            current.relative_humidity_2m + "%";

        document.getElementById("wind").innerText =
            current.wind_speed_10m + " km/h";

        const rain = Number(current.precipitation || 0);

        document.getElementById("rainfall").innerText =
            rain + " mm";

        document.getElementById("rainLevel").innerText = rain;

        document.getElementById("rainProgress").style.width =
            Math.min((rain / 20) * 100, 100) + "%";

        const now = new Date();
        const currentHour = now.getHours();

        const hourIndex = data.hourly.time.findIndex(time =>
            new Date(time).getHours() === currentHour
        );

        const index = hourIndex >= 0 ? hourIndex : 0;

        document.getElementById("rainChance").innerText =
            data.hourly.precipitation_probability[index] + "%";

        document.getElementById("sunrise").innerText =
            new Date(daily.sunrise[0]).toLocaleTimeString([], {
                hour: "2-digit",
                minute: "2-digit"
            });

        document.getElementById("sunset").innerText =
            new Date(daily.sunset[0]).toLocaleTimeString([], {
                hour: "2-digit",
                minute: "2-digit"
            });

        // Hourly forecast

        let hourlyHTML = "";

        for (let i = index; i < Math.min(index + 8, data.hourly.time.length); i++) {

            const hourInfo = getWeatherInfo(data.hourly.weather_code[i]);

            const time = new Date(data.hourly.time[i])
                .toLocaleTimeString([], {
                    hour: "2-digit",
                    minute: "2-digit"
                });

            hourlyHTML += `
                <div class="forecast-card">
                    <h3>${time}</h3>
                    <div class="icon">${hourInfo[1]}</div>
                    <p>${Math.round(data.hourly.temperature_2m[i])}°C</p>
                    <p>Rain: ${data.hourly.precipitation_probability[i]}%</p>
                </div>
            `;
        }

        document.getElementById("hourlyForecast").innerHTML =
            hourlyHTML;

        // 7 days forecast

        let weeklyHTML = "";

        for (let i = 0; i < 7; i++) {

            const dayInfo = getWeatherInfo(daily.weather_code[i]);

            const day = new Date(daily.time[i])
                .toLocaleDateString("en", { weekday: "long" });

            weeklyHTML += `
                <div class="forecast-card">
                    <h3>${day}</h3>
                    <div class="icon">${dayInfo[1]}</div>
                    <p>${dayInfo[0]}</p>
                    <p>Max: ${Math.round(daily.temperature_2m_max[i])}°C</p>
                    <p>Min: ${Math.round(daily.temperature_2m_min[i])}°C</p>
                </div>
            `;
        }

        document.getElementById("weeklyForecast").innerHTML =
            weeklyHTML;

        message.innerText = "Weather updated successfully!";

    } catch (error) {

        message.innerText =
            "Unable to load weather. Please check your internet connection.";

        console.error(error);
    }
}

// Load default city

loadWeather("Visakhapatnam");

// Search using Enter key

document.getElementById("cityInput").addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        searchWeather();
    }
});

</script>

</body>
</html>


