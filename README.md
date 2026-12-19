# compare-churn-rates
 Here comparision of tenure and support tickets done according to churn rate.
# Customer Churn Rate Comparison by Tenure and Support Tickets

## 1. Project Overview

This project focuses on analyzing customer churn rates based on customer tenure and the number of support tickets raised.

The main objective is to understand whether customer tenure and support-ticket activity are associated with customer churn.

Exploratory Data Analysis (EDA) and data visualization techniques are used to identify customer segments with potentially higher churn rates.

## 2. Project Objectives

- Analyze customer churn rates across different tenure groups.
- Compare churn percentages based on the number of support tickets.
- Identify customer segments with higher churn rates.
- Understand the relationship between customer tenure, support tickets, and churn.
- Visualize the results using appropriate charts.

## 3. Tools and Technologies Used

The following tools and libraries were used:

- **Python:** Programming language used for data analysis.
- **Jupyter Notebook:** Environment used to write and execute Python code.
- **Pandas:** Used for data manipulation, grouping, and calculating churn percentages.
- **Matplotlib:** Used to create bar charts and line charts.
- **Seaborn:** Used to create heatmaps for visual comparison.
- **GitHub:** Used to maintain and share the project and its documentation.

## 4. Dataset Description

The analysis uses the customer dataset containing the following important columns:

- `tenure_months`: Represents the number of months a customer has stayed with the company.
- `tickets`: Represents the number of support tickets raised by a customer.
- `churn`: Represents the customer churn status (1 = Churned, 0 = Not Churned).

## 5. Steps Followed

### Step 1: Import Required Libraries

Imported Pandas, Matplotlib, and Seaborn libraries for data manipulation and visualization.

### Step 2: Customer Tenure Grouping

Grouped customers into different tenure categories:

- 0–6 Months
- 7–12 Months
- 13–24 Months
- Above 24 Months

Used the Pandas `pd.cut()` function to categorize customer tenure.

### Step 3: Calculate Churn Rate by Tenure

Grouped the dataset based on customer tenure and calculated the average churn value.

Converted the average churn value into a percentage by multiplying it by 100.

### Step 4: Visualize Churn Rate by Tenure

Created a bar chart using Matplotlib to compare churn percentages across different tenure groups.

Displayed percentage values on top of the bars using the `ax.bar_label()` function.

### Step 5: Calculate Churn Rate by Support Tickets

Grouped customers based on the number of support tickets raised.

Calculated the churn percentage for each support-ticket category.

### Step 6: Visualize Churn Rate by Support Tickets

Created a bar chart to compare customer churn percentages across different support-ticket counts.

### Step 7: Combined Comparison Using Heatmap

Created a pivot table using Pandas to compare churn percentages based on both customer tenure and support tickets.

Used Seaborn's `heatmap()` function to visualize the combined comparison.

The heatmap uses different colours to represent different churn percentages.

### Step 8: Additional Visualization

A grouped bar chart and line chart can also be used to compare churn rates and identify patterns across different tenure and support-ticket categories.

## 6. Assumptions

- The `churn` column contains binary values, where 1 represents churned customers and 0 represents retained customers.
- Customer tenure is recorded in months.
- Support-ticket counts represent the number of tickets raised by each customer.
- The churn percentage is calculated using the average of the binary churn column multiplied by 100.
- Each customer record represents an individual customer.
- The analysis assumes that the available dataset contains sufficiently accurate customer information.

## 7. Limitations

- The analysis depends on the accuracy and completeness of the available dataset.
- Small customer groups may produce misleadingly high or low churn percentages.
- The analysis identifies relationships but does not establish that support tickets or tenure cause customer churn.
- Other factors such as pricing, service quality, contract type, and customer satisfaction are not considered in this particular comparison.
- The analysis is based on historical customer data and may not predict future churn accurately.
- Empty combinations in the heatmap indicate that no corresponding observations were available, not necessarily a 0% churn rate.

## 8. Expected Outcomes

- Understand how churn rates vary across customer tenure groups.
- Identify support-ticket categories associated with higher churn percentages.
- Compare the combined influence of tenure and support-ticket categories on observed churn rates.
- Identify customer segments that may need additional retention attention.

## 9. Conclusion

This analysis provides an understanding of customer churn patterns based on tenure and support-ticket activity.

Using Pandas, Matplotlib, and Seaborn, churn percentages were calculated and visualized through bar charts and heatmaps.

The findings can help identify customer segments that may require improved customer support and retention strategies.

This analysis forms an important part of Exploratory Data Analysis (EDA) in the Customer Churn Prediction project.
