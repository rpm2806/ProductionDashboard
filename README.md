
# Production Dataset Dashboard
This repository contains an interactive Excel dashboard created to analyze and visualize production data. The project demonstrates a complete workflow, from initial data cleaning and transformation to the creation of dynamic charts and a final, interactive dashboard.





# Dataset Overview
The dashboard is built on a production dataset that contains information about the production of certain products. The dataset was cleaned and transformed to ensure data accuracy and integrity.



The key columns in the dataset are:

Production ID: A unique identifier for each production task.

Production Date:  The date the production task was executed.

Region: The region for which the product was produced.

Manager: The manager under whom the production task was executed.

Product Type: The category or type of product manufactured.

Units Produced: The number of units produced for the product.

Total Cost: The total cost associated with the production.

Gender: The gender of the manager.

Age: The age of the manager.


# Data Cleaning and Transformation
Before creating the dashboard, several data cleaning and transformation steps were performed to prepare the dataset for analysis.

1. Handling Null Values: Null values in the Gender column were replaced with "unknown" to maintain data consistency.

2. Resolving Inconsistent Ages: A major data quality issue was identified where a single manager had multiple ages recorded. This was resolved by sorting the data by Production Date and using the VLOOKUP function to populate a new column with the manager's True Age. Dependencies were removed by pasting the new age column as values to prevent errors.

3. Creating Age Groups: A new column, Age Group, was added to categorize managers into three distinct groups (A1, A2, A3) using a nested IF function.

4. Calculating Production Cost Per Unit: A new column was created to calculate the Production Cost Per Unit by dividing the Total Cost by the Units Produced for each record. The values were then rounded to the nearest integer.

5. Verifying Data: Data integrity was ensured by checking for null values in each column and confirming the uniqueness of Production IDs.



# Dashboard Components
The final dashboard is composed of four charts and four interactive slicers. All charts were built using pivot tables to summarize the data from the cleaned production dataset.

Pivot Tables

Total Production Cost by Product Type: A pivot table was created to show the sum of Total Cost for each Product Type.

Number of Tasks by Manager: Another pivot table was created to count the number of Production IDs for each Manager.

Total Units Produced by Year/Month: A pivot table was used to summarize the total Units Produced by Production Date, grouped by year and month.

Average Production Cost per Unit: A final pivot table calculated the average Production Cost Per Unit for each Product Type.

Charts
The charts were created from the pivot tables and extensively formatted for a clean, professional look.

3D Column Chart: Represents the total production cost for each product type.

3D Bar Chart: Displays the total number of production tasks for each manager.

3D Line Chart: Visualizes the total units produced over time (by year and month).

3D Pie Chart: Shows the average production cost per unit for each product type.


# Dashboard Interactivity

The dashboard is made dynamic and interactive through the use of slicers.



Slicers Added: Slicers were added for Gender, Age Group, Region, and Quarters.



Report Connections: The slicers were configured to connect to all relevant pivot tables, ensuring that a selection on any slicer updates all four charts simultaneously.




# Final Layout
The final dashboard was customized by:

Removing gridlines for a cleaner look.



Adding a prominent, merged title at the top of the sheet.


Arranging all charts and slicers to create a balanced and easy-to-read layout.
