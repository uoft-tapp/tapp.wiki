The purpose of this document is to begin to design the instructor views.  We want to capture the instructor workflow, and ensure that the appropriate data is presented.



### Nav bar ###
Left side:
* Current Session (could be replaced by the current session name)
    * Positions
    * DDAHs
* Archive

Rationale: Instructors are most interested in the current session.  This is probably the most recent session.
     

### Default View ###

This is the view that you would see from the "Current Session" tab above.  It is also the view an instructor will see when they log in.

Title: Positions for Fall 2021  <- gives the name of the current session
Table of courses that the instructor is listed on for this session

Table fields
* Position should be clickable
* Title
* Start, End (Do we want these?)
* Coordinators
* Number of TAs with and assignment (offer?)
* Number of expected TAs
![](Images/instructors/positions-default.png)
### Position View ###

This is the view that you get to by clicking on a position.  Nav bar should be the same as above.

There are two tables in this view:

* **Assigned TAs:**

   * Fields: Last Name, First Name, email, utorid, hours, status of contract, DDAH

* **Applications:**  
   * same fields as above except the last three
   * additional field: other course(s) the TA has been assigned to for the session
   * include a selector to allow instructor to identify TAs they would like to work with.

Sidebar:
   * Export
   * Edit DDAH



