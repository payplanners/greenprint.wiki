
# Description
Displays Budget in Calendar format
# ToDo

## Formatting
* Fixed cell height 
* Create mobile formatting js function
* Make income text green
* Format text of budget items on day cell modal

## Functionality
* ~~Add Income/Expense buttons~~
  * Need to pass data to form to set date
  * When modal opens:
    * Collect Month and year from th.month-label (ex. January 2017)
    * Prepend day (ex. '06 January 2017')
    * use js to insert variables in hidden input tag

  ```html
<input type="hidden" name="cur_date" value="06 January 2017" />
  ```
  * Look into using a default
  * Convert to datetime object in view, place into start date 
  ```python
  if cur_date in request.POST:
      s = request.POST['cur_date']
      d = datetime.datetime.strptime(s, "%d %B %Y")
  ```

* Include page (List/Calendar) in hidden input, pass to view, use to determine template to load
  * Add hidden input to html
  ```html
billender.html
<input type="hidden" name="prev_page" value="billender" />
  ```
  ```html
config.html
<input type="hidden" name="prev_page" value="{{ prevpage }}" />
<input type="hidden" name="cur_date" value="{{ curdate }}" />
  ``` 
  
  * Look for value in view, pass to hidden input on form via template context
  ```python
  views.py

  #Check for previous page data
  if prev_page in request.POST:
      prevpage = request.POST['prev_page']
  else:
      prevpage = None
  
  #Add Income/Expense

  #Already Added 
  #Check for current date data
  if cur_date in request.POST:
      s = request.POST['cur_date']
      d = datetime.datetime.strptime(s, "%d %B %Y")
      curdate = d.date()
  curdate_str = (curdate.strftime("%d %B %Y"))

  c = {'prevpage': prevpage,
       'curdate': curdate_str}
  ```

  * After form submit, look again for prevpage, if found redirect to value
  ```python
  views.py
  #Save Expense/Income
  if prevpage is not None:
      return redirect(prevpage, year=curdate.year, month=curdate.month)
      #return redirect('%s/%s/%s' % (prevpage, curdate.year, curdate.month))
  else:
      return redirect('home')
  ```

* Look into Reusing modal for edit items
* Item Amount doesn't populate in edit item form
* Include page (List/Calendar) in hidden input, pass to view, use to determine template to load
* day cell modal
  * Get edit item modal working
* Export to CSV for google calendar integration


  

# Testing
 * Adding Items
   * Form loaded with selected date/single
   * Billender loaded after submit

 * Editing/Deleting Items
   * Billender loaded after submit

# Design
* Functionality
  * Calendar Day click opens modal for larger view, Add Income/Expense
  * Calendar loaded after item is added
  * Item click open modal to edit/delete item
  * Next and Previous month buttons in header
  * Export to google calendar/ical

## Views
* New View to display billender
  * Display html in billender.html
  * Load form for modal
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

## Budget
* ./payplanner/budget.py
  * Expand HTMLCalendar Class

```python
#widgets.py
class BillendarHTML(HTMLCalendar):

    """Class to form html calendar html widgets with budget info"""

    def __init__(self, firstweekday, user):

        super(BillendarHTML, self).__init__(firstweekday)

        self.user = user

    def formatmonth(self, theyear, themonth):

        output = []
        calendaritems = {}
        #Get Budget for self.user for month
        lineitems = Budget.build(self.user,month=(themonth,theyear))
        
        #Create HTML Objects for each line item
        for line in lineitems:
            
            display = ("%s - %s" % (line['name'],line['amount']))
            itemdate = line['itemdate']
            element = BeautifulSoup('<div id="%s"><p>%s</p></div>' % (line['itemid'], display))
            #YOU ARE HERE!!!!
            #Add element object to dictionary
            try:
                calendaritems[itemdate].append(element)
            except KeyError:
                calendaritems[itemdate] = [element,]
           
                                    
        #Render Initial HTML
        html_doc = super(BillendarHTML, self).formatmonth(theyear, themonth)

        #Parse calendar and add in budget items
        soup = BeautifulSoup(html_doc, 'html.parser')
        table = soup.table
        i = 1
        
        for daycell in table.find_all("td"):
            #theday = int(daycell.text)
            #curdate = date(theyear, themonth, theday)
            #Insert any items matching curdate
            #for ele in calendaritems[curdate]:
                #daycell.append(ele)
            output.append(daycell)
        
        #output.append(table)    
        return lineitems
        #return mark_safe(u''.join(output))
```

## Urls
* ./GreenPrint/urls.py

```python
url(r'^billender/$', billender, name='billender'),
```

## HTML

* home.html<br />
  * ~~~Add Fixed Action Button~~~
  
  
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
  * Add Income/Expense Buttons
    * Location - Top of calendar
    * Need to pass calling form location to add item form page so it loads billendar after adding item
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
      name = id_effectiveDate <br />
      name = id_itemName <br />
      name = id_parentItem <br />
      name = id_itemAmmount <br />
      name = id_runningTotal <br />

## Javascript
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

* reevaluate hover function on budget row to fit div elements in calendar