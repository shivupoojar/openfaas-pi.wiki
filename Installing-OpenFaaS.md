# Installing OpenFaaS
* In master RPi node, execute the following commands to install openfaas environment

`git clone https://github.com/alexellis/faas/`

`cd faas`

`./deploy_stack.sh`

_After completion of the command, it will display password for faas-cli to login to gateway, please note the same._

* Check the status of openfaas installation

`watch 'docker service ls'`

Output Sample:
![](https://github.com/shivupoojar/openfaas-pi/blob/master/servicels.png)

* Open the openfaas web console using url= https://youripadress:8080/ui/, if username and password required, than use the gateway username and password displayed after installation in step 1.
![](https://github.com/shivupoojar/openfaas-pi/blob/master/dashboard.png)

# Install OpenFaas CLI 

`curl -sSL https://cli.openfaas.com | sudo sh`