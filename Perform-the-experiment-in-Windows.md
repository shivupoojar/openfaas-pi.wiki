## To perform the experiment in windows without using any sensors and RPi 

Ref(https://rasor.github.io/openfaas-on-windows-devbox.html)

### Install git in Windows 
Git for Windows stand-alone installer --[Git download link](https://gitforwindows.org/)

Test the git installation

Open the command prompt and type 

`git --version`

### Install docker in Windows 10
Follow the instructions to install docker https://docs.docker.com/docker-for-windows/install/

Verify the running docker(open Command prompt)
[Make sure the docker mode should be for linux containers and not for windows containers.]

`docker info`

Initialize the docker swarm
`docker swarm init`

### Install OpenFaaS using docker swarm

Download openfaas repository as mentioned below:

`cd C:\Users\yourname`

 clone the openfaas

`git clone https://github.com/openfaas/faas`

`cd faas`

Open Powershell prompt - run as admin 

```
cd C:\Users\yourname\faas
Set-ExecutionPolicy RemoteSigned
# Please note down gateway username and password displayed after execution of this command
/deploy_stack.ps1
```

Check the installation

`docker stack ls`

`docker stack services func --format "table {{.Name}}\t{{.Ports}}"`


### Clone the project using the below link

`git clone https://github.com/shivupoojar/openfaas-pi.git`

or 

follow the link to build and deploy your function from the section 

https://github.com/shivupoojar/openfaas-pi/wiki/Serverless-function-using-Open-FaaS-CLI#create-a-new-openfaas-function


