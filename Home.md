Welcome to the openfaas-pi wiki!
Manual helps to install OpenFaas(http://docs.openfaas.com/) on Raspberry Pi 3B model. Guide helps to create a simple use case on Raspberry Pi(RPi)device using serverless function and inserting a data to ThingSpeak cloud(https://thingspeak.com/).

 **Contents:**
* Hardware requirements
* Flashing your micro SD card with balenaEtcher(https://www.balena.io/etcher/) and Deploying Docker 
 Swarm(https://docs.docker.com/get-docker/)
* Installing OpenFaaS
* Deploy your first function with the Function Store
* Deploy a function with the OpenFaaS CLI program.
## Hardware requirements

1. 2 Raspberry Pi 3 B Models
1. Ethernet Cables / Wifi adapters
1. Mouse/ keyboard
1. SD Card with 4GB or more
1. SD Card Reader
1. HDMI converter
1. SenseHat or sensors of your choice(We used pressure sensor mounted in SenseHat)
*You can scale your hardware as per your requirements
## Flashing your micro SD cards with balenaEtchcer and Deploying Docker Swarm
* Download the balenaEtcher  software from the below link https://www.balena.io/etcher/ (SD Card flash software for windows)
* Download Raspberry Pi iso image from the below ink https://www.raspberrypi.org/downloads/raspbian/
1. Insert a SD card in your computer with help of card reader.
1. Import a Rasberry Pi iso Image in balenaEtcher and select the target SD card.
![Figure 1](https://github.com/shivupoojar/openfaas-pi/blob/master/image.png)
Click on Flash.
1. Insert a SD card in to Rasberry Pi and connect the keyboard, mouse, WiFi adapter and  monitor.
1. Set the username and password of pi.
1. Install docker and initiate docker swarm.

`sudo apt-get update`

`curl -sSL https://get.docker.com | sudo sh    `

`curl -sSL https://cli.openfaas.com | sudo sh`

`sudo docker swarm init`
1. Similarly prepare other raspberry pi devices as mentioned above.
1. At worker machine type below command to join swarm cluster:

Example
`docker swarm join --token SWMTKN-1-393dpsmrh8rcrllr3l8if6mf7xynckk3qtmmobkyvbkis2n61s-egb569j15x62vbykvpra1xgcm 172.17.125.68:2377`
1. Check the cluster status in master machine:
`sudo docker node ls`
