# Pipeline with Travis CI and Docker Hub

The 3 Musketeers can be applied easily with Travis CI. Thanks for their Docker and Compose support.

## Important settings to know

### Docker Hub

- Example below uses Docker Hub to store images. As the build of the image will be triggered by Travis CI build, make sure to uncheck the "When active" box in [Docker Hub build settings](https://docs.docker.com/docker-hub/builds/#use-the-build-settings-page) so that it does not get triggered automatically on every push.

## Example - Docker Musketeers

[Docker Musketeers](https://github.com/flemay/docker-musketeers) is a docker image that contains useful software for a 3 Musketeers project. It uses Travis CI build to test and trigger Docker Hub Build.

The file `.travis.yml` defines the build:

```yml
sudo: required
services:
  - docker
script:
  # Simply call travis with Make!
  - make travis
```

The file does not contain complicated scripts and the Make targets can be easily tested locally. And here's a part of the Makefile:

```Makefile
travis: build test triggerDockerHubBuilds clean
.PHONY: travis
```

The repository also contains a scheduled pipeline which runs every month so it rebuilds the Docker Image with tag latest. This ensures to keep the image always up to date.