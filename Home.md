## Welcome to the MoblieProjectG00365942 wiki!
## Here you will find the **Project setup outline** & **User Guide**

# Project Setup
+ Create the project with the Cordova plugin via a command line on CMD.
+ Opened the project up with visual studio.
+ Created two services:
NG Generate service 
  -  **local storage** - data persistence
  -  **API** - json data from an external site.

+ Created GitHub
#### Home Page
This Page demonstrates the following:
| Function | Description |
| ------ | ----------- |
|**Input button** | The button remembers the users name even if they leave the page and return, or refresh|
| **Built-in Data binding** | Taking the name the user entered in the input box and displaying the users name in the action message below|
| **Interpolation**| Display property at the start, remembers past username|
| **Two-way Data Binding**| Remember my details from the input box|
| **HTTP Link**| Link to an external site for additional detail|
| **Navigation**| Consistent tool bar on each page – demonstrating seamless navigation between the 4 pages |
| **Data Persistence**| Data entered (username) stored on local storage |

#### Tab 1 – Admin 
| Function | Description |
| ------ | ----------- |
| **JSON**| A http client to get JSON data from an external URL for the list users.                                        *External URL: https://jsonplaceholder.typicode.com/users?fbclid=IwAR2-8WaOb2x6qrI84CZ7HhOYvXG1Nlr8IKWDNVFq-_o2PNxvetjcS9zmYlA*|
#### Tab 2 – Characters 
| Function | Description |
| ------ | ----------- |
| **Hide/Show button**|To toggle between the text being visible and hidden|

#### Tab 3 – Factions
| Function | Description |
| ------ | ----------- |
| ***NJ4**|he display list of data|

### How to Run the project: 
**Cloning from GITHUB:**
After cloning the project, Run NPM install following this run ionic serve. Please see port localhost:8100

This is to install necessary packages to allow application to run such as angular, etc.


# User Guide

| Function | Description |
| ------ | ----------- |
| **Home Page**|Ability to enter, store and recall your user details.|
| |Navigate to the other tabs via the toolbar.|
| **Tab 1: Admin & Games**|Overview of the list of users.|
| |List of Games|
| **Tab 2: Characters**|User can toggle the information to hide/ show data about the separate characters.|
| **Tab 3: Factions**|User can view list of factions|



