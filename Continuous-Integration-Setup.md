<h1>
  Travis CI
</h1>
Travis is the primary tool used for builds and functional testing within the engineering team. The Travis CI installation is located at [https://travis.null.net](https://travis.null.net).   To get started you will need to enable a build for one of your projects.

Enabling a build for a repository requires that you have admin rights to the repo. For repositories that you do not own you can access builds and logs but not control the build directly.

If you want to enable a build for a repository in your own user-space on github then the <code>travis</code> Github user must be added as <a href="https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/">repository collaborator</a>.  Travis supports a wide variety of languages and platforms. If you require a build environment that is customized then create a build container for that purpose.

For most Scala-based projects, the following .travis.yml is all you need to get started. Place this file in the root of your Github repository in a file named `.travis.yml`:

```
language: scala

scala:
  - 2.10.5

jdk:
  - oraclejdk8

branches:
  only:
    - master

sudo: required

before_script:
  - "if [ $TRAVIS_PULL_REQUEST = 'false' ]; then git checkout -qf $TRAVIS_BRANCH; fi"

script:
  - "if [ $TRAVIS_PULL_REQUEST = 'false' ]; then sbt ++$TRAVIS_SCALA_VERSION 'release with-defaults'; else sbt ++$TRAVIS_SCALA_VERSION test coverageReport coverageAggregate; fi"
  - find $HOME/.sbt -name "*.lock" | xargs rm
  - find $HOME/.data -name "data-*.properties" | xargs rm

cache:
  directories:
    - $HOME/.data/cache
    - $HOME/.sbt/boot/scala-$TRAVIS_SCALA_VERSION

```


<h1>
  Nelson
</h1>

Nelson is an automated deployment tool that functions within a containerized architecture. 

<a ref="development"><a>

## Locally running with SBT

First, set up environment vars for docker interaction. Currently this is a username / password combination:

```
export NELSON_DOCKER_USERNAME=XXXXXXXXXXXX
export NELSON_DOCKER_PASSWORD=XXXXXXXXXXXX
export NELSON_DOCKER_HOST=XXXXXXXXXXXX
```

Next, add a line to your `/etc/hosts` so `nelson.local` domain points to your local loopback interface.

```
127.0.0.1 nelson.local
```

Start the Nelson service with the following command inside your SBT shell:

```
http/re-start
```

Open your browser at [nelson.local:9000](http://nelson.local:9000) and the service should be fully operational.

## Running tests

To run tests, you must have `promtool` and `overhaul` available on your path.  Developers on a Mac can run the scripts to fetch `promtool` and `overhaul` and install to `/usr/local/bin`:

```sh
./bin/install-promtool
./bin/install-overhaul
```

## Locally Running the Docker Image

Nelson can be started with the following command from the root of the Nelson source tree.

```
docker run --rm \
  --name nelson-local \
  --env-file /tmp/nelson/nelson.env \
  -p 9000:9000 \
  -v "`pwd`/etc/classpath/revolver/logback.xml":/opt/application/conf/logback.xml \
  -v "`pwd`/etc/development/docker/nelson.cfg":/opt/application/conf/nelson.cfg \
  -v "`pwd`/db":/opt/application/db \
  docker.xxxx.xxxxx.com/units/nelson:latest
```

Where the `nelson.env` file looks like this (but with valid values:

```
NELSON_SECURITY_BLOB=xxxxxxxxxxxx
NELSON_GITHUB_SECRET=xxxxxxxxxxxx
NELSON_GITHUB_CLIENT_ID=xxxxxxxxxxxx
NELSON_DOMAIN=xxxxxxxxxxxx
GITHUB_USER=xxxxxxxxxxxx
GITHUB_TOKEN=xxxxxxxxxxxx
```

<a ref="conventions"><a>

## Conventions

There are a few conventions in play within the *Nelson* codebase:

* `JSON` responses from the API should use `snake_case`. This is because not all client-side scripting languages (namely, javascript) can handle keys that have dashes, and `camelCase` is unsupported.

* Any functions that are going to be called for user or event actions should reside in the `Nelson` object and have a `NelsonK[A]` return value (where `A` is the type you want to return). Functions in this object are meant to assemble results from various other sub-systems (e.g. `Github` and `Storage`) into something usable by clients of the API.

## Administration

There are a few admin tasks in and around Nelson that are important to understand in order to run the system locally, and operate it in production.

### Create a set of namespaces in a datacenter

When adding a datacenter to the system, be sure to create appropriate namesapces for that location too. Without this, deployments will fail as there will be no matching namespace to that which was requested.

```
curl -v -X POST \
-H "Content-type: application/json" \
-H 'Cookie:nelson.session="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"' \
-d '[ "dev", "qa", "prod" ]' \
https://HOST/v1/datacenters/us-east-1/namespaces
```

### Register a manual deployment

Assuming there is a Cassandra service registered as
cass-websrv--4-8-4--infrastructure and you want to make this available
to be depended on as cass-websrv@4.8

```
curl -vL -X POST \
-H "Content-type: application/json" \
-H "Cookie:nelson.session=$NELSON_SESSION" \
-d '{ "datacenter": "everyman", "namespace": "devel", "service_type": "dev-xxx-cass-dev", "version": "4.8.4", "hash": "xxxxxxxxxx", "description": "shared development cassandra", "port": 9042 }'  https://nelson.xxx.xxxxxn.net/v1/deployments

```

