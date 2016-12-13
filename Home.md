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
      
#### Budget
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
    * itemID - Each item will be wrapped in span 
      id = {{item_id}} 
      name = {{item_id}} + _header
      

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