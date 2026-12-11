
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WeatherEase</title>
</head>

<body style="margin:0; padding:0; font-family:Arial,sans-serif; background:#f2f8fc; color:#263746;">

    <!-- Navbar -->
    <header style="background:white; padding:15px 8%; display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap;">

        <h2 style="color:#1685cf; margin:0;">☀ WeatherEase</h2>

        <nav>
            <ul style="display:flex; gap:25px; list-style:none; margin:10px 0; padding:0; flex-wrap:wrap;">
                <li><a href="#home" style="text-decoration:none; color:#263746;">Home</a></li>
                <li><a href="#today" style="text-decoration:none; color:#263746;">Today</a></li>
                <li><a href="#forecast" style="text-decoration:none; color:#263746;">7 Days</a></li>
                <li><a href="#about" style="text-decoration:none; color:#263746;">About</a></li>
                <li><a href="#contact" style="text-decoration:none; color:#263746;">Contact</a></li>
            </ul>
        </nav>

    </header>

    <!-- Hero Section -->
    <section id="home" style="min-height:320px; padding:40px 20px; background:linear-gradient(rgba(0,40,80,0.5),rgba(0,40,80,0.5)),url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee') center/cover; display:flex; flex-direction:column; justify-content:center; align-items:center; text-align:center; color:white;">

        <h1 style="font-size:38px; margin-bottom:10px;"><center>ANIL KUMAR</center>
        Know the Weather, Plan Better</h1>

        <p style="font-size:18px;">Get accurate weather updates for your location.</p>

        <div style="display:flex; gap:10px; margin-top:20px; width:100%; max-width:450px;">
            <input type="text" placeholder="Enter city name..." style="flex:1; min-width:0; padding:14px; border:none; border-radius:6px;">
            <button style="padding:14px 22px; background:#1685cf; color:white; border:none; border-radius:6px; cursor:pointer;">Search</button>
        </div>

    </section>

    <!-- Current Weather -->
    <section id="today" style="padding:40px 8%;">

        <h2 style="margin-bottom:20px;">Current Weather</h2>

        <div style="background:white; padding:30px; border-radius:15px; box-shadow:0 5px 20px rgba(0,0,0,0.08);">

            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap;">

                <div>
                    <h3 style="margin:5px 0;">Visakhapatnam</h3>
                    <p>Partly Cloudy</p>
                    <h1 style="font-size:55px; color:#1685cf; margin:10px 0;">28°C</h1>
                    <p>Feels like 30°C</p>
                </div>

                <div style="font-size:90px;">🌤️</div>

            </div>

            <hr style="border:0; border-top:1px solid #ddd;">

            <div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(120px,1fr)); gap:20px; text-align:center;">

                <div>
                    <h3>💧 78%</h3>
                    <p>Humidity</p>
                </div>

                <div>
                    <h3>🌬️ 12 km/h</h3>
                    <p>Wind Speed</p>
                </div>

                <div>
                    <h3>👁️ 10 km</h3>
                    <p>Visibility</p>
                </div>

                <div>
                    <h3>🌅 6:00 AM</h3>
                    <p>Sunrise</p>
                </div>

            </div>
        </div>
    </section>

    <!-- Hourly Forecast -->
    <section style="padding:20px 8%;">

        <h2>Hourly Forecast</h2>

        <div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(110px,1fr)); gap:15px;">

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>9 AM</p>
                <h2>☀️</h2>
                <h3>27°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>12 PM</p>
                <h2>🌤️</h2>
                <h3>30°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>3 PM</p>
                <h2>⛅</h2>
                <h3>29°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>6 PM</p>
                <h2>🌧️</h2>
                <h3>26°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>9 PM</p>
                <h2>🌙</h2>
                <h3>24°C</h3>
            </div>

        </div>
    </section>

    <!-- 7 Days Forecast -->
    <section id="forecast" style="padding:40px 8%;">

        <h2>7 Days Forecast</h2>

        <div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(100px,1fr)); gap:15px;">

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Monday</p><h2>☀️</h2><h3>30°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Tuesday</p><h2>🌤️</h2><h3>29°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Wednesday</p><h2>🌧️</h2><h3>27°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Thursday</p><h2>⛅</h2><h3>28°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Friday</p><h2>☀️</h2><h3>31°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Saturday</p><h2>🌤️</h2><h3>29°C</h3>
            </div>

            <div style="background:white; padding:20px; text-align:center; border-radius:12px;">
                <p>Sunday</p><h2>🌧️</h2><h3>26°C</h3>
            </div>

        </div>
    </section>

    <!-- About -->
    <section id="about" style="padding:35px 8%; text-align:center; background:skyblue ;">
        <h2>About WeatherEase</h2>
        <p>WeatherEase helps you check weather conditions and plan your day easily.</p>
    </section>

    <!-- Footer -->
    <footer id="contact" style="background:#153b5b; color:white; text-align:center; padding:30px 15px;">

        <h2>☀ WeatherEase</h2>
        <p>Know the Weather, Plan Better.</p>
        <p>Contact: info@weatherease.com</p>
        <p>© 2026 WeatherEase. All Rights Reserved.</p>

    </footer>

</body>
</html>
