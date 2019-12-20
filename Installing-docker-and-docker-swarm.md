



# Install docker and initiate docker swarm.
* Use following command to install docker

`sudo apt-get update`

`curl -sSL https://get.docker.com | sudo sh    `

`curl -sSL https://cli.openfaas.com | sudo sh`

`sudo docker swarm init`

* Similarly prepare other raspberry pi devices as mentioned above.  

* At worker machine type below command to join swarm cluster:

Example
`docker swarm join --token SWMTKN-1-393dpsmrh8rcrllr3l8if6mf7xynckk3qtmmobkyvbkis2n61s-egb569j15x62vbykvpra1xgcm 172.17.125.68:2377`

* Check the cluster status in master machine:
`sudo docker node ls`
