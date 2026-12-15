# Mini Web Projects

Small frontend projects in plain HTML, CSS and JavaScript, without frameworks. The repository currently holds one project.

## Projects

| Folder | Project | What it does |
| :--- | :--- | :--- |
| `1_weather/WeatherApp-main/` | Weather app | Search a city and see its current temperature (in Celsius), humidity and wind speed, with an icon for the weather condition. Data comes from the OpenWeather current-weather API through `fetch()`. Shows a message when the city is not found or the request fails. Search runs from the button or the Enter key. |

## Run

The weather app needs a free OpenWeather API key (https://openweathermap.org/api) and internet access.

1. In `1_weather/WeatherApp-main/`, copy `config.example.js` to `config.js`.
2. Edit `config.js` and set `OPENWEATHER_API_KEY` to your key.
3. Open `index.html` in a browser.

`config.js` is git-ignored, so your key is not committed. If it is missing, the app shows a message asking you to create it. Wind speed is shown in m/s (the API is called with metric units).

### About the API key

There is no build step, so the key is loaded by browser code. On a deployed site, anyone who visits can still see it (dev tools, network tab). Keeping it out of git only keeps it out of the repository. Hiding it completely would need a small server-side proxy that holds the key and forwards requests; this project does not include one.

## Author

Wajdi, [@wajdi0mk](https://github.com/wajdi0mk)
