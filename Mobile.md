# Mobile


## Android/iOS Application
The goal is to create a mobile application that is compatible with both Android and iOS. The application will be able to fetch information from the database and display said information on the mobile application.
### Android Application
#### Summary 
For the Android Application, the goal is to create an intuitive UI which will display the selected node information directly onto a mobile application. On the bottom of the screen, there will be a navigation bar that will allow the user to switch between different data (i.e. Temperature, Humidity, Ground Moisture), as well as different nodes. 
Search: This option will allow the user to fetch a list of available sensor data and then choose one set of sensor data to display on the screen.
Settings: This option will provide the user with a few UI customization settings and the ability to select a default node to be shown on the home page. Other options may be implemented in the future.
#### Software Used
The software used to create the application will be Android Studio with firmware 10.0. It will also use Google's Flutter framework in order to send and receive data from devices.
### iOS Application
The plan is to create an application for both Android and iOS. However, the main priority for the mobile development side will be creating the Android application. Once the Android application is done, the iOS version will be created and will have the same format as the Android version, or be as similar as possible.
### Functional Requirements
#### ID: FR1
#### TITLE: Display Data Dynamically GETed from the Server
DESC: The application will GET data from the server dynamically 
#### ID: FR2
#### TITLE: Bottom Navigation
DESC: Allow the user to navigate using the bottom of the screen to view the different sensor data.
#### ID: FR3
#### TITLE: Side Navigation
DESC: A sidebar that views the user and their profile, as well as the ability to go to various pages for various effects, such as the Profile page, Notifications page, Settings page, and Logoff page.
#### ID: FR4
#### TITLE: Pop-Up Navigation
DESC: A navigation option that allows a user to select between different node devices.

## Wireframes
### Basic Wireflow
[Wireframe Link](https://www.lucidchart.com/invitations/accept/c054adea-f1ec-48d3-b470-724a62c5d03f) of the whole project.

## To-Do List:
* Test receiving data from database using dummy data
* Create a search menu to help which set of data to view
* Create a settings menu that provides some customization option for the application