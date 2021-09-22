# Jenkins
***
## Simple docker-compose for run jenkins
***
# Guides
***
## Run selenoid
* Install recent Docker version.  
`sudo apt-get install docker`
* Download Configuration Manager from [Githab]  
`wget https://github.com/aerokube/cm/releases/download/1.8.1/cm_linux_amd64`
> Does not matter: rename file cm_linux_amd64 => cm
* Give execution permissions to binary  
`chmod +x cm`
* Add your user to docker group  
`sudo usermod -aG docker $USER`
> If `usermod: group 'docker' does not exist`, look [her]
* Start your selenoid with base config  
`./cm selenoid start --vnc`
* And start UI   
`./cm selenoid-ui start`

[more here]

[more here]: <https://aerokube.com/selenoid/latest/>


[her]: <https://docs.docker.com/engine/install/linux-postinstall/>









[Githab]: <https://github.com/aerokube/cm/releases/tag/1.8.1>