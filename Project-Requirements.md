# Back End

**FR:ID1** database server needs to be able to make requests to the sensor node network

**FR2:ID2** The data needs to be logged with timestamps in the database separately for each node

**FR:ID3** Database server needs to be able to respond to requests from the front-end web server and the mobile app

**FR:ID3a** Server should be able to send data for a specific node and requested day

**FR:ID3b** Responses will be in JSON format


# Front End Web

**FR:ID4** Web app will be able to make data requests to the database server

**FR:ID5** Web app needs to be able to show network data live


# Hardware

**FR:ID6** Sensor Nodes will need to be able to collect temperature data with the SHT15 sensor. Both Celsius and Fahrenheit are recorded

**FR:ID7** The sensor nodes will need to be able to collect humidity data with the SHT15 sensor

**FR:ID8** The sensor nodes will need to be able to collect ground moisture data from the T215 sensor

**FR:ID9** Nodes will need to be able to respond to web requests to for data


# Mobile

**FR:ID10** Mobile app will need to display an error message if it cannot successfully pull the data

**FR:ID11** Mobile app will need to parse and display the data from the server from the JSON format

**FR:ID12** Mobile App will need to allow the user to change how the user observes the temperature data (i.e. °F/°C)
