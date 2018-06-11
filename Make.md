> Most of the code snippets are taken from the [Lambda Go Serverless](https://github.com/flemay/cookiecutter-musketeers-lambda-go-serverless) example.

## Syntax

### Don't echo the command

The symbol `@` tells Make to not echo the command prior execution. Useful when there are secrets at stake. [Docker Musketeers](https://github.com/flemay/docker-musketeers/blob/master/Makefile) is a good example where `@` is used. If omitted, `DOCKERHUB_TRIGGER_URL`, which has a token in the URL, would be printed out in the logs.

```Makefile
_triggerDockerHubBuildForTagLatest:
  @curl -H "Content-Type: application/json" --data '{"docker_tag": "latest"}' -X POST $(DOCKERHUB_TRIGGER_URL)
.PHONY: _triggerDockerHubBuildForTagLatest
```

### Continue on error

The symbol `-` allows the execution to continue even if the command failed. [Docker Golang tag target](https://gitlab.com/flemay/docker-golang/blob/master/Makefile) illustrates it well where an existent tag can be re-tagged.

```Makefile
tag:
  -git tag -d $(TAG)
  -git push origin :refs/tags/$(TAG)
  git tag $(TAG)
  git push origin $(TAG)
.PHONY: tag
```

## Variables

### Docker and Compose commands

Docker and Compose commands can be assigned to variables.

```Makefile
COMPOSE_RUN_GOLANG = docker-compose run --rm golang
COMPOSE_RUN_SERVERLESS = docker-compose run --rm serverless

deps: $(ENVFILE)
  $(COMPOSE_RUN_GOLANG) make _depsGo
  $(COMPOSE_RUN_SERVERLESS) make _zipGoDeps
.PHONY: deps
```

## Target all

Target `all` is a good way to document (and test locally) the sequence of targets to test, build, run, etc. It can simply be run with the command `$ make`.

```Makefile
all: deps test build pack clean
.PHONY: all
```

## target vs _target

Using `target` and `_target` is a naming convention to distinguish targets that can be called on any platform (Windows, Linux, MacOS) versus those that need specific environment/dependencies.

```Makefile
# test target uses Compose which is available on Windows, Unix, MacOS (requisite for the 3 Musketeers)
test: $(ENVFILE) $(GOLANG_DEPS_DIR)
  $(COMPOSE_RUN_GOLANG) make _test
.PHONY: test

# _test target depends on a go environment which may not be available on the host but it is executed in a Docker container. If you have a go environment on your host, `$ make test` can also be called.
_test:
  go test
.PHONY: _test
```

## .PHONY

> However, sometimes you want your Makefile to run commands that do not represent physical files in the file system. Good examples for this are the common targets "clean" and "all". Chances are this isn't the case, but you may potentially have a file named clean in your main directory. In such a case Make will be confused because by default the clean target would be associated with this file and Make will only run it when the file doesn't appear to be up-to-date with regards to its dependencies.
\- _from [stackoverflow](https://stackoverflow.com/questions/2145590/what-is-the-purpose-of-phony-in-a-makefile#2145605)_

By being explicit it makes it clear which targets are not related to the file system.

```Makefile
# .env is file based target. It creates a .env file if it does not exist
.env:
  $(ENVVARS_CMD) envfile

# test is not a file based target and specifying .PHONY will not conflict with a file or folder test
test: $(ENVFILE) $(GOLANG_DEPS_DIR)
  $(COMPOSE_RUN_GOLANG) make _test
.PHONY: test
```

## Target dependencies

To make the Makefile easier to read, avoid having many target dependencies: `target: a b c`. Restrict the dependencies only to `target` and not `_target`.

```Makefile
test: $(ENVFILE) $(GOLANG_DEPS_DIR)
  $(COMPOSE_RUN_GOLANG) make _test
.PHONY: test

_test:
  go test
.PHONY: _test
```

## Clean Docker and files

Using Compose creates a network that you may want to remove after your pipeline is done. You may also want to remove existing stopped and running containers. Moreover, files and folders that have been created can also be cleaned up after. A pipeline would maybe contain a stage clean or call clean after `test` for instance: `$ make test clean`.

`clean` could also have the command to clean Docker. However having the target `cleanDocker` may be very useful for targets that want to only clean the containers. See section "Managing containers in target".

It may happen that you face a permission issue like the following

```
rm -fr bin vendor
rm: cannot remove ‘vendor/gopkg.in/yaml.v2/README.md’: Permission denied
```

This happens because the creation of those files was done with a different user (in a container as root) and the current user does not have permission to delete them. One way to mitigate this is to call the command in the docker container.

```Makefile
cleanDocker: $(ENVFILE)
  docker-compose down --remove-orphans
.PHONY: cleanDocker

clean: $(ENVFILE)
  $(COMPOSE_RUN_GOLANG) make _clean
  $(MAKE) cleanDocker
.PHONY: clean

_clean:
  rm -fr files folders
.PHONY: clean
```

## Managing containers in target

Sometimes, target needs running containers in order to be executed. Once common example is for testing. Let's say `make test` needs a database to run in order to execute the tests.

### Starting

A target `startPostgres` which starts a database container can be used as a dependency to the target test.

```Makefile
startPostgres: $(ENVFILE)
  docker-compose up -d postgres
  sleep 10
.PHONY: startPostgres
```

### Target test with cleanDocker

Once the test target finishes, the database would be still running. So it is a good idea to not let it running. The target `test` can run `cleanDocker` to remove the running database container. See "Clean Docker and files" section.

```Makefile
test: cleanDocker startPostgres
  ...
  $(MAKE) cleanDocker
.PHONY: test
```

## Pipeline targets

Pipeline targets are targets being executed on the CI/CD server. A typical pipeline targets would have `deps, test, build, deploy`.

It is best having them at the top of the Makefile as it gives an understanding of the application pipeline when reading the Makefile.

## Project dependencies

It is a good thing to have a target `deps` to install all the dependencies required to test, build, and deploy an application.

Create an artifact as a zip file for dependencies to be passed along through the stages. This step is quite useful as it acts as a cache and means subsequent CI/CD agents don’t need to re-install the dependencies again when testing and building.

```Makefile
deps: $(ENVFILE)
  $(COMPOSE_RUN_GOLANG) make _depsGo
  $(COMPOSE_RUN_SERVERLESS) make _zipGoDeps
.PHONY: deps

test: $(ENVFILE) $(GOLANG_DEPS_DIR)
  $(COMPOSE_RUN_GOLANG) make _test
.PHONY: test

$(GOLANG_DEPS_DIR): | $(GOLANG_DEPS_ARTIFACT)
  $(COMPOSE_RUN_SERVERLESS) make _unzipGoDeps

_depsGo:
  dep ensure
.PHONY: _depsGo

_zipGoDeps:
	zip -rq $(GOLANG_DEPS_ARTIFACT) $(GOLANG_DEPS_DIR)/
.PHONY: _zipGoDeps

_unzipGoDeps:
	unzip -qo -d . $(GOLANG_DEPS_ARTIFACT)
.PHONY: _unzipGoDeps
```

## Makefile too big?

The Makefile can be split into smaller files if it becomes unreadable.

```Makefile
# Makefiles/test.mk
test: $(ENVFILE) $(GOLANG_DEPS_DIR)
  $(COMPOSE_RUN_GOLANG) make _test
.PHONY: test

_test:
  go test
.PHONY: _test

# Makefile
include Makefiles/*.mk
```

## Complex targets

Sometimes target may become very complex due to the syntax and limitations of Make. A way to make it simpler and cleaner is to create a shell script file and call it from the target.

```Makefile
# _target executes a shell script from the scripts folder
_target:
  ./scripts/dosomething.sh
.PHONY: _target
```