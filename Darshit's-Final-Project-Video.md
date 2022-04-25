# Overview

This page provide's an overview of Darshit Agrawal's contribution to the AESD Final Project - Busbar Monitoring System.

# Video Outline
See [video](https://drive.google.com/file/d/1BjqCl4mNnSRmQ7yWxA1Ea8qJZn_jWRcS/view?usp=sharing).

The video demonstrates:
* Interfacing of humidity sensor on I2C bus.
* Implementation of Message Queue to receive the sensor data in the server.
* Communication between the server and client to pass the sensor data.

## Challenges
My most difficult challenge when implementing this project were:
* Interfacing I2C-based humidity sensor with the Raspberry Pi. After giving lot of time in reading datasheets and other resources online, I included the command for soft-reset in the humidity code along with appropriate delay before initiating the read operation to get the proper data from the sensor.
* Implementing message queue to receive sensor data in the server. During the transfer, "message too long" error kept coming and we had to adjust the size of the message in the msgsize member of the message queue structure to get the correct results.

## Lessons Learned
The most important topics I learned from this project were:
* Understanding concepts of Buildroot in deeper level and building image for a target hardware.
* Understanding open source resources like Buildroot documentation, GPIO library.


