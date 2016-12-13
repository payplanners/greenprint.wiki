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
* New View to display billender
  * Call Budget.calender_build()
  * Display html in billender.html
  * Request Format:
      button name: date_billender_btn
      form action: config
      Need something to tell form date

```python

def billender(request):
    year = something
    month = something
    billender = Budget.build_cal()
    temp = 'billender.html'
    c = {'billender': billender}
    render(request, temp, c)
```

#### Budget
* ./payplanner/budget.py
  * Option 1 - Build Calander and parse apart
```python
from calendar import HTMLCalendar

def build_cal(user, year, month):
    cal = HTMLCalendar(6)
    cal_month = cal.formatmonth(year, month)
    
    return cal_month
```

  * Option 2 - Expand HTMLCalendar Class
  * Need to add option to Budget.build to pull month
#### Urls
* ./GreenPrint/urls.py

```python
url(r'^billender/$', billender, name='billender'),
```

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
  * Copy modal from home for editing items
  * Model calender html to match list so we can reuse edit item modal
    * Each item will be wrapped in div 
      id = {{item_id}} <br />
      data-note="{{ item.itemnote }}"<br />
      data-cycle="{{ item.cycle }}"<br />
      class="modal-form-trigger" <br />
   *  Additional Information store in children <p>
      id_effectiveDate <br />
      id_itemName <br />
      id_parentItem <br />
      id_itemAmmount <br />
      id_runningTotal <br />

#### Javascript
* formload.loadModalForm()
  * Will need to identify form data by something other than td
```javascript
//find each td element and populate form 
    row.find("[name^=id_").each(function(){ 
        var data=$(this).text(); 
        var line_id=$(this).attr("name");  
        //put value into form 
        var form_input=modalform + " input[id=" + line_id + "]"; 
        $(form_input).val(data); 
    }); 
```