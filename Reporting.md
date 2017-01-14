# Description
Displays Custom reports for budget

# Design
* Functionality:
  * Ability to add graphs - select categories, graph type, date range (defaults to year to date)
  * Ability to move graphs on page
  
## urls.py
* ./GreenPrint/urls.py

```python
url(r'^reporting/$', reporting, name='reporting'),
```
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
```html
<li><a class="btn-floating teal" href="{% url 'reporting' %}"><i class="tiny material-icons">trending_up</i></a></li>
```
## Javascript