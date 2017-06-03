### Welcome to the locker-rental wiki!

This program allows us to rent out lockers to the students in our library. It works in conjunction with our library system, Alma. The user ID may be the student's network username or their college alpha-numeric ID. The "Assign Locker" button runs a script that records the rental information to MySQL and uses Alma REST API to post a note about the rental in the student's Alma account. Please see "The database backend" page for the schema of the MySQL tables.

When a student is done with a locker, we select the locker (students may rent out multiple lockers), enter the user's ID, and record the refund amount. You'll notice that there is a refund option for the return, but not for a fee for the assignment. That's because we always charge $5, then give a refund based on whether the student had the locker for one or two semesters. The 'Return Locker' runs a script that records the return information to MySQL and creates a new note in Alma via the API.

This is what the index.html page looks like with the database back-end: 

![What The Page Would Look Like](https://github.com/sydowl/locker-rental/blob/master/images/LockersWebPage.png)