# Create a serverless function using OpenFaaS CLI
## Use case scenario:
Read a sensor data from SenseHat Kit mounted on RPi, manipulate the data by calling serverless function. The serverless function will send a response signal to actuate a LED blink in SenseHat and also insert a data into thingspeak under certain conditions. Below figure illustrate the architecture of the use case.

![](https://github.com/shivupoojar/openfaas-pi/blob/master/architecture.jpg)

* We will create a serverless function using openfaas dashobard:

We will create a serverless function using faas-cli to perform the manipulation on the sensor data. The  pressure sensor mounted on SenseHat connected to Raspberry Pi is used to sense the pressure using the python program with SenseHat library. The python program will call Http Get request along with data to serverless function.
