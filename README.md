# 🏃 Weather-Based Fitness Planner

A data analytics and visualization project that combines historical weather analysis with a real-time weather forecasting system to recommend the best fitness activities based on environmental conditions.

The project uses Python, SQL, Pandas, NumPy, Matplotlib, Seaborn, SQLite, Streamlit, and Open-Meteo API to analyze climate data, calculate a custom **Fitness Comfort Index (FCI)**, and provide intelligent workout recommendations.

---

# 📌 Project Overview

This project analyzes historical weather data from Delhi, performs data cleaning using SQL, explores weather trends through visualizations, and predicts workout comfort using a custom Fitness Comfort Index (FCI).

The application also fetches **live weather data** for any city using the Open-Meteo API and recommends suitable outdoor or indoor fitness activities.

---

# 🚀 Features

- Historical weather data analysis
- SQL-based data cleaning and aggregation
- Exploratory Data Analysis (EDA)
- Weather trend visualization
- Correlation analysis
- Seasonal temperature analysis
- Custom Fitness Comfort Index (FCI)
- Workout recommendation engine
- Live weather lookup for any city
- Interactive Streamlit dashboard
- 7-Day Fitness Comfort Forecast
- Automatic refresh of weather data
- Responsive charts and metrics

---

# 🛠️ Tech Stack

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite3
- Streamlit
- Requests
- Pyngrok

### API
- Open-Meteo Weather API
- Open-Meteo Geocoding API

---

# 📂 Dataset

Dataset Used:

**Daily Delhi Climate Train Dataset**

Contains:

- Date
- Mean Temperature
- Humidity
- Wind Speed
- Mean Pressure

---

# 📊 Project Workflow

```
Dataset
    │
    ▼
Data Cleaning
    │
    ▼
SQLite Database
    │
    ▼
SQL Queries
    │
    ▼
Exploratory Data Analysis
    │
    ▼
Feature Engineering
    │
    ▼
Fitness Comfort Index (FCI)
    │
    ▼
Workout Recommendation
    │
    ▼
Interactive Streamlit Dashboard
```

---

# 🧹 Data Cleaning

Performed using SQLite queries.

### Operations

- Removed NULL values
- Sorted records by date
- Monthly aggregation
- Extracted extreme weather days
- Duplicate detection

---

# 📈 Exploratory Data Analysis

The project includes:

### Distribution Plots

- Temperature
- Humidity
- Wind Speed

### Correlation Heatmap

Relationship between

- Temperature
- Humidity
- Wind Speed

### Time Series Analysis

- Temperature trend
- Humidity trend

### Seasonal Analysis

Temperature distribution by season using Boxplots.

---

# 💪 Fitness Comfort Index (FCI)

A custom scoring algorithm developed for this project.

The score ranges from **0 to 100**.

Factors considered:

- Temperature
- Humidity
- Wind Speed

Formula rewards:

- Comfortable temperatures
- Moderate wind
- Lower humidity

Penalizes:

- Extreme heat
- High humidity
- Strong winds

---

# 🎯 Comfort Levels

| FCI Score | Comfort |
|-----------|----------|
| 80–100 | Excellent |
| 60–79 | Good |
| 40–59 | Moderate |
| 20–39 | Poor |
| 0–19 | Avoid |

---

# 🏃 Recommended Activities

| Comfort | Recommendation |
|----------|----------------|
| Excellent | Outdoor Running / Cycling |
| Good | Outdoor Walk / Light Jog |
| Moderate | Indoor Workout or Early Morning Exercise |
| Poor | Indoor Gym Only |
| Avoid | Rest Day / Indoor Stretching |

---

# 📉 Visualizations

The project generates:

- Histogram distributions
- Correlation heatmap
- Time series plots
- Seasonal boxplots
- Monthly FCI heatmap
- FCI trend graph
- Recommended activity distribution

---

# 🌍 Streamlit Dashboard

The dashboard allows users to:

- Search any city
- Fetch live weather
- Calculate current FCI
- View recommended workout
- See 7-day Fitness Comfort Forecast
- Refresh weather data

---
---

# 📁 Project Structure

```
Weather-Based-Fitness-Planner/
│
├── DailyDelhiClimateTrain.csv
├── app.py
├── weather_fitness.db
├── requirements.txt
├── README.md
│
├── images/
│   ├── dashboard.png
│   ├── heatmap.png
│   ├── forecast.png
│
└── notebooks/
    └── Weather_Fitness_Analysis.ipynb
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/weather-based-fitness-planner.git
```

Move into project

```bash
cd weather-based-fitness-planner
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Streamlit

```bash
streamlit run app.py
```

---

# 📦 Requirements

```
numpy
pandas
matplotlib
seaborn
streamlit
requests
pyngrok
sqlite3
```

---

# 📌 Sample Output

```
Current Temperature : 31°C

Humidity : 58%

Wind Speed : 7 km/h

Fitness Comfort Index : 74

Comfort Level : Good

Recommended Activity :

🚶 Outdoor Walk / Light Jog
```

---

# 📚 Skills Demonstrated

- Data Cleaning
- SQL
- Exploratory Data Analysis
- Data Visualization
- Feature Engineering
- API Integration
- Dashboard Development
- Python Programming
- SQLite
- Streamlit
- Problem Solving

---

# 🔮 Future Improvements

- Machine Learning-based FCI prediction
- Rain probability integration
- Air Quality Index (AQI) support
- UV Index recommendations
- Google Maps integration
- User profile with personalized workout preferences
- Mobile-friendly responsive UI
- Historical weather comparison
- Fitness tracking integration

---

# 👨‍💻 Author

**Kotish Trivedi**

B.Tech CSE (Data Science)

Python | SQL | Data Analytics | Machine Learning | Data Visualization

---

# ⭐ If you found this project useful

Give this repository a ⭐ on GitHub!
