# Swire
Churn Analysis

# Business Problem
MyCoke360 is Swire Coca-Cola’s digital ordering platform for B2B customers such as restaurants, schools, and hospitals. Many customers add products to their online carts but fail to complete purchases before their next scheduled order date. This cart abandonment behavior causes inefficiencies in production scheduling, order fulfillment, and revenue forecasting.

# Objective
Identify behavioral patterns behind cart abandonment and recovery behavior on MyCoke360. Discover insights and actionable recommendations to increase order completion rate and reduce revenue loss.

# Group Solution
## Part 1: Customer
Developed a Random Forest analysis based on client behavior to determine whether a client was likely to abandon their cart. It is only useful for repetative behavior and not scenario specific. Update monthly to determine a target clientel.

## Part 2: Order Specific
Developed Logistic Regression model to determine if an order is likely to be abandoned based on cart/client behavior. It's an in-depth model that uses browser behavior, device type, and cart activity. Recommend active use to determine if a specific customer order is likely to be abandoned.

# My Contribution
Initial exploration comparing variables against the target variable/outcome. Performed basic charting and comparison analysis to help determine which variables will be useful and not. As a team, performed some pre-processing of data to create new variables and clean the data. 

Next, I built the customer analysis to determine if a customer was likely to abandon their cart or not. I used moving averages as well as base averages, consolidating all customer information into a single line of data.

# Value of Solution
Increased Revenue from fewer abandoned carts
Improved system for customer use
Order volume is easier to predict with stable customer accounts

# Difficulties Encountered
Large datasets with missing, incomplete, and sporadic data. We had to clean determine the best way to handle these items by either insterting information, removing, or creating new dummy variables.

Since data was a lot of numeric and string, we had to manipulate the data to enable functionality of modeling. For example, Random Forests don't work with string series data, and so had to use a lot of dummy numerics to enable utilization.

With such large data, determining which variables were actually relevant and which weren't was also challenging. We used a modified ablation method due to the volume of the data.

# Lessons Learned
There were a lot of ways to view the problem and just as many potential paths to take to solve it. The important part was to just start. As long as you get to a solid answer with a means of discerning actionable responses, the method is not important. The quality of the data and outcome are key. And viewing the same problem from multiple angles can give the best answer. A two part solution was not what we expected when performing the data, but because we viewed the business problem from a site-specific lense and a customer lense, our solutions were even more impactful because they could target both aspects, providing more impact from the same cost solution.
