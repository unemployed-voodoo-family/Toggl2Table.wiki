![](https://raw.githubusercontent.com/unemployed-voodoo-family/Toggl2Table/master/src/main/resources/icons/app_icon/96x96.png)
# Welcome to the TogglTimeSheet wiki!
This wiki is a full reference manual for the application.

## What is TogglTimeSheet?
Toggl Time sheet is a desktop application with functionality for formatting time entries from Toggl, using the users own specified working hours. The imported and formatted data can filtered and previewed, which can then be exported to .xlsx format.

The application strictly provides no functionality for externally modifying your Toggl data, as it is not meant to be a full wrapper for Toggl.

## Dependencies
* **[JToggl](https://github.com/unemployed-voodoo-family/jtoggl)** - JToggl is a third party Java wrapper for the Toggl API, originally created by [bbaumgartner](https://github.com/bbaumgartner/jtoggl). TogglTimeSheet its own custom fork of JToggl
* **[Gson](https://github.com/google/gson)**
* **[Apache POI](https://poi.apache.org/)**
* **[ThreeTen](https://www.threeten.org/)**

## Limitations
The functionality of how we retrieve the user’s data is limited to the functionality of the API. If a user has a lot of time entries, it could take a while for it to retrieve everything, since Toggl has a couple of limitations on its API. The most time-consuming one being a one-second cooldown between API requests, and a limit of 1000 time entries fetched in one call.

The application also strictly provides no functionality for externally modifying your Toggl data, as it is not meant to be a full wrapper for Toggl. All changes to your profile data or time entries, have to be done through Toggl.