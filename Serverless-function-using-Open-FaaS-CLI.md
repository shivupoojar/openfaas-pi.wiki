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

`mkdir openfaas-pi && cd openfaas-pi`

readsensor.py

```
import requests
from sense_hat import SenseHat
while True:
  try:
     pressure=0        
     sense = SenseHat()
     pressure = sense.get_pressure()
     #create json with sensed value
     data = {'pressure':pressure}
     print(pressure)        

     #send http request to sense serverless 
     #function with pressure data        `
     r=requests.post('http://127.0.0.1:8080/function/sensor',data)      
     
     print(r.text)        
     sense=SenseHat()  
     sense.show_message(r.text)    
 except KeyboardInterrupt :
   sys.exit()
```
## Create a serverless function to process a sensor data
(In master RPi)

We are using faas-cli to create a functions and by default installed in the system or you can configure as given below

`sudo curl -sSL https://cli.openfaas.com | sudo sh`

Create a directory to place your functions

`mkdir serverless && cd serverless`

Pull the templates of serverless functions consisting of different language interpreters, Example: If your function to be written in go, than you should contain go lang template.

`sudo faas-cli template pull`

Check the downloaded templates:

`ls template`

### Create a new openfaas function

Example: faas-cli new %your function name% --lang %your language name%

`faas-cli new fpressure --lang python3` 

This will create three files

**fpressure/handler.py**

In this file, you need to write the logic of your program.There 3 sections in our program:

1. Read the pressure data sent via http request by sensor.py
1. Check the pressure value either less or greater than 1010
1. Send the response either Yes or No, along with insertion in thingspeak.org if its Yes

handler.py

```
Input: pressure data 
#Output: Response with data 'Y' or 'N' 
(Character to display on SenseHat Display)
# Yes : Indicates pressure value is higher than 1010
# No : Indicates pressure value is lessar than 1010
# If pressure value is higher than 1010, the value is inserted into ThingSpeak Cloud database.
import requests
def handle(req): 
# auth. key from thingspeak website       
    key='42ADHKJ^DE0ZUHIT' 
# Endpoint url address to insert a data into 
thingspeak    
    URL='https://api.thingspeak.com/update?api_key=42ADHKJ^DE0ZUHIT&' 

# Get the value from the http request body 
# Extract string value, Ex: Pressure= 1010.19090 
# Split by =, convert it into float   
     data=req.split('=')    
     value=float(data[1]) 
# Check for higher or lower than 1010    
if int(value) > 1010       
    a= 'Y' 
# Insert a data into thingspeak using HTTP GET method       
    params1={'field1':data}       
    r=requests.get(URL,params=params1)    
else:       
    a='N' 

# return response with Y or N   
    return (a)
```

**fpressure/requirements.txt **

This file will help you to mention dependency packages need to include in your function.
For Example: We use http requests to communication, so we need to include requests package in our function.

`nano fpressure/requirements.txt` --> add _requests _ and save it.

**fpressure.yml**

This file describes the structure of your function and you can mention characteristics of your function such as environment variables, base image and so on..

You can check
`cat fpressure.yml` 

### Build your function

`faas-cli build -f fpressure.yml`

It builds the docker image and you see the imgage in docker images local repo.

`sudo docker images | grep fpressure`

### Deploy your function

`faas-cli deploy -f fpressure.yml`

Your function is deployed and check in running containers list

`sudo docker ps`

### Invoke your function

You can check the created function with size of replicas:

`faas-cli list`

You can check in openfaas dashboard http://127.0.0.1:8080/ui/ and invoke it once status changed to Ready state.

You can invoke using below command

```
curl http://localhost:8080/function/fpressure --data-binary '{
 "pressure": "1010.1111"
}'
```

Finally, to test the use case run the below program

```
cd..
python functions/read_sensor.py
```
You should see LED blink with Character Yes or No along with pressure data inserted in to thingspeak.org


Invoking 

 



 

