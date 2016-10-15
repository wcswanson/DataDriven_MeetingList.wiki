#Meeting List Project History and Summary
##Background:
Upon hearing about what it takes to update meetings that meet on a regular basis and what it takes to print the list, it sounded like work. After seeing what the html page looked like, it was clear why it was not updated regularly. Also, I was disappointed to find out that the printed version was not the same as the web version. My question was why the one responsible for the meeting list did not update the website and why was the meeting list on the website not used for printing the meeting list? With a little courage and a little freedom, I decided to use the tools I know to develop a page to display the meetings and a page to update the meetings. 

The website for the group is hosted on a Unix box and the tools that I know can only be hosted on a Windows box. The ‘iframe’ makes it possible to view a page on the Unix box as though it is part of the same web page. Taking what I know, I decided to go for it. After getting this to work on an IIS server, I hope to find and learn the tools to host the same functionality on a Unix box. 

This project results with this screen:

![Meeting List](https://github.com/wcswanson/DataDriven_MeetingList/blob/master/doc/MeetingListView.png)

##Compact Database
Since I am familiar with SQL Server, I decided to try the compact database. As I started the research on the compact database. SQLite appeared on the radar. So I decided to try it. 

A desktop app was written to display and update the database. Then I was able to create a website with this database and have it working on my IIS server. But when I uploaded it to WinHost, it would not run. 

To complete this section, I made the mistake of not recording the server error, so I went back to the code that caused the error. I first attempted to use a dataset which works great for the desktop apps. But when I tried to use the dataset within asp.net, the parser error was raised:

    `Parser Error Message: Failed to generate code. Exception of type 
    'System.Data.Design.InternalException' was thrown.

    Line 1:  <?xml version="1.0" encoding="utf-8"?>`