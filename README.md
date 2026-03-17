# pro2
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SkyFetch Weather Dashboard</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, #4facfe, #00f2fe);
      text-align: center;
      padding: 20px;
      color: #333;
    }

    h1 {
      color: white;
    }

    .container {
      background: white;
      padding: 20px;
      border-radius: 10px;
      max-width: 400px;
      margin: auto;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    input {
      padding: 10px;
      width: 70%;
      margin-right: 5px;
    }

    button {
      padding: 10px;
      cursor: pointer;
      background: #007BFF;
      color: white;
      border: none;
      border-radius: 5px;
    }

    button:hover {
      background: #0056b3;
    }

    #loading {
      display: none;
      color: #007BFF;
      margin-top: 10px;
    }

    #error {
      color: red;
      margin-top: 10px;
    }

    #weather {
      margin-top: 20px;
    }

    img {
      width: 80px;
    }
  </style>
</head>

<body>

  <h1>SkyFetch Weather Dashboard</h1>

  <div class="container">
    <input type="text" id="cityInput" placeholder="Enter city name">
    <button onclick="getWeather()">Search</button>

    <div id="loading">Loading...</div>
    <div id="error"></div>

    <div id="weather">
      <h2 id="cityName"></h2>
      <p id="temperature"></p>
      <p id="description"></p>
      <img id="icon" src="" alt="">
    </div>
  </div>

  <script>
    const apiKey = "YOUR_OPENWEATHER_API_KEY"; // Replace this

    async function getWeather() {
      const city = document.getElementById("cityInput").value.trim();
      const errorDiv = document.getElementById("error");
      const loadingDiv = document.getElementById("loading");

      // Clear previous messages
      errorDiv.textContent = "";

      // Validation
      if (city === "") {
        errorDiv.textContent = "Please enter a city name.";
        return;
      }

      loadingDiv.style.display = "block";

      try {
        const response = await fetch(
          `https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${apiKey}`
        );

        if (!response.ok) {
          throw new Error("City not found");
        }

        const data = await response.json();

        displayWeather(data);

      } catch (error) {
        errorDiv.textContent = error.message;
        clearWeather();
      } finally {
        loadingDiv.style.display = "none";
      }
    }

    function displayWeather(data) {
      document.getElementById("cityName").textContent =
        `${data.name}, ${data.sys.country}`;

      document.getElementById("temperature").textContent =
        `Temperature: ${data.main.temp}°C`;

      document.getElementById("description").textContent =
        `Weather: ${data.weather[0].description}`;

      document.getElementById("icon").src =
        `https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png`;
    }

    function clearWeather() {
      document.getElementById("cityName").textContent = "";
      document.getElementById("temperature").textContent = "";
      document.getElementById("description").textContent = "";
      document.getElementById("icon").src = "";
    }
  </script>

</body>
</html>