### Install ###

https://docs.docker.com/engine/installation/windows/#installation


### Run ###
Open Docker Quickstart Terminal.
Create interactive **container**; use your own **image** (name under pipelines on gitbucket)

```
#!python

docker create -it --name containerName imageName
```

Start it.

```
#!python

docker start containerName
```
 
Start bash session on your container.

```
#!python

docker exec -it containerName bash 
```

### Remove ###

Don't forget to remove containers that you won't use anymore.

List them.

```
#!python

docker ps -a
```

Stop running conainers if any.


```
#!python

docker stop containerName
```

Remove it.


```
#!python

docker rm containerName
```