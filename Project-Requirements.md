# Back End
* database server needs to be able to make requests to the sensor node network
* The data needs to be logged with timestamps in the database separately for each node
* database server needs to be able to respond to requests from the front-end web server and the mobile app
    * server should be able to send data for a specific node and requested day.
    * responses will be in JSON format

# Front End Web
* web app will be able to make data requests to the database server
* web app needs to be able to show network data live

# Hardware
* Sensor Nodes will need to be able to collect temperature data with the SHT15 sensor. Both Celsius and Fahrenheit are recorded
* The sensor nodes will need to be able to collect humidity data with the SHT15 sensor
* The sensor nodes will need to be able to collect ground moisture data from the T215 sensor
* nodes will need to be able to respond to web requests to for data

# Mobile
*Mobile app will need to display an error message if it cannot successfully pull the data
*Mobile app will need to parse and display the data from the server from the JSON format
*Mobile App will need to allow the user to change how the user observes the temperature data (i.e. °F/°C)