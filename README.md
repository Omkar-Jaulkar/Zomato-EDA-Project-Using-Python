
# Zomato Data Analysis Project

<img width="1365" height="766" alt="Screenshot 2026-12-25 201458" src="https://github.com/user-attachments/assets/87e6f4c4-6968-46ee-b971-cff4bd79ea1d" />


Exploratory Data Analysis (EDA) using Python on a supplied Zomato restaurant dataset (`zomato data.csv`)

## Project Overview
This project explores restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people using Python. Pandas is used to prepare and summarize the data, while Matplotlib and Seaborn are used to visualize patterns

## Objectives
- Inspect dataset structure and summary statistics
- Prepare rating values and column names for analysis
- Check missing values and duplicate records
- Compare restaurant types by votes, record count, average rating, and estimated cost
- Explore ratings against votes and online-ordering availability

## Tools & Libraries
- Python, Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn

## Dataset Overview
The supplied CSV contains 148 rows and 7 columns (145 unique restaurant names, 0 missing values, 0 duplicate records):

| Field | Meaning |
| :--- | :--- |
| `Restaurant Name` | Restaurant name |
| `Online_Order` | Online order availability (`Yes` / `No`) |
| `Book_Table` | Table booking availability (`Yes` / `No`) |
| `Rate` | Rating in `x/5` format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two |
| `Listed_In(Type)` | Restaurant category (`Buffet`, `Cafes`, `Dining`, `other`)

## Data Cleaning
- Converted `Rate` from string (`x/5`) to `float64` using a `HandleRate` function
- Standardized column names to lowercase (`restaurant name`, `online_order`, `book_table`, `rate`, `votes`, `approx_cost (for two people)`, `listed_in (type)`)
- Renamed `approx_cost(for two people)` to `approx_cost`
- Verified zero missing values and zero duplicate records

## EDA Questions & Key Findings
- **Q1. Customer votes by restaurant type:** `Dining` received the most votes (20,363), followed by `other` (9,367), `Cafes` (6,434), and `Buffet` (3,028).
- **Q2. Table booking availability:** 140 restaurants (94.6%) do not offer table booking, while 8 (5.4%) do.
- **Q3. Top 5 restaurants by votes:** `Onesta` (5,112), `Empire Restaurant` (4,884), `Meghana Foods` (4,401), `San Churro Cafe` (1,836), and `Kabab Magic` (1,720).
- **Q4. Ratings vs. votes:** Votes generally increase as ratings increase (reported in Key Insights as a moderate positive correlation of approximately 0.49).
- **Q5. Average rating by restaurant type:** `other` (3.91), `Buffet` (3.84), `Cafes` (3.77), and `Dining` (3.57).
- **Q6. Restaurant count by type:** `Dining` accounts for 110 of 148 records (74.3%), ahead of `Cafes` (23), `other` (8), and `Buffet` (7).
- **Q7. Most common rating:** Ratings span 2.6 to 4.6, with a mean of 3.63, median of 3.7, and mode of 3.8.
- **Q8. Highest average cost for two:** `Buffet` (671.43), `other` (668.75), `Cafes` (545.65), and `Dining` (357.27).
- **Q9. Online vs. offline ratings:** Online ordering averages 3.86 compared to 3.49 for offline ordering.
- **Q10. Offline ordering by restaurant type:** `Dining` has the most offline records (77 `No`, 33 `Yes`), followed by `Cafes` (8 `No`, 15 `Yes`), `Buffet` (3 `No`, 4 `Yes`), and `other` (2 `No`, 6 `Yes`).

## Conclusion
`Dining` is the largest category and has the highest total votes, while `Buffet` has the highest average cost for two. The `other` category has the highest mean rating with few records, table booking is uncommon, and online ordering is associated with higher ratings in this sample. Because these results cover only the 148 supplied records, they should not be generalized to all Zomato restaurants.
