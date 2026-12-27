# 🌍 Chica del Clima - Air quality dashboard

Hackathon prototype that estimates air risk for vulnerable groups by zone. It uses live weather and **simulated NO2**, inspired by NASA's TEMPO mission. Built in a team of 4 for the NASA Space Apps Challenge 2025.

> [!IMPORTANT]
> The NO2, the 24-hour forecast and the 7-day trend are simulated, and the PM2.5 is a fixed value. Do not use them for health decisions.

## Where the data comes from

| Data | Source |
|---|---|
| Temperature and wind | Open-Meteo, live |
| Humidity | Open-Meteo, forecast for 00:00 UTC of the current day |
| PM2.5 | Fixed value (15.5): the code calls version 2 of the OpenAQ API, which has been retired |
| NO2, AQI and risk level | Simulated by zone type, hour and weather (`main.py`) |

## 🚀 Features
- **Air quality estimate:** simulated NO2 and the AQI calculated from it
- **Weather Integration:** Temperature, wind speed, and humidity metrics
- **Vulnerability Analysis:** Identification of at-risk groups and risk level assessment
- **Personalized Recommendations:** Action guidelines based on pollution levels
- **Interactive Visualizations:** Simulated trend and 24-hour forecast
- **Risk Mapping:** Visual representation of high-risk zones

## 🛠 Technologies Used
- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** FastAPI, Python 3.10
- **Data Sources:** 
  - OpenAQ API v2 (PM2.5; retired, needs a move to v3)
  - Open-Meteo API (Weather data)

## 📋 Prerequisites
- **Python 3.10 or 3.11** (recommended)
- **pip** (Python package manager)

## 🗂 Project Structure
2025_NASA_Space_Apps_Challenge/

├── main.py

├── requirements.txt

├── .gitignore

├── README.md

└── static

    ├── index.html
    
    ├── css
    
    │   └── styles.css
    
    └── js
    
        └── script.js



## ⚡ Quick Start

```bash
# Clone the repository
git clone https://github.com/LimitCodev/2025_NASA_Space_Apps_Challenge.git
cd 2025_NASA_Space_Apps_Challenge

# Install dependencies
python -m pip install -r requirements.txt

# Launch the application
python main.py

# Access the dashboard
# Open http://localhost:8000 in your browser
