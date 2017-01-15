# Functions
* [List View](https://github.com/payplanners/greenprint/wiki/List-View)
* [Billendar View](https://github.com/payplanners/greenprint/wiki/Billendar)
* [PayItOff](https://github.com/payplanners/greenprint/wiki/PayItOff)
* [Reporting](https://github.com/payplanners/greenprint/wiki/Reporting)
* [Alexa Skills](https://github.com/payplanners/greenprint/wiki/Alexa-Skills)

# Improvements
## Modal recycling
Description: Move modals to base.html in order to be accessed by all extended pages

Design: 
  * Modals must have unique names
  * Triggers may need unique names
  * FAB Modal will loop through list of dictionaries containing location: url name, icon: icon test,
  * Contained within content block

## Add Expense/Income forms
Description: Enhance user experience  

Design:
  * Disable end date when single schedule selected

## Alexa Skill
Description: Build skills to interact with budget via Amazon Echo

Design:
* Find out next _n_  budget items
* Find out whats due today, this week
* Find out yearly totals