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


## 3.  Permissions / Authentication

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


## 2.  Primary Feature:  Math Interfaces 
* Exists on the Instructor and Student Accounts for input  
_Click one below to view_
 * **[Instructor Math Interface](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)**
   - will have the ability to create and edit problems
 * **[Student Math Interface](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d3)**
   - will have the ability to submit an answer to these problems which will be tested for accuracy

* These buttons and will insert Latex into a visible textbox
* When the Latex in the data textbox changes, a preview is (re)generated
* Python functions should be implemented to scrub any data that will be inputted into the database

----

## 4. Features by Account Type

* **Instructor**
 * Have the following access over associated students:
  * Assign Work
  * View Progress
  * Modify associations (when the student joins/leaves the class)
  * Modify (specific) student information
       * Grade and leave feedback on student work
       * Manually modify grades/assignments/due dates/etc.
  * Upload Assignments 
  * Tagging
       

* **Student**
 * Account screens should have the ability to:
  * View previous, current, and assigned work
  * View grades and instructor feedback from previous assignments
    * Include a link to email the instructor
    * Start/Complete Assignments
    * Enrol in a course


* **Admin**
* has the ability to perform the following functions on accounts and data:
  * All functionality of instructor/student included
  * Create
  * Manipulate (Associate)
  * Remove

----

## 5. Devices and Browsers
* All screens of the application should be tested on the following following devices and browsers:
 * PC's
 * Macs
 * Firefox
 * Chrome
