## Table View

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/tableview.png "tableView")

You can reach the Table view by pressing “**Table view**” on the sidebar. The Table view tab serves as the main view of the application. Here you can view and filter both the raw and formatted time-entries from Toggl. Additionally, here you can export the data to .xlsx format.


#### 


### Filter Options

In table view you can filter time entries by three parameters - projects, clients and workspaces. By selecting and deselecting these, will change the time entries that is included in both the raw and formatted tables, and the generated .xlsx sheet. 


#### Options

* **Clients/projects/workspaces** - Clicking any one of these will bring down a drop-down menu showing all clients/projects/workspaces attached to your Toggl account. All items are checked by default. Unchecking an option will remove any time entry associated with that option from the tables. You can also choose to filter out time entries with no client/project/workspace attached to them, by selecting the _“No Client/Project/Workspace”_ option. 


Your selected filter options are currently not saved between sessions. 


There is a known bug in these options, where if you have a lot of clients/projects/workspaces, a scrollbar will not appear, and you will be unable to view the entries.


* **Apply** - Apply the selected options and refresh the tables.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/filter1.png "filter options")


![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/filter2.png "filter options")



#### 


### Raw Time Data

The raw time data tab shows the unmodified time entries acquired from Toggl. The eight columns in this table are the same as each parameter attached to a time entry from Toggl.


#### Columns

* **Project** refers to which project the time entry is a part of. 

* **Client** shows the client of your added time entry. 

* **Description** displays your personalized description for each time entry.

* **Start Date** and **End Date** shows the day of when the time entry started and ended.

* **Start Time** and **End Time** shows at what time the time entry started and ended.

* **Duration** shows how long the time entry lasted in format using hours and minutes.


##### Options

* **From-and to dates** - The start and end dates of the data you wish to view.


### Formatted Time Data

You can reach Formatted Time Data by pressing “**Formatted time data**” on the top tab in the **Table view** scene. Under Formatted time data you can view your data either summarized day by day, in either weekly or monthly views. You can also view a summary of the selected time period, showing the total worked hours, and total extratime worked.


#### Columns

* **Week day** - The week day the row.

* **Date** - The date of the row.

* **Ordinary working hours** - The ordinary working hours of the day in the respective row. Ordinary working hours can be specified by the user in settings under _“Set work hours”_. Saturday and sunday are currently always considered non-working days, and their ordinary working hours will always be zero.

* **Worked hours** - The total worked hours for the respective day.

* **+/- Hours**m- The +/- hours, or overtime hours worked for that respective day. This is calculated from your worked hours and ordinary work hours.

* **Accumulated hours**m- How many +/- hours you have accumulated throughout the selected year. 

* **Note **m- A note, as specified by the user in their work hours.

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/formatteddata.png "Formatted data")



##### Options

* **Summary selection button**

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/summaryselect.png "Summary select button")

A drop-down button used to switch between viewing a monthly or weekly summarization of your data.


* **Year and Week/Month spinner**

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/spinner1.png "image_tooltip")

![alt_text](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/wiki/Images/spinner2.png "image_tooltip")


Two spinners used to select the time period to view summarized data from. Spinners can also be pressed to bring down a dropdown-menu with all available options.


#### Export to Excel

In the right sidebar in the table view scene, you can find the buttons for exporting your formatted data to .xlsx format. 


##### Options

* **Export** - Generates a spreadsheet in .xlsx format, based on the currently selected year and your applied filters. The generated .xlsx sheet contains a summary of the entire year, as well as tabs for each month of the year.

* **View in explorer** - Opens the application home folder, where the .xlsx sheet gets saved.

