## Overview
This document describes the basic setup and configuration requirements to use Travis and Nelson, the primary build and deployment tools used within the engineering team.  



## Nelson Container Orchestration Tool
Nelson is an automated deployment tool that functions within a containerized architecture. See <a href="https://github.com/larz7/larzworksamples/wiki/Container-Orchestration-Instructions">Nelson docs</a> for reference.

<a ref="development"><a>

### Locally running with SBT

First, set up environment vars for Docker interaction. Currently this is a username / password combination:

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

### Running tests

To run tests, you must have `promtool` and `overhaul` available on your path.  Developers on a Mac can run the scripts to fetch `promtool` and `overhaul` and install to `/usr/local/bin`:

```sh
./bin/install-promtool
./bin/install-overhaul
```

### Locally Running the Docker Image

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

The `nelson.env` file looks like this (but with valid values):

```
NELSON_SECURITY_BLOB=xxxxxxxxxxxx
NELSON_GITHUB_SECRET=xxxxxxxxxxxx
NELSON_GITHUB_CLIENT_ID=xxxxxxxxxxxx
NELSON_DOMAIN=xxxxxxxxxxxx
GITHUB_USER=xxxxxxxxxxxx
GITHUB_TOKEN=xxxxxxxxxxxx
```

<a ref="conventions"><a>

### Conventions

There are a few conventions in play within the *Nelson* codebase:

* `JSON` responses from the API should use `snake_case`. This is because not all client-side scripting languages (namely, javascript) can handle keys that have dashes, and `camelCase` is unsupported.

* Any functions that are going to be called for user or event actions should reside in the `Nelson` object and have a `NelsonK[A]` return value (where `A` is the type you want to return). Functions in this object are meant to assemble results from various other sub-systems (e.g. `Github` and `Storage`) into something usable by clients of the API.

### Administration

There are a few admin tasks in and around Nelson that are important to understand in order to run the system locally, and operate it in production.

#### Create a set of namespaces in a datacenter

When adding a datacenter to the system, be sure to create appropriate namesapces for that location too. Without this, deployments will fail as there will be no matching namespace to that which was requested.

```
curl -v -X POST \
-H "Content-type: application/json" \
-H 'Cookie:nelson.session="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"' \
-d '[ "dev", "qa", "prod" ]' \
https://HOST/v1/datacenters/us-east-1/namespaces
```

#### Register a manual deployment

Assuming there is a Cassandra service registered as
cass-websrv--4-8-4--infrastructure and you want to make this available
to be depended on as cass-websrv@4.8

```
curl -vL -X POST \
-H "Content-type: application/json" \
-H "Cookie:nelson.session=$NELSON_SESSION" \
-d '{ "datacenter": "everyman", "namespace": "devel", "service_type": "dev-xxx-cass-dev", "version": "4.8.4", "hash": "xxxxxxxxxx", "description": "shared development cassandra", "port": 9042 }'  https://nelson.xxx.xxxxxn.net/v1/deployments

```

