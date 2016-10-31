# Requirements Document
----

## 1.  Database 
* **[Google Datastore](https://en.wikipedia.org/wiki/Data_store)**
 * **[View detailed architecture](https://drive.google.com/file/d/0B8-jfl0WyRlLZGo2Z1ZMbk5BUTg/view)**

* A minimum of 5 test users have been created for testing
 * Admin
 * Instructor A
 * Student Associated only with Instructor A
 * Instructor B
 * Student Associated only with Instructor B

----


## 2.  Permissions / Authentication

* **Login Screen**
 *  **[View the login screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#c)**
 * Characteristics
  * Password characters that are never visible
  * Python functions should be implemented to scrub any data that will become a query on database
  * A maximum amount of login attempts over a time-frame
  * Ability to create account
  * An email link to the administrator or appropriate tech response


* Problems assigned through a given Instructor Account can only be viewed by:
 * Admin
 * Associated Student
 * Instructor

* Students cannot see each-other's work or answers


* New user screen 
 * Should include a drop-down menu to select a class
  * The instructor must accept this request
  * Instructor accounts should be added by the administrator

----


## 3.  Math Interface Feature
* Exists on the Instructor and Student Accounts for input  
_Click one below to view_
 * **[Instructor Math Interface](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)**
   - will have the ability to create and edit problems
 * **[Student Math Interface](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d3)**
   - will have the ability to submit an answer to these problems which will be tested for accuracy



----

## 4. Features by Account Type


### Student Account Features

#### [Student Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d1)
* Central Content should be class selection
 - Selecting a class will take the student to that class's Assignment Screen
* Under each class will be a summary of 3 next pending assignments 

#### [Student Assignments Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d2)
* Selecting a pending assignment should take the student to the problem screen and start the assignment
* All previous and pending assignments for a class can be viewed from this page
 - A due date should be displayed for pending assignments
 - Once an assignment is completed, the completed time and grade should be displayed
 - If an instructor leaves feedback about an assignment, there will be a link for the student to click
* Instructor info section at top _ including an email link for questions_
* Navigation link to return Home

#### [Student Problem Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d3)
* Students enter this screen from the assignment screen
* The screen will include
  - a next button to advance to the next problem
  - a previous button
* Once the end of the assignment is reached, the next button will be replaced by a complete button
* A problem number will be displayed in the format:  1 of 10
* Navigation Home or to Assignments Screen
* Buttons and will allow the insertion of Latex into a visible textbox
  - When the Latex in the data textbox changes, a preview is (re)generated
* Python functions should be implemented to scrub any data inputted into the database




### Instructor Account Features
#### [Instructor Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e1)
* For each class the following options should be listed:
  - Assignments
    + Forwards to the Assignments page
  - Student Progress
    + **A page will be added to View / Modify Grades for all students**
  - Requests for new enrolment to the class

#### [Instructor Assignments](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e2)
* For each assignment, the following options should be listed:
  - Clicking an Assignment Title should forward to the edit problems screen
  - Clicking on the due date should allow the instructor to change the due date
  
#### [Instructor New / Edit Problem](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)
* Buttons and will allow the insertion of Latex into a visible textbox
  - When the Latex in the data textbox changes, a preview is (re)generated
* Python functions should be implemented to scrub any data inputted into the database

----

* Have the following access over **only** their associated students:
 * Assign Work
 * View Work Progress
 * Modify associations (when the student joins/leaves the class)
 * Modify (specific) student information
  * Grade and leave feedback on student work
  * Manually modify grades/assignments/due dates/etc.
 * Upload Assignments 
 * Tagging
       



### Admin Features
* Account with the abilities to perform the following functions on accounts and data:
  * Create
  * Manipulate (Associate)
  * Remove
* Also, all functionality of instructor and student account types

----

## 5. Devices and Browsers
* All screens of the application should be tested on the following following devices and browsers:
 * PC's
 * Macs
 * Firefox
 * Chrome
