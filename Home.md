<p align="center"><img src="img/logo.jpg" width="400"></p>

# Three Musketeers

The 3 Musketeers is a pattern for developing software in a repeatable and consistent manner. It leverages Make as an orchestration tool to test, build, run, and deploy applications using Docker and Docker Compose. The Make and Docker/Compose commands for each application are maintained as part of the application’s source code and are invoked in the same way whether run locally or on a CI/CD server.

Read More on [Medium](https://amaysim.engineering/the-3-musketeers-how-make-docker-and-compose-enable-us-to-release-many-times-a-day-e92ca816ef17).

## Overview

<p align="center"><img src="img/overview.jpg" width="400"></p>

A host, be it Mac, Linux, Windows, CI, etc, calls a Make target which delegates the execution of a command inside a Docker container to Compose.

```bash
# host calls the target echo
$ make echo
```

```Makefile
# Makefile

# echo calls Compose to run _echo within a Docker container
echo:
  docker-compose run musketeers make _echo
.PHONY: echo
```

```yml
# docker-compose.yml

# compose defines services to be used in Make
version: '3.4'
services:
  musketeers:
    image: flemay/musketeers
    env_file: .env
    volumes:
      - .:/opt/app
    working_dir: /opt/app
```

```Makefile
# Makefile

# _echo will be executed inside a Docker container
_echo:
  echo "Greetings from Three Musketeers!"
.PHONY: _echo
```

## Prerequisites

These are the prerequisites for a project that follows the 3 Musketeers:

- [Docker](https://docs.docker.com/engine/installation/)
- [Compose](https://docs.docker.com/compose/install/)
- Make

> For Windows users, PowerShell is recommended and make can be installed with [scoop](https://github.com/lukesampson/scoop).

## Examples

🍪 The following [Cookiecutter](https://github.com/audreyr/cookiecutter) templates are showing the 3 Musketeers in action. The [Musketeers Docker image](https://github.com/flemay/docker-musketeers) can be used to generate them with the only need of Docker! 🐳

- [Echo](https://gitlab.com/flemay/cookiecutter-musketeers-echo)
- [Lambda Go Serverless](https://gitlab.com/flemay/cookiecutter-musketeers-lambda-go-serverless)
- [Go command line application](https://gitlab.com/flemay/cookiecutter-musketeers-go)

<br/>

Find out more on [Medium](https://amaysim.engineering/the-3-musketeers-how-make-docker-and-compose-enable-us-to-release-many-times-a-day-e92ca816ef17) and in the [Docs](https://github.com/flemay/three-musketeers/wiki).

<br/>

<sub>_The Three Musketeers has no afiliation with Docker, Inc. The logo has been inspired by existing drawings on internet._</sub>