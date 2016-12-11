# Functions
## List View
### Description
### Issues
### Possible Improvements
## Billender View
### Description
### Issues
### Possible Improvements
### Design
#### Views
#### Budget
#### HTML

* home.html<br />

  * Add Fixed Action Button

```html
<div class="fixed-action-btn">
    <a class="btn-floating btn-large red">
      <i class="large material-icons">view_module</i>
    </a>
    <ul>
      <li><a class="btn-floating red" href="{% url 'billender' %}"><i class="material-icons">today</i></a></li>
    </ul>
  </div>
```

* billender.html

  * Copy of home.html
  * Eventually create seperate html for list view

#### Javascript
