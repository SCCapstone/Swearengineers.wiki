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

### Login Screen
*  **[View the login screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#c)**
* Characteristics
 * Password characters that are never visible
 * Python functions should be implemented to scrub any data that will become a query on database
 * A maximum amount of login attempts over a time-frame
 * Ability to create account
 * An email link to the administrator or appropriate tech response

### Other Permissions / Authentication
* Problems assigned through a given Instructor Account can only be viewed by:
 * Admin
 * Associated Student
 * Instructor

* Students cannot see each-other's work or answers

----

## 4.  Primary Feature:  Math Interfaces 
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

## 5. Other Features
Instructor accounts have the following access over associated students:
       * Assign Work
	* Upload Assignments 
	 * Tagging
       * View Progress
       * Modify associations (when the student joins/leaves the class)
	* Modify (specific) student information
       * Grade and leave feedback on student work
       * Manually modify grades/assignments/due dates/etc.
       

6.  Student Account screens should have the ability to:
       * View previous, current, and assigned work
       * View grades and instructor feedback from previous assignments
       * Include a link to email the instructor
       * Complete/Start assignments
       * Enroll in a course

7.  A new user screen should include a drop-down menu to select a class (optional later join in)
       * The instructor must accept this request
       * Instructor accounts should be added by the administrator

8.  Admin account has the ability to perform the following functions on accounts and data:
       * All functionality of instructor/student included
       * Create
       * Manipulate (Associate)
       * Remove


9.  All screens of the application should look appropriate on the following devices:
        * PC's
        * Macs
