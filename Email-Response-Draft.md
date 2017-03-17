# Hi, again!

I'll try to answer all your questions, but I'm changing the numbering system
a little.  I'm trying to establish what you feel is most important, so we get
these things done first.  There were some items omitted on your last email.
Feel free to change the order here; add and remove.

### 1. Courses
  - Our instructor had a question about this:  Is this something you will need?
  - What you should realize is that without it, the list of quizzes will be
    unfiltered.
      + If each instructor has one quiz and there are 100 instructors,
        students will need to go through 100 quizzes to find the one they should
        take or rely solely on an email.
  - I'm assuming you want this, because I believe you noted that you would like
    the instructor to add the student.  Without a course, what are you adding
    them to?  Maybe an email list?
  - Emailing quizzes is a possibility, however, we need to make the login direct
    accordingly.
      + Right now, if you are not logged in and you email a quiz URL, the app
        will direct you to the login and then direct you to the home page.
      + This will need to be changed.
      + If you are logged in, and you email a quiz link, it will work correctly.
  - Instructors can already see the resulting grades from anyone that has taken
    their quiz from the "My Quizzes" page.

### 2. Difficulty Level
  - You asked if questions for students could appear one at a time:
    + This is what was implied by our original email when we wrote "dynamically
      generated".
  - A graded quiz, however, was planned to be one page.  This graded quiz would
    appear the same for the instructor and the student (as it does now).

### 3. Answer String Comparison
  - You asked how libraries work, I'll try to give you a basic idea:
    + When I create a C program, it will add and multiply, but will not do trig.
    + If I add one line of code to include the standard math library, I can get
      the result of the sine function.
  - Here, we are trying to compare math strings and we are using python.
  - This is outside the domain of the standard library, but programmers have
    written libraries for this purpose.
  - The library we are currently testing is called SymPy.  I've put links to
    some general information as well as a wolfram-alpha-type project
    written using the library:
      * [www.sympy.org](www.sympy.org)
      * [http://gamma.sympy.org](http://gama.sympy.org)
        + [actual gamma library code](https://github.com/sympy/sympy_gamma)

### 4. Students can see the solution with their grade
   - Letting students see the correct answer should be a quick fix, but it wasn't
     implemented because we were unsure if that's what you wanted.

### 5. Orderable Problems
   - It's noted you need the quiz items to be orderable, as opposed to random.
     We just wanted to confirm this before moving forward.

### 6. Latex on the Solution Field on the Create Problems page
   - This is something that we will need to use the sympy library for again.
   - We haven't completed any research into finding the correct library function
     to accomplishing this, but it _should_ be something we can do.

### 7. Problem Formatting Options
   - When you let the application accept code ( as in an html tag like "br" )
     it opens the application up to allowing people to people being able to
     insert the "script" tag as well.  Which is generally something you do not
     want on the website (to have users be able to send malicious scripts).
   - [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
     is probably a better option, but more research will have to be done to find
     exactly what will be best for your site.

