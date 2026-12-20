Zomato Restaurant Analysis | Power BI Dashboard

A consolidated, interactive Power BI report that helps Zomato's owners analyze restaurant performance across continents, countries and cities, from a global view down to individual restaurants.

Business Requirement

Zomato is a restaurant search and discovery service operating in several countries. Its restaurant data was spread across Excel files, one per continent. The goal was to bring it into a single report to uncover hidden anomalies and judge business performance accurately.

The report lets users:

See the total number of restaurants across continents, countries and cities
View data globally and drill down to a granular level
Find top-performing restaurants by average customer rating
Find top-performing restaurants by lowest average cost
Filter restaurant details (address, cuisines served) by continent, country and city, by online delivery or table booking, and by rating color
Rank restaurants by the number of cuisines they serve
Navigate easily across a multi-page report that matches the company theme
Access the report in a web browser and on a phone
Data Sources

Excel files imported into Power BI: Africa, Asia, Europe, NAM, SAM, Oceania, Country-Code and Fact Table.

What I Did

1. Data transformation (Power Query)

Corrected values in the City column: removed the word "city" from names, fixed São Paulo, Istanbul and "Cedar Rapids/Iowa City"
Removed unused columns
Created separate Restaurant Name and Restaurant Address columns
Created a separate table listing the cuisines served by each restaurant
Kept only unique, non-blank values in the Country-Code dimension table

2. Data modeling

Modeled the tables to fit the reporting requirements
Set the appropriate cardinality and cross-filter direction so aggregations are accurate at report level
Categorized the geographic columns and created a user-defined geography hierarchy
Grouped countries into continents

3. DAX

Measures: Restaurant Count, Average Cost, Average Rating, Cuisine Count
Calculated column: Continent (in the Country-Code table)
Calculated column: Rating Color
Aggregate rating	Rating color
Above 4.5	Dark Green
4 to 4.4	Green
3.5 to 3.9	Yellow
2.5 to 3.4	Orange
1.8 to 2.4	Red
0 to 1.7	White

4. Data visualization

Cards: Average Cost, Average Rating, Restaurant Count
Map: geography hierarchy with Restaurant Count
Infographic designer visual: top 5 restaurants by average cost, with average rating
Slicers: rating color, country and city
Grid of restaurants, with gauges for the selected restaurant's average rating and average cost
Card with the selected restaurant's address, and a grid of its cuisines
Multi-page report with a navigation menu
Published to the Power BI service with a public link, with both web and mobile views
