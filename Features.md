
# TogglTimeSheet Project Manual

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/logo.png "TogglTimeSheet Logo")




# What is Toggl Time Sheet?

Toggl Time sheet is a desktop application with functionality for formatting time entries from Toggl, using the users own specified working hours. The imported and formatted data can filtered and previewed, which can then be exported to .xlsx format.


# Technology

Toggl Time Sheet is built using maven, and JavaFX with Java 8.


#### Dependencies


**[ThreeTen](https://www.threeten.org/)** - Date and time API for Java


**[JToggl](https://github.com/unemployed-voodoo-family/jtoggl)**- JToggl is a thrid party Java wrapper for the Toggl API, originally created by[ bbaumgartner](https://github.com/bbaumgartner/jtoggl). TogglTimeSheet its own custom fork of JToggl


**[Gson](https://github.com/google/gson)**- Java library used to convert Java objects into their JSON representation.


**[Apache POI](https://poi.apache.org/)** - Java library that can read and write MS Excel files using Java, as well as creating exports.


**[TestFX](https://github.com/TestFX/TestFX)**- JavaFX library that allows us to test GUI functions.


# Limitations

The functionality of how we retrieve the user’s data is limited to the functionality of the API. If a user has a lot of time entries, it could take a while for it to retrieve everything, since Toggl has a couple of limitations on its API. The most time-consuming one being a one-second cooldown between API requests, and a limit of 1000 time entries fetched in one call.

The application also strictly provides no functionality for externally modifying your Toggl data, as it is not meant to be a full wrapper for Toggl. All changes to your profile data or time entries, have to be done through Toggl.


# 


# Features


## Login

When you first launch the application, you are greeted with the Login screen.

To use the application you must must enter your Toggl credentials, which will be authenticated via the Toggl API.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/login.png "Login screen")


#### Options

* **Remember email or password** - Check these to optionally remember your email or password. Remembered credentials are saved and encrypted locally on your computer.


* **Submit** - Submit your entered credentials to authenticate with Toggl.


* **Forgot password** - Opens Toggl’s forgot password page ( [https://toggl.com/forgot-password/](https://toggl.com/forgot-password/) )  in your default web browser.


## 


## Main Window

This is the main user interface for the application. The left side navigation bar is persistent, and houses features for navigating the application.


## 
![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/maingui.png "image_tooltip")



   ### Options
* **Refresh** - Fully re-fetch all the required data from Toggl. Note that this takes a few seconds, as the Toggl API has a limit of 1 second between API calls. Progress is displayed in the bottom progress indicator.

* **Navigation buttons** - Switches between scenes.

* **Log out** - Log out of the application, and return to the login window.

* **Help** - Launches a help window, containing version information on the application, as well as a link to the reference manual.

## Profile

In the profile tab you will find information fetched from your Toggl profile. In the upper half you will see personal information such as name, email and language. The lower half contains information that is relevant to the display and formatting of your time-entries. Note that apart from time zone, this information currently has no effect on the formatting or display of your time-entries in TogglTimeSheet.

Additionally, you cannot edit these fields directly from TogglTimeSheet, since this is not meant to be a full wrapper for Toggl. To do this, you must go to your profile settings on Toggl’s website. You can find a link to the profile page under as shown in the image below.


#### 
    
![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/profile.png "Profile")



### Options

* **Settings Button** - Under the settings button you will find one option - “Edit profile on Toggl website”, which opens Toggl profile settings page ( [https://toggl.com/app/profile](https://toggl.com/app/profile) ) in your default web browser.


### 


### Settings 

In the “**Settings**” tab you can find settings to set your standard work hours, as well as managing the data TogglTimeSheet stores.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/settingstab.png "Settings tab")



#### Set Work Hours

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/setworkhours.png "Set work hours")


With set work hours, you can set your your supposed work hours. A single _“work hours” _entry consists of a time period, as well as a number of hours, indicating the supposed working hours for each day in that time period. 

Note that currently, saturdays and sundays are considered non-working days, so the supposed working hours for these days will always be set to zero.

These entries are used in the formatted time entries to calculate the amount of overtime you have worked, and your accumulated overtime hours throughout the year.


##### Options

* **“Set work hours” form** - Here you specify the start date, end date, and hours for your new _work hours_ entry. Optionally, you can also add a note to the entry

* **Confirm **- Save work-hours entry using the current specified _from date_,_ to date_, _hours_, and _note_.

* **Hide/show hours** - Toggle to hide or show the _work hours table_ containing your currently saved _Work hours._

* **Delete **- Deletes the currently selected work-hours entry.


#### Stored data

Here you will find actions to view, change and delete your locally stored data. If you wish to change where your data is stored. You can fill out the path for the desired location as shown in the image below.


#### Options


* **View **- Opens the application home path in the explorer

* **Change **- _This is currently not implemented. _When implemented, will allow the user to change the home folder of the application.

* **Delete **- Delete every saved file in the application home folder, including your saved work hours and username/password.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/storeddata.png "Stored data")



### Table View

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/tableview.png "tableView")

You can reach the Table view by pressing “**Table view**” on the sidebar. The Table view tab serves as the main view of the application. Here you can view and filter both the raw and formatted time-entries from Toggl. Additionally, here you can export the data to .xlsx format.


#### 


#### Filter Options

In table view you can filter time entries by three parameters - projects, clients and workspaces. By selecting and deselecting these, will change the time entries that is included in both the raw and formatted tables, and the generated .xlsx sheet. 


#### Options

* **Clients/projects/workspaces **- Clicking any one of these will bring down a drop-down menu showing all clients/projects/workspaces attached to your Toggl account. All items are checked by default. Unchecking an option will remove any time entry associated with that option from the tables. You can also choose to filter out time entries with no client/project/workspace attached to them, by selecting the _“No Client/Project/Workspace”_ option. 


Your selected filter options are currently not saved between sessions. 


There is a known bug in these options, where if you have a lot of clients/projects/workspaces, a scrollbar will not appear, and you will be unable to view the entries.


* **Apply **- Apply the selected options and refresh the tables.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/filter1.png "filter options")


![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/filter2.png "filter options")



#### 


#### Raw Time Data

The raw time data tab shows the unmodified time entries acquired from Toggl. The eight columns in this table are the same as each parameter attached to a time entry from Toggl.


#### Columns

* **Project **refers to which project the time entry is a part of. 

* **Client** shows the client of your added time entry. 

* **Description** displays your personalized description for each time entry.

* **Start Date** and **End Date** shows the day of when the time entry started and ended.

* **Start Time** and **End Time** shows at what time the time entry started and ended.

* **Duration** shows how long the time entry lasted in format using hours and minutes.


##### Options

* **From-and to dates **- The start and end dates of the data you wish to view.


#### Formatted Time Data

You can reach Formatted Time Data by pressing “**Formatted time data**” on the top tab in the **Table view** scene. Under Formatted time data you can view your data either summarized day by day, in either weekly or monthly views. You can also view a summary of the selected time period, showing the total worked hours, and total extratime worked.


#### 
    Columns


    **Week day **- The week day the row.


    **Date **- The date of the row.


    **Ordinary working hours **- The ordinary working hours of the day in the respective row. Ordinary working hours can be specified by the user in settings under _“Set work hours”_. Saturday and sunday are currently always considered non-working days, and their ordinary working hours will always be zero.


    **Worked hours **- The total worked hours for the respective day.


    **+/- Hours **- The +/- hours, or overtime hours worked for that respective day. This is calculated from your worked hours and ordinary work hours.


    **Accumulated hours **- How many +/- hours you have accumulated throughout the selected year. 


    **Note **- A note, as specified by the user in their work hours.



<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/TogglTimeSheet-Manual10.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/TogglTimeSheet-Manual10.png "image_tooltip")



##### Options


    **Summary selection button**



<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/TogglTimeSheet-Manual11.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/TogglTimeSheet-Manual11.png "image_tooltip")



    A drop-down button used to switch between viewing a monthly or weekly summarization of your data.


    **Year and Week/Month spinner**



<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/TogglTimeSheet-Manual12.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/TogglTimeSheet-Manual12.png "image_tooltip")




<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/TogglTimeSheet-Manual13.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/TogglTimeSheet-Manual13.png "image_tooltip")


Two spinners used to select the time period to view summarized data from. Spinners 


    can also be pressed to bring down a dropdown-menu with all available options.


#### Export to Excel

In the right sidebar in the table view scene, you can find the buttons for exporting your formatted data to .xlsx format. 


##### Options


    **Export **- Generates a spreadsheet in .xlsx format, based on the currently selected year and your applied filters. The generated .xlsx sheet contains a summary of the entire year, as well as tabs for each month of the year.


    **View in explorer **- Opens the application home folder, where the .xlsx sheet gets saved.



<!-- Docs to Markdown version 1.0β17 -->

***

***
