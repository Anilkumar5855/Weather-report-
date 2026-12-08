# Weather-report

<html>
<head>
<title>Weather Dashboard</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#101c3a,#174b78);
    color: white;
    min-height: 100vh;
    padding: 25px;
}

.container {
    max-width: 950px;
    margin: auto;
}

header {
    text-align: center;
    margin-bottom: 30px;
}

header h1 {
    color: #00e5ff;
    font-size: 35px;
}

.search {
    text-align: center;
    margin-bottom: 30px;
}

input {
    padding: 14px;
    width: 65%;
    max-width: 350px;
    border: none;
    border-radius: 10px;
}

button {
    padding: 14px 22px;
    border: none;
    background: #00c9e8;
    color: #102039;
    border-radius: 10px;
    cursor: pointer;
    font-weight: bold;
}

.main-card {
    background: rgba(255,255,255,0.12);
    border-radius: 20px;
    padding: 30px;
    text-align: center;
    margin-bottom: 25px;
}

.weather-icon {
    font-size: 75px;
    margin: 15px;
}

.temperature {
    font-size: 60px;
    color: #00e5ff;
}

.details {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(140px,1fr));
    gap: 15px;
}

.card {
    background: rgba(255,255,255,0.12);
    padding: 22px;
    text-align: center;
    border-radius: 15px;
}

.card h3 {
    margin-bottom: 12px;
    color: #00e5ff;
}

.card p {
    font-size: 20px;
}

h2 {
    margin-bottom: 20px;
}

footer {
    text-align: center;
    margin-top: 35px;
    color: #b9d8ec;
}

</style>
</head>

<body>

<div class="container">

<header>
<h1>🌤 Weather Dashboard</h1>
<p>Check your city's weather report</p>
</header>

<div class="search">
<input type="text" id="city"
placeholder="Enter city name">

<button onclick="getWeather()">Search</button>
</div>

<div class="main-card">

<h2 id="cityName">Visakhapatnam</h2>

<div class="weather-icon" id="icon">☀️</div>

<div class="temperature" id="temp">--°C</div>

<h3 id="condition">Sunny</h3>

<p id="date">Live Weather Report</p>

</div>

<h2>Weather Details</h2>

<div class="details">

<div class="card">
<h3>💧 Humidity</h3>
<p id="humidity">--%</p>
</div>

<div class="card">
<h3>💨 Wind Speed</h3>
<p id="wind">-- m/s</p>
</div>

<div class="card">
<h3>🌡 Feels Like</h3>
<p id="feels">--°C</p>
</div>

<div class="card">
<h3>🌫 Pressure</h3>
<p id="pressure">-- hPa</p>
</div>

</div>

<footer>
<p>© 2026 Weather Dashboard | Created using HTML, CSS & JS</p>
</footer>

</div>

<script>

async function getWeather() {

let city = document.getElementById("city").value.trim();

if (!city) {
alert("Enter city name");
return;
}

let apiKey = "YOUR_API_KEY";

let url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;

try {

let response = await fetch(url);
let data = await response.json();

if (data.cod !== 200) {
alert("City not found!");
return;
}

document.getElementById("cityName").innerText =
data.name + ", " + data.sys.country;

document.getElementById("temp").innerText =
Math.round(data.main.temp) + "°C";

document.getElementById("condition").innerText =
data.weather[0].description;

document.getElementById("humidity").innerText =
data.main.humidity + "%";

document.getElementById("wind").innerText =
data.wind.speed + " m/s";

document.getElementById("feels").innerText =
Math.round(data.main.feels_like) + "°C";

document.getElementById("pressure").innerText =
data.main.pressure + " hPa";

let icons = {
Clear: "☀️",
Clouds: "☁️",
Rain: "🌧️",
Drizzle: "🌦️",
Thunderstorm: "⛈️",
Snow: "❄️",
Mist: "🌫️"
};

document.getElementById("icon").innerText =
icons[data.weather[0].main] || "🌤️";

}
catch(error) {
alert("Unable to load weather data");
}

}

</script>

</body>
</html>
