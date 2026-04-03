# Sleep Health & Lifestyle - Exploratory Data Analysis (EDA)

## Project Overview
This project is an Exploratory Data Analysis (EDA) focused on understanding the relationships between daily lifestyle habits (physical activity, diet, steps) and overall sleep quality. The goal of this analysis is to clean the data, engineer new features, and extract visual insights regarding human health patterns.

## Dataset
The dataset contains health and sleep statistics for 100 individuals, including metrics such as Age, Gender, Sleep Quality (1-10 scale), Bedtime, Wake-up Time, Daily Steps, Calories Burned, Physical Activity Level, and Dietary Habits.

## Key Techniques & Tools Used
* **Languages:** Python
* **Libraries:** Pandas (Data Manipulation), Matplotlib & Seaborn (Data Visualization)
* **Techniques:** Data Cleaning, Feature Engineering, Univariate & Bivariate Analysis, Correlation Mapping.

## Key Insights Discovered
1. **The Impact of Physical Activity:** There is a strong positive correlation between daily steps and calories burned. Furthermore, individuals categorized with a `high` physical activity level consistently reported the best sleep quality.
2. **Feature Engineering (Sleep Duration):** By converting raw `Bedtime` and `Wake-up Time` strings into Datetime objects, a new `Sleep Duration` numerical feature was engineered. The analysis proved that participants reporting the highest sleep quality (8-9) had a median sleep duration of approximately 8 hours.
3. **Dietary Habits:** Violin plots revealed a clear density shift: healthy dietary habits are heavily clustered around high sleep quality ratings, while unhealthy diets strongly correlate with poor sleep quality. 

## How to View
Open the `Sleep_Analysis.ipynb` notebook in this repository to view the complete Python code, statistical calculations, and visualizations.
