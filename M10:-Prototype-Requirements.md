Milestone 10: Prototype Requirements:

SwearEngineers
*** Final Draft must include Detailed Design png files ***


1.  Database Initialized
       * A minimum of 2 test users have been created for testing and can log on
           1. Admin    
           2. Student   

2.  A login screen to be created has the following features:
       * Password characters that are never visible
       ~~* Python functions should be implemented to scrub any data that will become a query on database~~    
      ~~* A maximum amount of login attempts over a time-frame~~      
      ~~* Ability to create account~~    
      ~~* An email link to the administrator or appropriate tech response~~     
      ~~* Recover information~~    

3.  A Math Interface Exists on the Instructor and Student Accounts for input
       * These buttons and will insert Latex into a visible textbox
       * When the Latex in the data textbox changes, a preview is (re)generated
       * For Prototype, only a handful of basic math functions will be usable
       ~~* Python functions should be implemented to scrub any data that will be inputted into the database~~

4.  Instructor accounts have the following access over associated students:
       * Assign Work
       * Create Assignments assembled from problems to assign 
	* Upload Assignments 
	 * Tagging - Instructors will be able to 'tag' uploaded problems with labels such as Quiz1 or Homework3 
                     that allows them to be grouped together more easily.
       * View Progress     
       ~~* Modify associations (when the student joins/leaves the class)~~     
	* Modify (specific) student information
       * Grade and leave feedback on student work
       * Manually modify grades/assignments/due dates/etc.
       
5.  Admin account has the ability to perform the following functions on accounts and data:
       * All functionality of instructor/student included
       * Create
       * Manipulate (Associate)
       * Remove

