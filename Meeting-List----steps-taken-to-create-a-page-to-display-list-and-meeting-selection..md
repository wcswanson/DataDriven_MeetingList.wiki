#Meeting List -- steps taken to create a page to display list and meeting selection.
##Create the SQL Server database:
* Create a table for day of week so that the results can be sorted by day of week.
* i.e. Sunday 0
*      Monday 1
*      Tuesday 2...
* Do the same for time 
* Create the Meetinglist Table using the id for time and day.
* Create a view that will select the distinct town from the meeting list for the filter selection.
* Create the stored procedure that will product a csv file which consist of the name of the day, time i.e. 6 am (not the time id) and human readable information for export.

##Visual Studio
* Start and empty web page project
8 In the web.config file add the connection string to the server and database.
* Create 2 section or div for table and gridview.
* For the filter add a table with 3 columns and 2 rows.
* Columns: Day of Week    Time    Town    Get
* dropdownlist    dropdownlist    dropdownlist    linkbutton
* Create SQLDataSource for each of the dropdownlist.
* From the toolbox, drag a gridview into the 2nd section or div.
* Create the SQLDataSource from the smart tag on the gridview.
* Test your work by running the project.
* Back at the gridview, edit the columns to change the day to an item template. Delete the label and add a dropdownlist. Use the same SQLDataSource used in the table. 
* Do the same for the time column.
* Add code for the linkbutton.
* Add code for the page load to select a day of the week. 
* '-' means all days, all times, and all towns.
* Add code for export.
* To view the code check out the files in the code section.
