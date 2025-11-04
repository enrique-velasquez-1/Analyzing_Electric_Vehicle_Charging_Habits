# Analyzing Electric Vehicle Charging Habits

## Project Description
As electronic vehicles (EVs) become more popular, there is an increasing need for access to charging stations. In this introductory project, i will use a dataset containing information on station usage to help apartment building managers better understand their tenants’ EV charging habits.

## INSTRUCTIONS
Write three SQL queries to answer the following questions:

1. Find the number of unique individuals that use each garage’s shared charging stations. The output should contain two columns: garage_id and num_unique_users. Sort your results by the number of unique users from highest to lowest. Save the result as unique_users_per_garage.

2. Find the top 10 most popular charging start times (by weekday and start hour) for sessions that use shared charging stations. Your result should contain three columns: weekdays_plugin, start_plugin_hour, and a column named num_charging_sessions containing the number of plugins on that weekday at that hour. Sort your results from the most to the least number of sessions. Save the result as most_popular_shared_start_times.

3. Find the users whose average charging duration last longer than 10 hours when using shared charging stations. Your result should contain two columns: user_id and avg_charging_duration. Sort your result from highest to lowest average charging duration. Save the result as long_duration_shared_users.

## Key Features
- SQL: filtering text, grouping data, sorting results, aliasing when summarizing
- Exploratory data analysis


## Files
- 'Analyzing_Electric_Vehicle_Charging_Habits.ipynb' → main Jupyter notebook with the code and analysis
- README.md file
- data source: https://www.kaggle.com/datasets/anshtanwar/residential-ev-chargingfrom-apartment-buildings 

## Author
Argenis Enrique Velasquez Duarte