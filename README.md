# Road Accident Data Analysis (January 2021)

This project presents an **exploratory data analysis (EDA)** of road accident data recorded in January 2021. The dataset contains detailed information about each incident, including accident severity, environmental conditions, road type, and vehicle details.  
The analysis focuses on uncovering trends and patterns that could help improve **road safety strategies and traffic risk assessment**.

---

## 📊 Dataset Overview

- **Source:** [Kaggle - Car Accident Dataset](https://www.kaggle.com/datasets/nextmillionaire/car-accident-dataset)
- **Download using:**
  ```python
  import kagglehub
  path = kagglehub.dataset_download("nextmillionaire/car-accident-dataset")
Main columns:

Accident_Date, Day_of_Week, Time

Accident_Severity (Fatal, Serious, Slight)

Number_of_Casualties, Number_of_Vehicles

Weather_Conditions, Light_Conditions, Road_Surface_Conditions

Speed_limit, Road_Type, Urban_or_Rural_Area

Latitude, Longitude
- **Data Cleaning Steps** 

Fixed typos

Standardized text formatting and capitalization

Converted dates and times to proper datetime objects

Created new columns for hour and weekday

Replaced missing values where possible

Exploratory Analysis

Main questions explored:

Which days and times have the most accidents?

Does lighting or weather affect accident severity?

Do speed limits or road types influence the number of casualties?

Are urban or rural areas more affected?
