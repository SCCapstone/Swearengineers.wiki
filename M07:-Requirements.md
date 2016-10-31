## Table of Contents

* [Database / Permissions / Authentication](#a)
  - [Database](#a1)
  - [Login Screen / New User Screens](#a2)
  - [General](#a3)
* [Student Account Features](#b)
  - [Home Screen](#b1)
  - [Assignments Screen](#b2)
  - [Problem Screen](#b3)
* [Instructor Account Features](#c)
  - [Home Screen](#c1)
  - [Assignments Screen](#c2)
  - [New / Edit Problem Screen](#c3)
* [Admin Control Screen](#d)
  - [Admin Control Screen](#d1)
* [Device and Testing Specifications](#e)
  - [Devices](#e1)
  - [Browsers](#e2)
  - [Aspect Ratio](#e3)


----

# Database <a name="a"/>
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



* Have the following access over **only** their associated students:
 * Assign Work
 * View Work Progress
 * Modify associations (when the student joins/leaves the class)
 * Modify (specific) student information
  * Grade and leave feedback on student work
  * Manually modify grades/assignments/due dates/etc.
 * Upload Assignments 
 * Tagging

&nbsp;

<p align ="right"><a href="https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# Student Account Features<a name="b"/>

### [Student Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d1)<a name="b1"/>
* Central Content should be class selection
 - Selecting a class will take the student to that class's Assignment Screen
* Under each class will be a summary of 3 next pending assignments 

### [Student Assignments Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d2)<a name="b2"/>
* Selecting a pending assignment should take the student to the problem screen and start the assignment
* All previous and pending assignments for a class can be viewed from this page
 - A due date should be displayed for pending assignments
 - Once an assignment is completed, the completed time and grade should be displayed
 - If an instructor leaves feedback about an assignment, there will be a link for the student to click
* Instructor info section at top _ including an email link for questions_
* Navigation link to return Home

### [Student Problem Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d3)<a name="b3"/>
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

&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>
------

&nbsp;

## Instructor Account Features<a name="c"/>
### [Instructor Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e1)<a name="c1"/>
* For each class the following options should be listed:
  - Assignments
    + Forwards to the Assignments page for a particular class
  - Student Progress
    + **A page will be added later to View / Modify Grades for all students**
  - Student requests for enrollment to the class

### [Instructor Assignments](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e2)<a name="c2"/>
* For each assignment, the following options should be listed:
  - Clicking an Assignment Title should forward to the edit problems screen
  - Clicking on the due date should allow the instructor to change the due date
  
### [Instructor New / Edit Problem](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)<a name="c3"/>
* Buttons and will allow the insertion of Latex into a visible textbox
  - When the Latex in the data textbox changes, a preview is (re)generated
* Python functions should be implemented to scrub any data inputted into the database


&nbsp;

<p align ="right"><a href="https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

## Admin Account Features<a name="d"/>

### [Control Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#f2)<a name="d1"/>
* Screen allows for search by category:
  - Instructor
  - Class
  - Student
* Search results grant permission to preform the following functions on accounts and data:
  - Create
  - Manipulate (Associate)
  - Remove
* The functionality of instructor and student account types is included

&nbsp;


<p align ="right"><a href="https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

## Device and Testing Specifications<a name="e"/>

### Devices<a name="e1"/>
* All screens of the application should be tested on the following following devices and browsers:
 * PC's
 * Macs

### Browsers<a name="e2"/>
 * Chrome _webkit_
 * Firefox _moz_

### Aspect Ratio<a name="e3"/>
* Testing for Tablets and PCs
  - Range:  4:3 - 16:9

&nbsp;

<p align ="right"><a href="https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>