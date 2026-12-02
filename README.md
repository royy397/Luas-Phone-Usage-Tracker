# Luas-Phone-Usage-Tracker
Luas Phone Usage Tracker records passenger phone use on my daily Luas journeys. The dataset includes the date, day, time, stop, weather, total passengers, and number using phones. The aim is to identify patterns and trends in phone usage using data analysis and visualisations.

## Project Description

This project investigates phone usage on the Luas using data collected during my daily journeys to and from college. For each journey, I recorded the date, day, time, destination, weather, total number of passengers, and the number of passengers using their phones.

The data is stored in a CSV file and is analysed using Python, Pandas, and SQLite. The aim of the project is to identify patterns and trends in passenger phone usage and determine whether factors such as time of day, weather conditions, destination, or day of the week have any effect on how often passengers use their phones.

## How I collected the data
<img width="3024" height="4032" alt="IMG_0883" src="https://github.com/user-attachments/assets/94face6f-fe22-4511-8909-9032fd90c62a" />
<img width="3024" height="4032" alt="IMG_0870" src="https://github.com/user-attachments/assets/36f7012d-56dd-4067-9dd2-5125aaa7b88d" />
<img width="3024" height="4032" alt="IMG_0882" src="https://github.com/user-attachments/assets/fd2469ad-34d6-4ef5-913d-aaa66f4ebe8e" />
<img width="3024" height="4032" alt="IMG_0873" src="https://github.com/user-attachments/assets/84a990b6-c780-4fc8-9b48-11200568ea45" />



## Questions

1. Does the time of day affect phone usage on the Luas?
2. Does the weather affect the percentage of passengers using their phones?
3. Do passengers use their phones more on certain days of the week than others?

After I had my data I added three more:

4. Do fewer people use phones when the tram is more crowded?
5. Does the line or the stop make a difference?
6. Did phone usage change over the month?

# Data Dictionary

| Column | Type | Units | How I Measure It |
|---------|---------|---------|---------|
| `date` | Text | YYYY MM DD | The date of the journey. |
| `day` | Text | Monday to Friday | The day of the week. |
| `time` | Text | 24-hour format (HH:MM) | The time I carried out the count, recorded from my phone. |
| `luas_stop` | Text | Name of stop | The name of the luas. |
| `line` | Text | Red or Green | The Luas line that the stop belongs to. |
| `people_on_phones` | Whole Number | People | Number of passengers visibly using a mobile phone during the observation. |
| `total_passengers` | Whole Number | People | Total number of passengers observed on the tram at the time of the count, including both seated and standing passengers. |
| `weather` | Text | Dry, Cloudy, or Rain | Weather conditions recorded at the beginning of the journey. If conditions changed during the journey, the weather at the start was recorded. |

## Notes

### People on Phones
A passenger is counted as using a phone if they are:
- Looking at their phone screen
- Typing or scrolling on their phone
- Making or receiving a phone call

### Total Passengers
The count includes:
- Seated passengers
- Standing passengers

### Weather
Weather is classified as:
- **Dry** – No rain and mostly clear conditions
- **Cloudy** – Overcast or mostly cloudy conditions without rain
- **Rain** – Any visible rainfall during the observation period

## Instruction for use
1. Run python db.py to check the CSV and build the database (luas.db)
2. Run python queries.py to see the SQL results
3. Run python analysis.py to make the charts, which are saved in the charts folder
4. Run python menu.py to use the menu

## Using the menu
When you run menu.py you can choose:

1. Run a SQL query
2. View a chart
3. Filter journeys by stop, weather, day and a minimum percentage
4. See summary statistics
5. Add a new journey
0. Quit
<img width="693" height="201" alt="image" src="https://github.com/user-attachments/assets/1cbb2f3a-9102-4508-9ce8-c245ad61b671" />

## Findings

On average, 55.4% of passengers were on their phones. The lowest journey was 45.2% and the highest was 90.3%.


### 1. Crowding.
This was the strongest pattern in the data. As the tram became more crowded, a smaller percentage of passengers used their phones. The correlation was -0.37, showing a moderate negative relationship. Even after removing the three unusually high journeys, the correlation remained at -0.32, so i think this pattern is genuine.

### 2. Weather
Phone usage was 53.0% on dry days, 55.4% on rainy days, and 58.4% on cloudy days. The cloudy average is higher mainly because of the results from 3 November. Without that day, the cloudy average falls to 54.4%. Overall, the differences between weather conditions were small, so weather doesnt appear to have a strong effect on phone usage.

### 3. Days of the week
Monday had the lowest percentage of phone users at 51.4%, while Tuesday had the highest at 60.4%. Tuesday's result was strongly affected by the unusually high values recorded on 3 November. Removing that day lowers Tuesday to 54.4%. Monday remained the lowest, which may suggest that people are slightly less likely to use their phones on Mondays

### 4. Over Time
There is no clear trend over the month. There are two spikes, on 3 November and 20 November.

## List of Files in the Project

| File | What it does |
|------|-------------|
| Luas-Phone-Usage-Tracker.csv | My dataset collected by hand on Luas journeys |
| db.py | Reads the CSV, validates the data, and loads it into SQLite |
| queries.py | Contains the six SQL queries used to analyse the dataset |
| analysis.py | Contains the pandas analysis functions and chart generation |
| menu.py | menu system for exploring the data and adding journeys |
| luas.db | The SQLite database created from the CSV data |
| charts | Stores the charts generated by analysis.py |
| images | Screenshots and photos used as project evidence |
| README.md | Project documentation and instructions |

## References

1. [Python SQLite Database Tutorial](https://www.youtube.com/watch?v=byHcYRpMgI4)
2. [filtering: Pandas Tutorial](https://www.classcentral.com/classroom/youtube-pandas-tutorials-54939/612e06de6e647)
3. [Pandas summary statistics](https://www.classcentral.com/course/youtube-python-pandas-tutorial-part-8-grouping-and-aggregating-analyzing-and-exploring-your-data-106158)
4. [Matplotlib Tutorial](https://www.patreon.com/coreyms/posts/matplotlib-part-27554206)
5. [Matplotlib Tutorials - Class Central](https://www.classcentral.com/classroom/youtube-matplotlib-tutorials-54914/612e060e7c67d)
6. [Matplotlib Tutorials](https://classcentral.com/classroom/youtube-matplotlib-tutorials-54914)
7. [Pandas Tutorials](https://classcentral.com/classroom/youtube-pandas-tutorials-54939)

8. ## What I Learned

- I learned how to pick the right chart for different types of data. Bar charts work well for comparing groups, scatter plots are useful for comparing two numeric values, and line charts are best for showing change over time.

- I learned to check for outliers before trusting a pattern. Three very high-phone-use journeys on 3 November and 20 November made time of day, weather, and Tuesdays appear more important than they really were. When those outliers were removed, most of those differences became much smaller.

- I learned how to build a menu system so that other people can explore the dataset without needing to edit the code themselves.

- I learned how to load data into a SQLite database and validate it during the import process. This validation helped me catch an error where four stops had been assigned to the wrong Luas line.

## What I Am Most Proud Of

- I collected every data point myself by hand across 21 weekdays, resulting in a dataset of 84 journeys.

- I kept outliers in the dataset and explained their impact instead of deleting them to make the results look better.

- I built a complete project from start to finish, including the CSV dataset, SQLite database, pandas analysis, charts, and an interactive menu that can handle invalid user input.


