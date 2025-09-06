# 🌦️ Real-Time Weather and Air Quality Dashboard

## 📖 Description

This project is a real-time **weather and air quality monitoring dashboard** built using **Microsoft Power BI** and **WeatherAPI**. It dynamically visualizes environmental data such as **temperature, humidity, wind speed, UV index, and Air Quality Index (AQI)** metrics for a curated list of six cities, enabling users to monitor current conditions interactively.

---

## ✨ Features

- 🌍 Live weather data from WeatherAPI for **6 selected cities**  
- 🌫️ Real-time Air Quality Index (AQI) readings with pollutant breakdowns:  
  `pm2_5`, `pm10`, `co`, `no2`, `so2`, `o3`  
- 📊 Interactive visuals including **cards, gauges, and charts**  
- 🏙️ City selection limited to **6 predefined cities** via slicers  
- 🎨 Color-coded AQI health alerts based on pollutant levels  
- ⚡ Custom **DAX measures** for pollutant classification and health recommendations  
- 🗺️ **Map visualization** for geographic context of the selected cities  

---

## 🛠️ Tech Stack

- **Power BI Desktop**  
- **WeatherAPI** (REST JSON API)  
- **DAX (Data Analysis Expressions)**  
- **Power Query / M Language**  
- **Power BI Service** (for deployment and scheduled refresh)  

---

## ⚡ Installation Instructions

1. Clone or download this repository, or open the `.pbix` file in Power BI Desktop.  
2. Sign up for a free WeatherAPI account at [https://www.weatherapi.com](https://www.weatherapi.com).  
3. Generate your **API key** from the WeatherAPI dashboard.  
4. Construct the API URLs for each of the six cities using the format:  

https://api.weatherapi.com/v1/current.json?key=YOUR_API_KEY&q=CITY_NAME&aqi=yes

- Replace `YOUR_API_KEY` with your WeatherAPI key.  
- Replace `CITY_NAME` with the name of one of your six predefined cities.  

5. In **Power BI Desktop**, open **Power Query Editor** and update the API URLs with your key and chosen cities.  
6. Load the data and explore the dashboard.  
7. (Optional) Publish to **Power BI Service** for scheduled automatic refresh.  

---

## 📌 Use Cases

- 📈 Environmental monitoring for city-level air quality  
- 🌍 Data visualization projects in **data science & analytics**  
- 🏫 Academic demonstrations of **real-time API integration with Power BI**  

---