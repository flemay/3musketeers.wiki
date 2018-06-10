# Pipeline with GitLab and Docker Hub

The 3 Musketeers can be applied easily with GitLab, thanks for their Docker support.

## Important settings to know

### GitLab

- [Protected variables](https://gitlab.com/help/ci/variables/README#secret-variables)
- [Pipelines visibility](https://gitlab.com/help/user/project/pipelines/settings#visibility-of-pipelines) should not be public because it has protected variables.
- [Protected branches/tags](https://docs.gitlab.com/ee/user/project/protected_branches.html) must be used for passing protected variables to pipelines

### Docker Hub

- Example below uses Docker Hub to store images. As the build of the image will be triggered by GitLab pipeline, make sure to uncheck the "When active" box in [Docker Hub build settings](https://docs.docker.com/docker-hub/builds/#use-the-build-settings-page) so that it does not get triggered automatically on every push.

## Example - Docker CookieCutter

[Docker CookieCutter](https://gitlab.com/flemay/docker-cookiecutter) is a docker image that contains CookieCutter. It uses GitLab pipeline to test and trigger Docker Hub Build.

The file `.gitlab-ci.yml` defines the stages.

```yml
# flemay/musketeers image is being used to be able to call Compose, Make, curl. See https://github.com/flemay/docker-musketeers
image: flemay/musketeers:latest
services:
  - docker:dind
variables:
  # Let flemay/musketeers to access GitLab Docker daemon
  DOCKER_HOST: "tcp://docker:2375"

stages:
  - test
  - triggerDockerHubBuilds

test:
  stage: test
  environment:
    name: Test
  script:
    # Simply call stageTest with Make!
    - make stageTest

triggerDockerHubBuilds:
  stage: triggerDockerHubBuilds
  environment:
    name: TriggerDockerHubBuilds
  script:
    # Simply call stageTriggerDockerHubBuilds with Make!
    - make stageTriggerDockerHubBuilds
```

The file does not contain complicated scripts and the Make targets can be easily tested locally. And here's a part of the Makefile:

```Makefile
stageTest: envfile build test clean
.PHONY: stageTest

stageTriggerDockerHubBuilds: envfile triggerDockerHubBuilds clean
.PHONY: stageTriggerDockerHubBuilds
```

The repository also contains a scheduled pipeline which runs every month so it rebuilds the Docker Image with tag latest. This ensures to keep the image always up to date.