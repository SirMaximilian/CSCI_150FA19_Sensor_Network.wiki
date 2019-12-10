# Welcome to the CSCI_150FA19_Sensor_Network wiki!

***
## Objective
The objective of this project is to provide an end-user with a simple sensor network and a monitoring system. To accomplish this task we will be utilizing an Argon microcontroller, which will act as the master and has Wi-fi capabilities. In addition to the Argon microcontroller, two Xenon microcontroller sensors will be used; all of the aforementioned microcontrollers have the ability to read the temperature, humidity, and ground moisture of an area.
## Scope
The Sensor Node Network is comprised of a system of microcontrollers that will be used to send data from sensors to a web-server. This web-server can then be accessed by the end-user via a web application or a mobile application. This network will have the capability to transmit data and then interface with other devices such as a fan, watering systems, and more.
## Definitions, acronyms, and abbreviations
* User - Someone who uses a computer or mobile application
* End-user - Someone who actually uses the product
* MCU - Microcontroller Unit
* ADC - Analog to Digital Converter
* I2C - Inner-Integrated Circuit
## Use Case Diagram and Class Diagram
These diagrams were created using LucidChart: [Use Case](https://www.lucidchart.com/documents/edit/aff0d50c-3db4-4b34-a3ba-a2418ead1c89/0_0?shared=true) and [Class Diagram](https://www.lucidchart.com/documents/edit/aff0d50c-3db4-4b34-a3ba-a2418ead1c89/0_0?shared=true).

## Wiki Changes After Review:
### Changes to the Wiki
#### Lines B3, B4, B5, B6: 
These are appraisals and no change was made in response to these.
#### Line B8:
Added Wireframe Wireflow to the "Mobile" page.
#### Line B9:
We are still in our early design phase, hence it has not been added to the wiki.
#### Line B10:
To answer this question, since we are displaying data over time, yes.
#### Line B11:
It has not yet been determined if the sensors will operate on battery power or on continuous power from an outlet.
#### Line B12:
Currently there are no other devices planned than the current ones with the Web Server, Sensors, and Android Application. Control nodes are possible add-on features to be implemented in the future if time permits.
### Changes to the Wireframe
#### Lines B25, B26, B27, B28, B29, B30, and B34, B38:
These are appraisals and no changes were made in response to these.
#### Line B31
The settings (Android)/ edit (IOS) page will allow the user to pick which sensor will be used as the main sensor. The sensor pages will display data from different sensors.
#### Line B32
The humidity and ground moisture will use the same page layout as the temperature one, just with different titles and information.
#### Line B33
Fixed.
#### Line B35
Fixed.
#### Line B36
Maybe in the future, the user will be able to change the time interval displayed and zoom in.
#### Line B37
The goal of the project is to display the data of a single sensor on the homepage, where the sensor page will allow the switching of the sensors.