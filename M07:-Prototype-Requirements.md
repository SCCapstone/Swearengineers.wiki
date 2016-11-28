# Semester Prototype

#### Click the **numbered** elements to view an associated image
#### ~~Crossed off~~ elements may be re-added, time permitting
#### [View the Full Requirements Document](https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements)


----

&nbsp;

### [1.  GOOGLE CLOUD DATA STORE](https://cloud.google.com/datastore/docs/concepts/overview)
* Data Store tables created as defined in the **Milestone 8: [Architecture Document](https://drive.google.com/file/d/0B8-jfl0WyRlLZGo2Z1ZMbk5BUTg/view)**

* A minimum of two test users will be created
  - Admin _(with Instructor Controls)_
  - Student

&nbsp;

### [2.  LOGIN SCREEN](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#c)
* Password characters that are never visible
* ~~Python functions should be implemented to scrub any data that will become a query on database~~
* ~~A maximum amount of login attempts over a time-frame~~
* ~~Ability to create account~~
* ~~An email link to the administrator or appropriate tech response~~
* ~~Recover information~~

&nbsp;

### [3.  HOME SCREEN](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#d1)
* This screen is basically a class selection screen -- a gateway to the assignment screen for a particular class

&nbsp;

### [4.  MATH INTERFACE](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e4)
#### _For Prototype, only a handful of basic math functions will be usable_
* This screen will become the following two _(on each respective account)_:
  - **Instructor New / Edit Problem Screen**
  - **Student Problem Screen** 
* Buttons and will insert Latex into a visible textbox
* When the Latex in the data textbox changes, a preview is (re)generated
* ~~Python functions should be implemented to scrub any data that will be inputted into the database~~

&nbsp;

### [5.  INSTRUCTOR ASSIGNMENT SCREEN](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#e2)
* Assign Work
* Start A New Assignment
* Create Problems to assign _(using math interface noted above)_
* View Student Progress
- [x] Modify grades, assignments, and due dates
* ~~Modify associations (when the student joins/leaves the class)~~     
* ~~Leave feedback on student work~~
* ~~Upload Assignments~~

&nbsp;
       
### 6.  [ADMIN CONTROL SCREEN](https://github.com/SCCapstone/Swearengineers/wiki/M06:-Detailed-Design#f2)
* Given the following permission controls on accounts and data:
  - Create
  - Manipulate (Associate)
  - Remove
* All functionality of **instructor** ~~and student~~

&nbsp;

### Additional Requirements Info in the [Full Requirements Document](https://github.com/SCCapstone/Swearengineers/wiki/M07:-Requirements)