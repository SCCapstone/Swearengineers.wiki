# **Potential February Issues / Goals**

> ### _Note_
> 
> _The **[Testing](https://cse.sc.edu/capstone/milestone/testing)** Issue is due **February 3rd**, but with the others, we should try to have made significant progress on these issues before the **[Beta Release ](https://cse.sc.edu/capstone/milestone/beta)** on **March 3rd**_

&nbsp;

&nbsp;

_____
# Matt and Nate
## Issue 1:  Testing
### Should we have one person focus on testing initially because we don't have much code to currently consider?

[Capstone Testing Page](https://cse.sc.edu/capstone/milestone/testing)
#### Test our functions and general website behavior on various browsers and devices
1. Pick a testing tool
  - [selenium](http://www.seleniumhq.org/)
  - [casper](http://casperjs.org/)
  - [jasmine](https://jasmine.github.io/)
1. Run the tests and include the results in a folder on our repo
1. Create a wiki page including
  - Testing tool info
  - Explain how the tests were run
  - Link to the results


&nbsp;

&nbsp;

_____
# Jory and Austin
## Issue 2:  Add Authentication and Administration
* At least three login types
  - Admin
  - Teacher
  - Student
* An admin account that can access / modify all user accounts
  - Consider providing admin access to log in **_directly_** as a particular user?
    * Possibly easier than trying to adapt the admin controls as user features are built
  - Consider using the tag search js code from other issue
    * Would require creating JSON of users [youtube exmaple](https://www.youtube.com/watch?v=XkddK0Rd7nA)
  - Consider some sort of DB modification logging?
    * At the end of the month, dump entries over 30 days old? Email them to the admin?

&nbsp;

&nbsp;

_____
# Nate and James
## Issue 3:  Begin Code for Tag Search
### The original client request was for a question **Question Pool for Teachers**
### Concept

_The main concept here is to get a page that searches a JSON file_
* Use the pseudo JSON file below or create one with values to begin developing the javascript
  - _Begin by creating a html search field_
  - The JSON _could_ be different ... Doesn't really matter.  
  - Create code to form the page from variables out and form the page
  - Create code to search the JSON
  - [JSON info on w3Schools](http://www.w3schools.com/js/js_json.asp)
  - [Search JSON info on stackoverflow](http://stackoverflow.com/questions/5288833/how-to-search-json-tree-with-jquery)

````
var tags = '{ "all_tags" : [' +
'{ "tag_name":"algebra" , "ranking":"1" },' +
'{ "tag_name":"math1" , "ranking":"3" },' +
'{ "tag_name":"math3" , "ranking":"9" },' +
'{ "tag_name":"math6" , "ranking":"32" },' +
'{ "tag_name":"trig" , "ranking":"5" } ]}';

```` 
### Example Use
* When the page is opened display:
  - a search box with a button
  - the 2 highest ranked tags as links or buttons **below** the search area
* If the user clicks a tag-link below, add the link-text **to** the search area
* If the user types in the search box
  - show the 3 highest ranked tags that match what has been typed
  - if the user types or selects a match, add the matched link to the search area
* Clicking the search button with a proper tag in the field should increase it's ranking
* If there are no results, tell the user

### Once fully implemented with the actual JSON
* The search button will show the results as well
* Variables will be changed, for example:
  - 20 highest ranked shown on page open
  - 10 highest ranked tags displayed on the searches type-match


&nbsp;

&nbsp;

_____
# Austin and Matt
## Issue 4:  User Profile / Login Page / Forgot Password
* Fix Forgot Password link so it cannot be hacked by entering a valid user name
  - Send the link to the appropriate email address
  - Incorporate a security question using a dropdown menu
* Allow Changing password through the "User Profile Link" after login
  - This will require entering the current password
* Make the "remember me" cookie work correctly.
  - Currently it remembers you regardless unless you click logout
* Make sure _all_ pre-login messages work correctly
  - Consider js alerts for some instead of reloading the page
* Lower Priority:
  - Edit the login menu to be able to include a nested youtube video
    * This can be commented out until we make the video


&nbsp;

&nbsp;

_____
# James and Jory
## Issue 5:  Database
### Work with DB objects to form a hierarchy
* Course
* Assignment
* Problem
* Tags:  For problem searching
  - produce JSON

### Goals
* Add the ability to add a course
* Add the ability to create and assignment
* Add the ability to answer a question

&nbsp;

&nbsp;

_____

## Future _(After February)_ and Lower Priority Issues
1. Assignment Grading
1. Teacher Account should be able to accept new students in course
1. Complete Tagging Feature
1. Changing LaTex textbox to multi-purpose instruction textbox?
  - Need to consider other modifications to the output:  With the multi-purpose box, we will need to implement page render functions for display.
    * From the [MathJax Examples Page](https://cdn.mathjax.org/mathjax/latest/test/examples.html), we will need [display the page AFTER math is typeset functions](https://cdn.mathjax.org/mathjax/latest/test/sample-all-at-once.html) implemented on our output.  _(right click to view the source code)_


&nbsp;

&nbsp;

_____

## Questions
* How long is our google account good for?
* What are we going to call our bonus feature?
* Are there any objectives we can cut to make our development more feasible? 
