# AeroFit Treadmill Customer Profiling: Descriptive Statistics & Probability

## Project Overview
AeroFit is a leading fitness equipment brand offering treadmills, exercise bikes, gym equipment, and fitness accessories across diverse customer segments. This project analyzes customer purchase data across AeroFit's three treadmill models (**KP281**, **KP481**, and **KP781**) to profile buyer demographics, usage habits, income tiers, and fitness levels, using descriptive statistics, visualizations, and probability contingency tables[cite: 25, 26].

## Business Problem
Help AeroFit's market research team identify the characteristics of the target audience for each treadmill model to improve product recommendations and customer targeting:
1. Build clear customer profiles for **KP281** ($1,500 entry-level), **KP481** ($1,750 mid-level), and **KP781** ($2,500 advanced/premium) using statistical summaries and visualizations[cite: 25].
2. Construct two-way contingency tables to calculate marginal, joint, and conditional probabilities and translate those findings into practical business actions[cite: 25, 43].

## Dataset
The dataset (`aerofit_treadmill.csv`) contains 180 customer purchase records across 9 attributes[cite: 27]:
* **Product & Demographics:** `Product` (`KP281`, `KP481`, `KP781`), `Age` (in years), `Gender` (`Male`, `Female`), `Education` (in years), `MaritalStatus` (`Single`, `Partnered`)[cite: 27, 29, 30]
* **Behavioral & Financial:** `Usage` (planned weekly workouts), `Fitness` (self-rated fitness on a 1 to 5 scale), `Income` (annual income in $), `Miles` (expected weekly walking/running distance)[cite: 27, 29, 30]

## Methodology & Workflow
1. **Structure, Metrics & Dtype Conversion:** Checked dataset shape (180 rows, 9 columns), missing values (0 nulls), and summary statistics, and converted `Product`, `Gender`, and `MaritalStatus` to the `category` dtype[cite: 27, 28].
2. **Value Counts & Feature Binning:** Verified unique category labels and grouped `Age`, `Education`, `Income`, and `Miles` into business-friendly segment buckets (`age_group`, `edu_group`, `income_group`, `miles_group`)[cite: 29, 30, 31, 32].
3. **Outlier & Duplicate Detection:** Checked for duplicate rows (0 duplicates) and computed $Q_1$, $Q_3$, IQR, upper/lower bounds, outlier counts, and mean-vs-median comparisons via boxplots and tables while retaining genuine high-end outliers[cite: 33, 34].
4. **Visual & Correlation Analysis:** Plotted histograms with KDE curves, countplots, boxplots by product, a correlation heatmap, and a corner pairplot colored by `Product`[cite: 36, 37, 38, 40, 41].
5. **Marginal, Joint & Conditional Probabilities:** Generated marginal probability tables alongside customer count, joint probability (`normalize='all'`), conditional product probability (`normalize='columns'`), and conditional attribute probability (`normalize='index'`) cross-tabs[cite: 42, 43, 44, 45, 46, 47, 48, 49].

## Key Insights from the Data
* **Product Sales Mix:** **KP281** leads with 44.44% of sales (80 units), followed by **KP481** at 33.33% (60 units) and **KP781** at 22.22% (40 units)[cite: 29, 36, 42].
* **Age Concentration:** Roughly 84.44% of buyers are between 18 and 35 years old (`Young Adults`: 43.89%, `Adults`: 40.56%), with a median age of 26 across KP281 and KP481 and 27 for KP781[cite: 36, 42, 46, 51].
* **Income & Education Separation:** **KP781** buyers have a much higher median income ($76,568.50) than **KP281** ($46,617.00) and **KP481** ($49,459.50), and post-graduates make up 57.50% of KP781 buyers (compared to 2.50% for KP281 and 3.33% for KP481)[cite: 47, 51].
* **Usage, Fitness & Mileage:** **KP781** buyers expect to log a median of 160 miles/week and use the treadmill 5 days/week with a median fitness score of 5, compared to 85 miles/week, 3 days/week, and a fitness score of 3 for both **KP281** and **KP481**[cite: 51].
* **Key Correlations:** `Fitness` and `Miles` show the strongest positive correlation ($r = 0.79$), followed by `Usage` and `Miles` ($r = 0.76$), `Usage` and `Fitness` ($r = 0.67$), and `Education` and `Income` ($r = 0.63$)[cite: 40, 41].
* **Conditional Probabilities:**
  * A male buyer has a **31.73%** probability (33/104) of purchasing **KP781**, versus **9.21%** (7/76) for female buyers; **52.63%** (40/76) of female buyers choose **KP281**[cite: 44, 50].
  * Buyers in the `High Income` (> $80k) tier have a **100.00%** (19/19) conditional probability of purchasing **KP781**, while **71.88%** (23/32) of `Low Income` (<= $40k) buyers choose **KP281**[cite: 48, 50].
  * `Fitness Enthusiast` buyers (> 200 miles/week) have an **83.33%** (5/6) probability of selecting **KP781**, and `Post-Graduate Degree` buyers have an **85.19%** (23/27) probability[cite: 47, 49, 50].
  * Partnered customers account for 59.44% of total buyers, with nearly identical conditional rates for **KP281** (44.86% partnered vs. 43.84% single)[cite: 42, 45, 50].

## Strategic Recommendations
1. **Target KP781 at High-Income, High-Mileage Runners:** Focus premium marketing on buyers earning above $60,000 (especially > $80,000) and active/enthusiast runners logging 100+ miles/week, emphasizing performance features and durability over discounts[cite: 48, 49, 52].
2. **Grow Female Adoption of Mid & Premium Models:** Since only 9.21% of female buyers choose KP781 compared to 31.73% of men, feature female endurance runners in KP781 campaigns and highlight upgrade options for active female shoppers[cite: 44, 52].
3. **Clarify KP481 Value for Partnered Households:** Because KP281 and KP481 buyers share similar median mileage (85 miles/week) and usage (3 days/week), show partnered buyers (60% of sales across KP281/KP481) the added durability and feature value of the $1,750 KP481 over the $1,500 KP281[cite: 45, 51, 52].
4. **Add a 'Treadmill Finder' Guide:** Use a short online and in-store questionnaire on weekly mileage goals, workout days, and budget to match shoppers with KP281, KP481, or KP781[cite: 52].
5. **Focus Digital Ads on Ages 18-35:** Direct social media ads, short workout videos, and creator campaigns toward young adults and adults (84.44% of customers) alongside flexible payment options[cite: 36, 42, 52].

## Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## Repository Structure
```text
├── aerofit_customer_profiling.ipynb   # Complete Jupyter Notebook with code, plots, and insights
├── aerofit_customer_profiling.pdf    # Exported PDF report of the analysis
├── aerofit_treadmill.csv             # Raw customer purchase dataset
└── README.md                         # Project documentation and summary
