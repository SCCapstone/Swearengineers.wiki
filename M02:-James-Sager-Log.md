<br>

### [jeSager's Version of the WebApp](https://math-quizzes-jesager.appspot.com/) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [jeSager's branch](https://github.com/SCCapstone/Swearengineers/tree/jeSager)

<br>

----
## 28 April
* Died
<br>

![](http://astoriedcareer.com/rip.gif)


<br>

----
## 10 - 17 April
### Closed several issues related to RC1
* [Issue #54 design-placement](https://github.com/SCCapstone/Swearengineers/issues/54)
* [Issue #72 settings page error redirect](https://github.com/SCCapstone/Swearengineers/issues/72)
* [Issue #75 jquery linking over https](https://github.com/SCCapstone/Swearengineers/issues/75)
* [Issue #76 crash with no quiz](https://github.com/SCCapstone/Swearengineers/issues/76)
* [Issue #78 Sympy Compare](https://github.com/SCCapstone/Swearengineers/issues/78)
* [Issue #80 Sympy Compare](https://github.com/SCCapstone/Swearengineers/issues/80)
* [Issue #81 Sympy Compare](https://github.com/SCCapstone/Swearengineers/issues/81)




<br>

----
## 1-10 April
### Issues and features as Noted in preparation for RC1 Release
* Implemented User Account Types
  - Created Screen for Teachers to Add Students
  - Added 'assign quiz' button that will release a quiz to students
* Worked with JP's Courses and implemented them with Account Types
  - added course selection menu to the fixed navbar
* Added all quiz problems to the Edit Problem page so that problems can be ordered in the future
  - enabled delete from problem creation page
  - enabled edit from problem creation page
* Currently working to enable the viewing of quiz results within the new feature-set

<br>

----
## 8-15 March
### Bug fixes with Issue Number
* [Created bootstrap alert that stops Python response #53](https://github.com/SCCapstone/Swearengineers/issues/53)
* [Changed js alert to embedded bootstrap one #52](https://github.com/SCCapstone/Swearengineers/issues/52)
* [Fixed dropdown label issue #51](https://github.com/SCCapstone/Swearengineers/issues/51)
* [Fixed Space issue from both input and all output fields #48](https://github.com/SCCapstone/Swearengineers/issues/48)
* [Fixed broken app index #49](https://github.com/SCCapstone/Swearengineers/issues/49)
### Beta Email
* Created a beta email draft for review
* Sent 3-15-17
### Austin's Update
* Tested Austin's sympy update locally
* Deployed it on the jesager test server


<br>

----
## 3 March
### Beta Release
* Made json object from alerts that were previously showing the grading output
  - json is currently stored in the python Grades class
* Used json to render __sane__ output from quiz submission
* Made output always available to the student and teacher through their respective screens
  - teacher: MyQuizzes
  - student: Home (grades)
  - Links from these tables are currently urlsafe keys to the grades object
* Added a Help page with basic info
* Waited for someone else to do something the night spring break started
  - Died

<br>

----

## 1 March
### New Quiz Query
* Separated different account types by creating a new quiz query
  - Random users cannot edit or view the answers for quizzes they have not created now




<br>

----

## 25-27 February
#### Preparing for Beta Release
* Worked with Python and JS to get the quiz selection dropdown working correctly on the site
  - Enables quiz selection when creating a problem
  - Enables quiz selection when searching for problems
  - Enables quiz selection when taking a quiz
* Worked with Python and Django templates to begin the grading
  - Mostly worked on getting user info into the python so it can be managed
  - Grades can be determined only by exact match
  - Grades and totals are currently being sent by alerts
* Made a Ajax testing page that dumps the database
  - Not sure if it's something we're going to use at this time
  - Keeping options open

#### Managing Repos, Etc
* Spent a couple hours getting everything that the group was working with was the correct - updated version
  - Updated the Testing Branch with personal
  - Merged other Branches together
* Updated logs



<br>

----

## 13 February
#### Updated issue comment sections with my progress

* **[Database Issue Progress](https://github.com/SCCapstone/Swearengineers/issues/33)**
  - Create Quiz Button with Modal Dialogue
  - Quiz Filter Dropdown
  - Take a Quiz Page
* **[Search Issue Progress](https://github.com/SCCapstone/Swearengineers/issues/31)**
  - Quiz Search Filter
* **[Password Issue Progress](https://github.com/SCCapstone/Swearengineers/issues/32)**
  - Change Password Modal Dialogue



<br>

----

## 12 February
#### **[Database Feature Issue #33](https://github.com/SCCapstone/Swearengineers/issues/33)**
* Working explicitly with the js and python for dropdown post / query for the quizzes db object that will be on each page of the site.

<br>

----


## 7 February
* Reorganized site code and cleaned up the code
* Added meta tags
* Started work on **[Database Feature Issue #33](https://github.com/SCCapstone/Swearengineers/issues/33)**
* Created New Personal Testing URL and Branch

### [math-quizzes-jeSager](https://math-quizzes-jesager.appspot.com/) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [jeSager's branch](https://github.com/SCCapstone/Swearengineers/tree/jeSager)

<br>

----

## 3 February
#### Milestone 12:  Testing
* Reviewed our progress
* Added another test adding 150 problems
* Helped Nate edit the Milestone Wiki

&nbsp;

&nbsp;

------


## 1 February
#### Meeting with Dr.Vidal about Testing
* We do not have anything to Unit test at this time
* We are focusing on Behavioral Tests for Milestone 12

&nbsp;

&nbsp;

------


## 30 January
#### Behavioral Testing
* Reviewed testing platform and attempted test that created problems
* Group meeting, discussed client email and other issues

&nbsp;

&nbsp;

------

## 25 January
#### Started work on Tag Search Issue 31
* Documented in [issue comment section](https://github.com/SCCapstone/Swearengineers/issues/31)
* Search has been made global
* Still needs adjustment for when DB size increases

&nbsp;

&nbsp;

------

## 23 January
#### First Group Meeting:
* Discussing group goals for the month before Beta release
* Worked on [goal sheet](https://github.com/SCCapstone/Swearengineers/wiki/February-Meeting)
* Assigned issues from goal sheet after meeting


&nbsp;

&nbsp;

------
## 18 January
### First Meeting with Dr.Vidal
* Overview of testing Milestone

&nbsp;

&nbsp;

------
<h1 align="right"><b>FALL 2016</b></h1>

<br>

## 6 December
### Updates

* Changed the login page and how it works with the rest of the app.
* Deployed Austin's changes to the password fields

_Time was running out and I didn't get all the updates completed that I was trying to implement._

&nbsp;

&nbsp;

------
## 28 November
#### CSS UPDATES:
* Fixed template wrapper to extend ummm 92% vertical height
* Minor changes made to inProblem css to work with js

#### JS UPDATES:
* Added script tags where possible
  - the original '$${' notation works, but the characters and latex are sometimes visible on page load
  - using script tags where possible avoids this problem
* Improved the math button load function
  - the function wasn't too bad, BUT currently, the page is being reloaded for every click of save.
  - the math buttons now appear umm 350 ms after page load.
  - without the function, the default mathjax load is a bit bouncey.

#### DATASTORE INDEX FIX:
* Datastore's indexes were not being updated.
  - Spent a couple hours digging through the documentation to find the appropriate lines to fix the issue:
```
        gcloud preview datastore cleanup-indexes ../Swearengineers/index.yaml
        gcloud preview datastore create-indexes ../Swearengineers/index.yaml
        gcloud app deploy ../Swearengineers/index.yaml ../Swearengineers/app.yaml
```

&nbsp;

&nbsp;

------
## 24 November
### Worked with JP's StoreProblems Branch
* re-implemented css fix that keeps inProblems css separate
* added smooth load for mathjax buttons
* updated master with JP's branch

#### notes:  next fix should prevent inProblems.html from loading each "save"




&nbsp;

&nbsp;

------
## 15 November
### Updated Repo with Problem Page
* js
  * MathJax
  * Delays to refresh live display
  * Created menu with buttons that **insert LaTeX**
    * html / css / etc


&nbsp;

&nbsp;

------
## 12 November
### Programming
* Working with Mathjax and js

&nbsp;

&nbsp;

------
## 6 November
### Client Questions
* Answered some client questions regarding the platform via email.

### Local Data Store Testing

###[Math Features](https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements#e3)
* Working with **[MathJax](https://www.mathjax.org/)**


&nbsp;

&nbsp;

------
## 31 October
### Resolved [Issue 11](https://github.com/SCCapstone/Swearengineers/issues/11) with [Milestone 8 - Architecture](https://github.com/SCCapstone/Swearengineers/wiki/M08:-Architecture)
* Added images of the PDF and Download Link from Github (as opposed to google docs)

### Sent email update to client
### Completed Milestone 9: Source Control
* Updated index.html file
* Added my name to helloworld.py
* Ran the app locally
* Uploaded to github


&nbsp;

&nbsp;

------
## 30 October
### Resolved 4 Issues with Milestone 7:  [Requirements Document](https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements)
* **[Issue  7](https://github.com/SCCapstone/Swearengineers/issues/7):  Link to Design Images**
* **[Issue  8](https://github.com/SCCapstone/Swearengineers/issues/8):  Add Details**
* **[Issue  9](https://github.com/SCCapstone/Swearengineers/issues/9):  Instructor New / Edit Problem**
* **[Issue 10](https://github.com/SCCapstone/Swearengineers/issues/10):  Link to Images and Data Store Info**

#### Spent some time reorganizing the wiki
#### Notes: Team talked about meeting on Sunday _( as well as current Tuesday meeting )_

&nbsp;

&nbsp;

------
## 23 October
### Google Cloud Platform Testing
* Ran demo "Hello Worlds" app
  * plural in case aliens are watching, of course
  * this was done from the google web interface
    * web editor
    * web terminal emulator
    * step-by-step instructions from google
* Ran google's guestbook demo web app locally and on the server
  * Followed Google's overview of the application
  * wondered who's going to pay for this junk
* Tested a boostrap menu implementation with the current color palette


&nbsp;

&nbsp;

------
## 22 October
### Resolved [Issue 4](https://github.com/SCCapstone/Swearengineers/issues/4) with Milestone 5 - Rough Design
* **Fix:  labeled, flipped, and improved quality of images.**
* **[View on Google Gocs](https://drive.google.com/file/d/0B6a3seduz_OYLUJISzBfS05UbkU/view?usp=sharing)**

&nbsp;

&nbsp;

------
## 18 October
### Draft of the UML / Architecture Milstone 
####[View on Google Docs](https://drive.google.com/open?id=0B8SFSFCE10tNeDFXeFdNOHF1d28)

&nbsp;

&nbsp;

------
## 17 October
### Resolved [Issue 6](https://github.com/SCCapstone/Swearengineers/issues/6) with Milestone 6 - Detailed Design
### Fix:  Created "Instructor New / Edit Question Screen" for the Detailed Design Milestone
### [View the Image](https://cloud.githubusercontent.com/assets/21075174/19531997/dc19c58c-9607-11e6-9429-dac22fa43863.png)

&nbsp;

&nbsp;

------
## 10 October
### Resolved [Issue 5](https://github.com/SCCapstone/Swearengineers/issues/5) with Milestone 6 - Detailed Design
#### Added
* Page links
* Aspect ratio
* Color Palette
* Text Descriptions
#### View the changes [here](https://github.com/SCCapstone/Swearengineers/wiki/Milestone-6:-Detailed-Design)

&nbsp;

&nbsp;

------
## 4 October
### Draft of Milestone 7 Final Requirements Document
* [View current version](https://github.com/SCCapstone/Swearengineers/wiki/M7:-Requirements)
* Almost **DIED** in a hurricane attempting to get to group meeting after not sleeping for two days.
* Emailed client just to keep contact.

&nbsp;

&nbsp;

------
## 27 September
### Milestone 6: Detailed Design
* Created a [Batch Upload Screen](https://cloud.githubusercontent.com/assets/21075174/18895843/c70dda80-84ea-11e6-8164-3e2d0063f38e.png) using a design program.
### Meeting Notes:
* The group decided on using Python to access the web app database.
* The group decided on the Google Framework.

&nbsp;

&nbsp;

------
## 21 September
### Milestone 5 - Rough Design
* Drew a [Batch Upload Screen](https://github.com/SCCapstone/Swearengineers/wiki/Milestone-5:-Rough-Designs#6) on scratch paper provided by Matthew.

&nbsp;

&nbsp;

------
## 13 September
### Skype meeting with client
  * Client presented a [project vision](https://onedrive.live.com/view.aspx?resid=957F414536BFEDE5!67864&app=OneNote&authkey=!APIXSqK4m7JT8y0)
  * Web app interface was decided upon
### Worked with Nate on the [Project Description](https://github.com/SCCapstone/Swearengineers/wiki) wiki page that was moved to the home page.


&nbsp;

&nbsp;

------
##11 Sept
### Emailed client to address several concerns
* __Security and Security Cost__
  * Considering the cost of ssl certificates and web security
* __Batch Uploading Concept vs. Instructor Interface__
  * Which should we consider primary?
  * Which Should we work on first?
* __Client has not decided on a web or desktop app__
  * Attempted to set up skype meeting with client on Tuesday to resolve this
&nbsp;

&nbsp;

------
##6 Sept
### Reviewed introduction email I created on Sept 1 with team.

&nbsp;

&nbsp;

------
##3 Sept
### Created an email address for the client to respond to:  SwearEngineers@outlook.com
* This address will simply forward messages to the entire team and make things simpler for the client.
* Created an email signature for this address
* Team can access with pw: SCcapstone
&nbsp;

&nbsp;

------
##1 Sept
### Created first revision of a "introduction email" for the client:  [HERE] (https://github.com/SCCapstone/Swearengineers/wiki/M04:-Introduction-Email)
* The new Wiki page (markdown) will be able to be inserted into email with a browser extension.
&nbsp;

&nbsp;

------
##30 Aug
* First meeting and first fun.
&nbsp;

&nbsp;

------