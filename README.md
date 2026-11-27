# Zomato-EDA-project
# 🍽️ Zomato Data Analysis | Exploratory Data Analysis using Python

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python.

The main goal is to analyze restaurant ratings, customer votes, restaurant categories, online ordering, table booking, and approximate cost for two people.

Data analysis and visualization are performed using Pandas, NumPy, Matplotlib, and Seaborn.

## 🎯 Objectives

- Analyze the structure of the Zomato dataset.
- Clean and preprocess the data.
- Identify the most popular restaurant categories.
- Analyze customer ratings and votes.
- Explore online ordering and table booking availability.
- Compare average restaurant costs.
- Visualize patterns and discover useful insights.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Dataset Information

The dataset contains **148 records and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Customer votes |
| Approx_Cost | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 🔍 Project Workflow

1. Importing required Python libraries.
2. Loading the Zomato dataset.
3. Understanding dataset structure.
4. Data cleaning and preprocessing.
5. Checking missing values and duplicates.
6. Performing Exploratory Data Analysis.
7. Creating visualizations.
8. Analyzing results and identifying insights.

## 📊 Exploratory Data Analysis

The project explores the following questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## 💡 Key Insights

- **Dining** is the most common restaurant category, representing 74.3% of the dataset.
- Dining restaurants received the highest total votes: **20,363**.
- Only 5.4% of restaurant records offer table booking.
- Empire Restaurant received the highest votes: **4,884**.
- Restaurant ratings and customer votes have a moderate positive correlation of approximately **0.49**.
- The `other` category has the highest average rating of approximately **3.91/5**.
- The most frequently occurring rating is **3.8**.
- Buffet restaurants have the highest average cost for two people: **671.43**.
- Restaurants offering online ordering have a higher average rating (**3.86**) compared to those without online ordering (**3.49**).
- Dining restaurants have the highest number of records without online ordering.

## 📈 Visualizations

The project includes different visualizations to understand the data:

- Pie Chart – Table Booking Availability
- Bar Chart – Top 5 Restaurants by Votes
- Scatter Plot – Ratings vs Customer Votes
- Count Plot – Restaurant Categories
- Histogram – Rating Distribution
- Box Plot – Ratings vs Online Ordering
- Heatmap – Restaurant Categories vs Online Ordering

## 📁 Project Structure

```text
Zomato-Data-Analysis/
│
├── Zomato EDA project.ipynb
├── zomato_data.csv
└── zomato_Github_project_documentation.md
```

## ⚙️ Installation and Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/Anjalisatdeve/Zomato-EDA-project
```

**Step 2: Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 3: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 4:** Open `Zomato EDA project.ipynb` and run all cells.

Make sure the dataset CSV file is available in the correct location.

## 🏁 Conclusion

This project provides useful insights into restaurant popularity, customer ratings, ordering facilities, table booking, and restaurant costs.

The analysis shows that Dining is the most popular category in terms of records and total votes, while Buffet restaurants have the highest average cost. Restaurants with online ordering also show higher average ratings in the analyzed dataset.

This project helped in understanding data cleaning, exploratory data analysis, data visualization, and working with Python libraries.

---

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/Anjalisatdeve

---

⭐ If you find this project useful, consider giving this repository a star!
