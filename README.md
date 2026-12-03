# AeroFit Treadmill Customer Profiling

An exploratory data analysis and probability study examining customer demographics, fitness habits, and purchasing patterns across AeroFit's three treadmill models: **KP281**, **KP481**, and **KP781**[cite: 1, 2].

## Project Overview

AeroFit wants to identify the target audience characteristics for each treadmill in its lineup to improve product recommendations and marketing focus[cite: 1, 2]. Using historical purchase data from 180 customers, this project builds customer profiles through summary statistics, visual distributions, outlier checks, and contingency tables[cite: 1, 2, 5].

### Product Portfolio
* **KP281 ($1,500):** Entry-level treadmill for general fitness and casual users[cite: 1, 23].
* **KP481 ($1,750):** Mid-level treadmill designed for regular runners[cite: 1, 23].
* **KP781 ($2,500):** Advanced treadmill built for high-mileage, performance-focused runners[cite: 1, 23].

## Repository Contents

* `aerofit_treadmill.csv` - Dataset containing 180 customer records across 9 attributes (Product, Age, Gender, Education, MaritalStatus, Usage, Fitness, Income, and Miles)[cite: 1, 3].
* `aerofit_customer_profiling.ipynb` - Jupyter Notebook containing data cleaning, feature binning, visualizations, probability tables, and business takeaways[cite: 1, 8, 12, 19, 23].
* `aerofit_customer_profiling.pdf` - Exported PDF version of the complete analysis report[cite: 1, 2].

## Key Findings

* **Sales Breakdown:** KP281 accounts for 44.4% of total sales (80 units), followed by KP481 at 33.3% (60 units) and KP781 at 22.2% (40 units)[cite: 9].
* **Core Age Demographic:** Roughly 84% of all buyers are between 18 and 35 years old, with a median age of 26 to 27 across all three models[cite: 13, 23].
* **Income Separation:** Buyers of KP281 (median income $46,617) and KP481 (median income $49,460) have similar financial profiles, whereas KP781 attracts significantly higher earners (median income $76,568)[cite: 18, 23].
* **Usage and Mileage:** KP781 customers plan to use their treadmills more frequently (median 5 times/week) and log double the weekly distance (median 160 miles) compared to KP281 and KP481 buyers (median 3 times/week and 85 miles)[cite: 23].
* **Gender and Marital Status:** Male and female buyers purchase KP281 and KP481 at nearly equal rates, but men make up the large majority of KP781 purchases[cite: 18, 20]. Partnered customers represent 59.4% of overall buyers and lean toward KP281 and KP481[cite: 19, 20].

## Business Recommendations

1. **Position KP781 for Performance Runners:** Focus premium marketing on high-income, high-mileage fitness enthusiasts, highlighting advanced tracking and durability[cite: 18, 23].
2. **Keep KP281 Accessible:** Promote KP281 as an affordable starter machine with flexible payment options for middle-income and younger buyers[cite: 23].
3. **Pitch KP481 on Value:** Market KP481 to partnered households and steady three-day-a-week users as the best balance between price and upgraded features[cite: 18, 23].
4. **Launch a Treadmill Finder Quiz:** Add a quick online or in-store questionnaire based on weekly mileage goals and current fitness level to guide shoppers to the right model.
5. **Target Digital Ads to Ages 18-35:** Concentrate social media, short-form video, and influencer campaigns on young adults and adults, who make up over four-fifths of the customer base[cite: 13].

## Tools Used

* **Python** (Pandas, NumPy, Matplotlib, Seaborn)[cite: 1, 2]
* **Jupyter Notebook / Google Colab**[cite: 1]
