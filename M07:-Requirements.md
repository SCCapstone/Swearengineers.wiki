## Table of Contents

* **[Data Store](#a)**
* **[Authentication Screens](#b)**
  - [Login Screen](#b1)
  - [New User Screen](#b2)
* **[General User Permissions](#c)**
* **[Student Account Features](#d)**
  - [Home Screen](#d1)
  - [Assignments Screen](#d2)
  - [Problem Screen](#d3)
* **[Instructor Account Features](#e)**
  - [Home Screen](#e1)
  - [Assignments Screen](#e2)
  - [New / Edit Problem Screen](#e3)
* **[Admin Account Features](#f)**
* **[Device and Testing Specifications](#g)**
  - [Devices](#g1)
  - [Browsers](#g2)
  - [Aspect Ratios](#g3)
  - [Test Accounts](#g4)

&nbsp;

----
&nbsp;

# Data Store <a name="a"/>
* **[General Google Data Store Info](https://en.wikipedia.org/wiki/Data_store)** 
* **[Our Detailed Design](https://drive.google.com/file/d/0B8-jfl0WyRlLZGo2Z1ZMbk5BUTg/view)**
* **[Test Account Requirements](#g4)**

&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# Authentication Screens<a name="b"/>

### [Login Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#c)<a name="b1"/>
* Password characters that are never visible
* Python functions should be implemented to scrub any data that will become a query on database
* A maximum amount of login attempts over a time-frame
* Ability to create account
* An email link to the administrator or appropriate tech response

### New Student Screen<a name="b2"/>
 _To be added at a **later** date_
* Include a search for class feature
* The instructor must accept a request to join a class within a time-frame
    - Two weeks?  A month?
* Instructor accounts **must** be added by the administrator

&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# General Permissions<a name="c"/>

### Admin permissions are defined in the **[Admin Section](#f)**.

### Instructor Permissions
* Problems assigned through a given Instructor Account can only be viewed by:
 - Admin
 - **Associated** Students
* Instructor accounts have following access over **only** their _associated_ students:
 - Add / remove students from their class
 - Assign work
 - Modify any grades, assignments, and due dates
 - View work in progress
 - Leave feedback
 - Tagging

### Student Permissions
* Only have access to their own information
* Must **not** have access to answers loaded by the application _or any other information stored in the data store_


&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# Student Account Features<a name="d"/>

### [Student Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d1)<a name="d1"/>
* Central Content should be class selection
 - Selecting a class will take the student to that class's Assignment Screen
* Under each class will be a summary of 3 next pending assignments 

### [Student Assignments Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d2)<a name="d2"/>
* Selecting a pending assignment should take the student to the problem screen and start the assignment
* All previous and pending assignments for a class can be viewed from this page
 - A due date should be displayed for pending assignments
 - Once an assignment is completed, the completed time and grade should be displayed
 - If an instructor leaves feedback about an assignment, there will be a link for the student to click
* Instructor info section at top _ including an email link for questions_
* Navigation link to return Home

### [Student Problem Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d3)<a name="d3"/>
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

# Instructor Account Features<a name="e"/>
### [Instructor Home Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e1)<a name="e1"/>
* For each class the following options should be listed:
  - Assignments
    + Forwards to the Assignments page for a particular class
  - Student Progress
    + **A page will be added later to View / Modify Grades for all students**
  - Student requests for enrollment to the class

### [Instructor Assignments](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e2)<a name="e2"/>
* For each assignment, the following options should be listed:
  - Clicking an Assignment Title should forward to the edit problems screen
  - Clicking on the due date should allow the instructor to change the due date
  - An option to delete the Assignment should be in place with a confirmation
  
### [Instructor New / Edit Problem](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)<a name="e3"/>
* [C.R.U.D. Functionality](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)
* Buttons and will allow the insertion of Latex into a visible textbox
  - When the Latex in the data textbox changes, a preview is (re)generated locally
* Python functions should be implemented to scrub any data inputted into the database
* Navigation Buttons at Bottom of the Screen
  - Next
  - Previous
  - Complete


&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# Admin Account Features<a name="f"/>

### [Control Screen](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#f2)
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

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>

------

&nbsp;

# Device and Testing Specifications<a name="g"/>

### Testing Devices<a name="g1"/>
 * PC
 * Mac
 * iPad

### Browsers<a name="g2"/>
 * Chrome _webkit_
 * Firefox _moz_

### Aspect Ratio<a name="g3"/>
* Testing for Tablets and PCs
  - Range:  4:3 - 16:9

### Test Accounts<a name="g4"/>
1. Admin
2. Instructor A
3. Student Associated only with Instructor A
4. Instructor B
5. Student Associated only with Instructor B

&nbsp;

<p align ="right"><a href="/SCCapstone/Swearengineers/wiki/M07:-Requirements"><i>^ table of contents</i></a></p>