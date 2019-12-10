# Hardware

## Particle MCUs
The Sensor nodes that we will be using for this project will be implemented on Particle Gen 3 devices. The project will consist of one Particle Argon and two Xenon devices. These devices form a mesh network, are WiFi capable, and allow our sensor data to be retrieved remotely and in real time. These devices also have built-in battery charging circuits that give them the ability to be placed outside without the need for power outlets. All the MCUs (microcontroller units) that are used have a network stack implemented and use the Particle's cloud platform for exposing REST API calls to users.

## Sensors
The sensors that are used for this project are the SHT15 temperature and humidity sensors. These sensors are low power and high accuracy which mean they are able to take temperature readings that are within a third of a degree (Celsius) of the actual temperature. The sensors also have the capability of reading humidity levels with an accuracy of 2% relative humidity. A two-wire interface protocol similar to I2C will be used with these sensors; this allows the sensors to communicate with the MCUs. The Ground moister sensor that will be used is the TE215; it provides moisture level readings through an analog signal that is read by the MCUs' ADC (analog to digital converter).

## To Do
For this project the task(s) that need to be completed is(are):
* properly wire up and configure sensors with MCUs
* implement the driver code for the temperature and humidity sensors
* implement driver code for ground moister sensors
* write communication code for sending data to database server

## Possible Future Add-ons
* add an LCD display for showing status on sensor nodes
* add code for improved power management to allow for long term operation on batteries
* add functionality for control nodes that will be able to interact with other devices. i.e. turn on a fan.

## Functional Requirements
ID: FR1

TITLE: Interface with Sensors

DESC: The sensor node needs to be able to interface with interface actual sensors.

ID: FR2

TITLE: Processing Sensor Data

DESC: The microcontrollers need to be able to format the data.

ID: FR3

TITLE: Constant Node Network

DESC: Each node needs to be functional and stay connected to one another

ID: FR4

TITLE: Respond Data Request

DESC: Be able to send data to the database when requests are made.
