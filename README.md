# Weather-report-

<html>
<head>
    <title>Weather Report</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: linear-gradient(135deg, #2193b0, #6dd5ed);
            padding: 30px;
            color: white;
        }

        .container {
            background: rgba(255,255,255,0.2);
            padding: 30px;
            border-radius: 20px;
            max-width: 400px;
            margin: auto;
        }

        h1 {
            font-size: 30px;
        }

        input {
            padding: 12px;
            width: 65%;
            border: none;
            border-radius: 8px;
        }

        button {
            padding: 12px;
            background: #ff9800;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        .weather {
            margin-top: 25px;
        }

        #icon {
            font-size: 65px;
        }

        #temp {
            font-size: 45px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>🌤️ Weather Report</h1>

    <input type="text" id="city"
           placeholder="Enter city name">

    <button onclick="getWeather()">Search</button>

    <div class="weather">
        <h2 id="cityName">City Name</h2>

        <div id="icon">🌤️</div>

        <h2 id="temp">-- °C</h2>

        <h3 id="description">Weather Condition</h3>

        <p id="humidity">Humidity: --</p>

        <p id="wind">Wind Speed: --</p>
    </div>

</div>

<script>

async function getWeather() {

    let city = document.getElementById("city").value;

    if (city === "") {
        alert("Please enter city name");
        return;
    }

    // Replace with your free OpenWeatherMap API key
    const apiKey = "YOUR_API_KEY";

    const url =
    `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;

    try {
        let response = await fetch(url);
        let data = await response.json();

        if (data.cod !== 200) {
            alert("City not found!");
            return;
        }

        document.getElementById("cityName").innerText =
            data.name;

        document.getElementById("temp").innerText =
            data.main.temp + " °C";

        document.getElementById("description").innerText =
            data.weather[0].description;

        document.getElementById("humidity").innerText =
            "Humidity: " + data.main.humidity + "%";

        document.getElementById("wind").innerText =
            "Wind Speed: " + data.wind.speed + " m/s";

        let condition = data.weather[0].main;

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
            icons[condition] || "🌤️";

    } catch (error) {
        alert("Unable to get weather data!");
    }
}

</script>

</body>
</html>
