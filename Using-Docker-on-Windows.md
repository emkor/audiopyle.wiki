### Install ###

https://docs.docker.com/engine/installation/windows/#installation


### Run ###
Open Docker Quickstart Terminal.
Create interactive **container**; use your own **image**

`docker create -it --name containerName imageName`

Start it.

`docker start containerName`
 
Start bash session on your container.

`docker exec -it containerName bash`

### Remove ###
Don't forget to remove containers that you won't use anymore.

List them.

`docker ps -a`

Stop running conainers if any.

`docker stop containerName`

Remove it.

`docker rm containerName`