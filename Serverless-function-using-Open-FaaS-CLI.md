# Create a serverless function using OpenFaaS CLI
## Use case scenario:
Read a sensor data from SenseHat Kit mounted on RPi, manipulate the data by calling serverless function. The serverless function will send a response signal to actuate a LED blink in SenseHat and also insert a data into thingspeak under certain conditions. Below figure illustrate the architecture of the use case.

![](https://github.com/shivupoojar/openfaas-pi/blob/master/architecture.jpg)

* We will create a serverless function using openfaas dashobard:

We will create a serverless function using faas-cli to perform the manipulation on the sensor data. The  pressure sensor mounted on SenseHat connected to Raspberry Pi is used to sense the pressure using the python program with SenseHat library. The python program will call Http Get request along with data to serverless function.

* SenseHat plugged into RPi
![](https://github.com/shivupoojar/openfaas-pi/blob/master/sensehat.gif)

* Write a simple python program to read a sensor data from SenseHat board and send a HTTP Post request to serverless function along with the data.

Install a http requests in Raspberry Pi

`sudo apt-get install requests`

Creare a directory 

`mkdir functions && cd functions`

readsensor.py

`import requests`

`from sense_hat `

`import SenseHat`

`import smbus`

`import time

 while True:     

    `try:  `

        `pressure=0        `

        `sense = SenseHat()        `

        `pressure = sense.get_pressure()        `

        `data = {'pressure':pressure}        `

        `print(pressure)        `

        `#send http request to sense serverless `

        `#function with pressure data        `

        `r=requests.post('http://127.0.0.1:8080/function/sensor',data)        `

        `print(r.text)        `

        `sense=SenseHat()        `

        `sense.show_message(r.text)    `

    `except KeyboardInterrupt:        `
        `sys.exit()`