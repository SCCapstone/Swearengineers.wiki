## Selenium
_The tool that we decided on using to test our web application is Selenium. It is great for testing all different kinds of languages, such as the python language we decided on using.  In order to run the tests through different add ons were needed for each different web browser to test them. So, for example to run it on Google Chrome browser, the driver that was needed to run it was called chromedriver._

<br>

### **[View Our GitHub Testing Folder]( https://github.com/SCCapstone/Swearengineers/tree/master/TestActions)**

<br>

----

## **Behavioral Testing**
###1. Log in
* Completed using Selenium with [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)
* A loop that logs into the app


###2. Adding Problems
* Completed with the [Selenium Firefox Addon](https://addons.mozilla.org/en-us/firefox/addon/selenium-ide/)
* This tests the MathJax display library
* With more problems, we have a better idea of page load time behavior

### [Results](https://github.com/SCCapstone/Swearengineers/blob/master/TestActions/firefox_create_problem_test/test_results.txt):
####**150 problems were successfully added to the site's "My Problems"** page
* MathJax load time is slower, but it's not significant with only 150
* Will add more problems and create a more diverse test


<br>

----


## Unit Testing
* We are in the process of creating / acquiring a math function comparison library
  - This class will compare the equalities like functions such as **x+1 vs 1+x**
* Because most of the work we currently have completed revolves around the interface and templates, we currently have no unit test to complete at this time.
* We plan to add unit tests as we move forward

<br>
<br>