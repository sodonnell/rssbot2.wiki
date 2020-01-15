# Development Notes

## Creating the docker branch from the development branch.

This is a personal reference for how I created the docker branch, from the development branch. 

Disclaimer: I suck at git. SourceTree made me lazy.

```
git clone git@github.com:sodonnell/rssbot2.git
cd rssbot2
git checkout development
git branch docker
git push origin docker
```

## Building the Docker Image for Dockerhub Distribution

```
docker build -t seanodonnell/rssbot2 .
```

## Saving the Docker Image as a Distributable Tarball

```
docker save -o rssbot2-docker-latest.tar.gz seanodonnell/rssbot2:latest
```

## Pushing the Docker Image to Dockerhub Registry

```
docker push seanodonnell/rssbot2
```

## Removing the Docker Image locally

```
docker rmi -f seanodonnell/rssbot2
```

## Removing the Docker Image from Dockerhub Registry

```
docker registry rmi seanodonnell/rssbot2:latest
```

# End-User Notes

## Install the rssbot2 Docker Container from Dockerhub

```
docker pull seanodonnell/rssbot2
```

## Running the rssbot2 Docker Image

```
docker run -it seanodonnell/rssbot2
```

## Removing the rssbot2 Docker Image

```
docker rmi -f seanodonnell/rssbot2
```