# Luas-Phone-Usage-Tracker
Luas Phone Usage Tracker records passenger phone use on my daily Luas journeys. The dataset includes the date, day, time, stop, weather, total passengers, and number using phones. The aim is to identify patterns and trends in phone usage using data analysis and visualisations.

## Project Description

This project investigates phone usage on the Luas using data collected during my daily journeys to and from college. For each journey, I recorded the date, day, time, destination, weather, total number of passengers, and the number of passengers using their phones.

The data is stored in a CSV file and is analysed using Python, Pandas, and SQLite. The aim of the project is to identify patterns and trends in passenger phone usage and determine whether factors such as time of day, weather conditions, destination, or day of the week have any effect on how often passengers use their phones.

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

## Description of project
travel on the Luas to and from college most weekdays. I wanted to know how many of the people around me are on their phones, so I counted. On each journey I counted how many passengers were using a phone and how many passengers there were in total. I also wrote down the date, day, time, stop, line and weather.

I collected 84 rows over 21 weekdays, from 22 October 2026 to 20 November 2026. Every number in my dataset was counted by me, by eye, and written down for the day.
