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

No matter what I tried I could not find a solution nor could I find anything in the .xsd file that caused the parser error.

Being stubborn, I started another project that consists of a simple web page to display the data from the gridview using a SQLDataSource instead of a dataset.  This was quick to write and quick to work. So I tried moving it to my server and it failed. The program failed for the .Net Framework Provider could not be found. The System.Data.SQLite.dll is in the bin file and then SQLite database file is in the App_Data folder. 
The DbProviderFactories was in place:

    '<system.data>
      <DbProviderFactories>
        <remove invariant="System.Data.SQLite"/>
        <add name="SQLite Data Provider" invariant="System.Data.SQLite" description=".Net Framework Data Provider for       SQLite" type="System.Data.SQLite.SQLiteFactory, System.Data.SQLite" /> 
        </DbProviderFactories> 
     </system.data>'

The help on the SQLite mentioned that all the files need to run  SQLite should be local and not in the GAC etc. since it is designed to be deployed to other machines. After a long bike ride, I found the error in the connection string: providerName=”Devart.Data.SQLite” this is not the same as System.Data.SQLite. Och! The System.Data.SQLite.dll is in the bin folder, but not the Devart.Data.SQLite.dll.  Now I could get the data to display on my server, but when I tried WinHost server, I received the error: Exception Details: System.Security.SecurityException:  The cure was just a matter of adding <trust level="Full" /> to the <system.web> section of the web.config file. Now it works on WinHost. (I was just trying to get the error message for this section, not the solution.) 

##SQL Server

Web site template (vb) was used since I need to use security or the membership provider. The database was created with the time, day, and meeting list tables. A view is used to get the distinct names for the towns. The default page was created for all to view the meeting list. A folder ListUpdate was created to hold the page to be used for the inserts, updates and deletes. This is also used for the membership provider for security. The gridview is easy to use for the updates and deletes but not the inserts. To do the inserts, the required fields was place on a panel to be displayed when the add button is called. The insert was manually coded.
 
Adding the membership provider with in the website template was easy until it was published to WinHost. Then more challenges arose.

##Membership Provider (WinHost)
In setting up the Membership Provider on my own machine I ran into this error:

![Error](https://github.com/wcswanson/DataDriven_MeetingList/blob/master/doc/dbEngine8.PNG)

I could not get past this error. The link to the WinHost knowledge base file was broken. Tech support sent me the detail steps to follow to set up the membership provider. For some reason I did not find it from my web search. Following the steps through the wizard did the trick. The membership provider is now working on my local machine. 

But when opening the Manage.asxp page from the WinHost, the error is received:
 

