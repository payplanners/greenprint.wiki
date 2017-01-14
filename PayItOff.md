
# Description
Calculates pay schedule for certain amount/loan

# Design
* Functionality
  * Interest calculated - rate and compound schedule
  * Calculates length of pay schedule (fixed payments) OR amount of payment (fixed schedule)

* Formatting

## Urls
* ./GreenPrint/urls.py

```python
url(r'^payitoff/$', payitoff, name='payitoff'),
```

## Views
* Displays Form, then displays report page with confirmation to add to budget

## Budget
* Function to perform calculations
  * Inputs: Previous Page, Payment Name, Occurrence, Total Due, Interest, Compound Rate, Pay off Date OR Payment amount
  * Outputs: Payment Dates, Payment Amounts, If budget will support it 

## HTML
* Add button to FAB 
```html
<li><a class="btn-floating teal" href="{% url 'payitoff' %}"><i class="tiny material-icons">receipt</i></a></li>
```
