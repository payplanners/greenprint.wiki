# Description
Displays Custom reports for budget

# Design
* Functionality:
  * Ability to add graphs - select categories, graph type, date range (defaults to year to date)
  * Ability to move graphs on page
  
## urls.py

## views.py
* Reporting view

## report.py
* Will hold new Report class to handle reporting functions
* Function to create html graphs
  * Name: graph_budget
  * Inputs: graphs type, date range, categories, graph position
  * Outputs: graph, graph position

## HTML
* Add button to FAB

## Javascript