<h1 id="travis" data-subheading-of="getting-started">
  Travis CI
</h1>

Travis CI installation is [located here](https://travis.null.net).  You will need a valid Github account in order to access it. Travis is intended for doing builds and functional testing: that is, everything should be self-contained to Travis, and it is not a catch-all location for arbitrary automation in the way Jenkins can too frequently be used. Travis is exceedingly simple to use, and to get started you simply need to enable a build for one of your projects.

Enabling a build for a given repository requires that you have admin rights to said repo. With the way our [organization](https://github.null.net) has its teams setup, this means that you can enable builds for any repository which your team owns. For repositories that you do not own, but have visibility on, you can access builds and logs, but not control the build directly (as its not your team responsibility).

<div class="alert alert-warning" role="alert">
<strong>Warning</strong> If you want to enable a build for a repository in your own user-space on github (e.g <a href="https://github.xxxx.xxxxx.net/tim/howdy">tim/howdy</a> then the <code>travis</code> Github user must be added as <a href="https://help.github.com/articles/adding-collaborators-to-a-personal-repository/">repository collaborator</a>)
</div>

For most Scala-based projects, the following .travis.yml is all you need to get started. Place this file in the root of your Github repository in a file called `.travis.yml`:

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
  - find $HOME/.ivy2 -name "ivydata-*.properties" | xargs rm

cache:
  directories:
    - $HOME/.ivy2/cache
    - $HOME/.sbt/boot/scala-$TRAVIS_SCALA_VERSION

```

Travis supports a wide variety of languages and platforms. If you require a build environment that is customized then we can create a build container for that purpose. refer to the [infrastructure engineering team](mailto:xxxx.ixxxxx.infrastructure@xxxxx.com) if you have such a need.

<h1 id="nelson" data-subheading-of="getting-started">
  Nelson
</h1>

Nelson is any automated deployment orchestration tool for virtual data center administration. 

<a ref="development"><a>

## Locally running with SBT

First, obtain a PAT for Github here: [settings/tokens](https://github.xxxx.xxxx.net/settings/tokens) - once you have this, add it to your `~/.bash_profile`, along with a couple of other values like so:

```
# obtain these values from one of your friendly coworkers
export NELSON_GITHUB_SECRET=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
export NELSON_GITHUB_TOKEN=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
# the value here should be the PAT that you got from Github
export GITHUB_TOKEN="XXXXXXXXXXXXXXXXXX"
```

Next, setup environment vars for nomad / docker interaction. Currently this is a username / password combination:

```
export NELSON_NOMAD_DOCKER_USERNAME=XXXXXXXXXXXX
export NELSON_NOMAD_DOCKER_PASSWORD=XXXXXXXXXXXX
export NELSON_NOMAD_DOCKER_HOST=XXXXXXXXXXXX
```

Next, add a line to your `/etc/hosts` such that you have a `nelson.local` domain pointing to your local loopback interface. This looks like:

```
127.0.0.1 nelson.local
```

Then you can start the Nelson service with the following command inside your SBT shell:

```
http/re-start
```

With this running, you can now open your browser at [nelson.local:9000](http://nelson.local:9000) and the service should be fully operational.

Enjoy!

## Running tests

To run tests, you must have `promtool` and `overhaul` available on
your path.  Developers on a Mac may run these scripts to fetch
`promtool` and `overhaul` and install to `/usr/local/bin`:

```sh
./bin/install-promtool
./bin/install-overhaul
```

## Locally running the docker image

If you're running docker on OSX, its possibly that your boot2docker/docker-machine does not have enough entropy to run the container (as we're using SecureRandom). If this is the case, then you can run the following container to augment the random number generation usign the following:

```
docker pull harbur/haveged
docker run --privileged -d harbur/haveged
```
Nelson can be started with the following command (assuming you're in the root of the nelson soruce tree):

```
docker run --rm \
  --name nelson-local \
  --env-file /tmp/nelson/nelson.env \
  -p 9000:9000 \
  -v "`pwd`/etc/classpath/revolver/logback.xml":/opt/application/conf/logback.xml \
  -v "`pwd`/etc/development/docker/nelson.cfg":/opt/application/conf/nelson.cfg \
  -v "`pwd`/db":/opt/application/db \
  docker.iptv.oncue.com/units/nelson:latest
```

Where the `nelson.env` file looks like this (but with valid values, naturally):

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

There are a few conventions at play within the *Nelson* codebase:

* `JSON` responses from the API should use `snake_case`. This is because not all client-side scripting languages (namely, javascript) can handle keys that have dashes, and `camelCase` just reminds me too much of Java.

* Any functions that are going to be called for user or event actions should reside in the `Nelson` object and have a `NelsonK[A]` return value (where `A` is the type you want to return). Functions in this object are meant to assemble results from various other sub-systems (e.g. `Github` and `Storage`) into something usable by clients of the API.

<a ref="administrivia"><a>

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

Assuming there is a cassandra service registered with consul as
cass-websrv--4-8-4--infrastructure and you want to make this available
to be depended on as cass-websrv@4.8

```
curl -vL -X POST \
-H "Content-type: application/json" \
-H "Cookie:nelson.session=$NELSON_SESSION" \
-d '{ "datacenter": "everyman", "namespace": "devel", "service_type": "dev-xxx-cass-dev", "version": "4.8.4", "hash": "mtq2odqzndc0mg", "description": "shared development cassandra", "port": 9042 }'  https://nelson.xxx.xxxxxn.net/v1/deployments

```

<a ref="documentation"><a>

## Locally testing documentation

There are a couple of options for testing documentation locally. First you need to install [Hugo](https://gohugo.io/), which is a single, native binary and just needs to be present on your `$PATH`.

The most convenient method for viewing documentation locally is to run via SBT using the following command:

```
sbt docs/previewSite
```

This will open your default web browser with the documentation site, which is handy for locally viewing the docs. It does however *not* support dynamic reloading of pages when the source changes. Luckily this is supported by Hugo, and can easily be run with a script locally:

```
cd docs/src/hugo
hugo server -w -b 127.0.0.1 -p 4000
```

Hugo will automatically refresh the page when the source files are changed, which can be very helpful when one is iterating on the documentation site over time.

<h1>Nelson-cli</h1>

## Getting Started

To use nelson-cli, run the following.

```
curl -GqL https://nelson.xxxx.xxxxx.net/cli | bash
```

This script will download and install the latest version and put it on your `$PATH`. We do not endorse piping scripts from the wire to `bash`, and you should read the script before executing the command. It will:

1. Fetch the latest version from Nexus
2. Verify the SHA1 sum
3. Extract the tarball
4. Copy nelson to `/usr/local/bin/nelson`

It is safe to rerun this script to keep nelson-cli current. If you have the source code checked out locally, you need only execute: `scripts/install-nelson-cli` to install the latest version of nelson-cli.  

Then you're ready to use the CLI. The first command you should execute after install is `login` which allows you to securely interact with the remote *Nelson* service. To do this, you just need to follow these steps:

1. [Obtain a Github personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/)
2. Set the Github token into your environment: `export GITHUB_TOKEN=XXXXXXXXXXXXXXXX`
3. `nelson login nelson.yourcompany.com`, then you're ready to start using the other commands! If you're running the *Nelson* service insecurely - without SSL - then you need to pass the `--disable-tls` flag to the login command.

> ⛔ Note that currently the Nelson client can only be logged into *one* remote *Nelson* service at a time. ⛔

The below set of commands are the currently implemented set:

### System Operations

```
# display the current user information
$ nelson whoami

# list the available clean policies on this remote nelson
$ nelson system cleanup-policies

# fully explicit login
$ nelson login --token 1f3f3f3f3 nelson.yourdomain.com

# read token from environment variable GITHUB_TOKEN, explicit host
$ nelson login nelson.yourdomain.com

# read token from env var GITHUB_TOKEN and host from NELSON_ADDR
$ nelson login

# for testing with a local server, you can do:
$ nelson login --disable-tls --token 1f3f3f3f3 nelson.local:9000
```

### Datacenter Operations

```
# list the available nelson datacenters
$ nelson datacenters list

# just an alias for the above
$ nelson dcs list
```

### Unit Operations

```
# show the units deployed in a given datacenter
$ nelson units list --namespaces dev --datacenters us-west-2

# show the units available in several datacenters
$ nelson units list --namespaces dev --datacenters us-west-2,us-west-1

# show the units available in all datacenters for a given namespace
$ nelson units list --namespaces dev

# show the units available in all datacenters for a given namespace and status
$ nelson units list --namespaces dev --statuses deploying,ready,deprecated

# show the units that have been terminated by nelson in a given namespace
$ nelson units list --namespaces dev --statuses terminated

# deprecate a specific unit and feature version
$ nelson units deprecate --unit foo --version 1.2

# take a deployment from one namespace and commit it to the specified target namespace
$ nelson units commit -- foo --version 1.2.3 --target qa

```

### Stack Operations

```
# show the stacks deployed in a given datacenter
$ nelson stacks list --namespaces dev --datacenters us-west-2

# show the stacks available in several datacenters
$ nelson stacks list --namespaces dev --datacenters us-west-2,us-west-1

# show the stacks available in all datacenters for a given namespace
$ nelson stacks list --namespaces dev

# show the stacks available in all datacenters for a given namespace and status
$ nelson stacks list --namespaces dev --statuses deploying,ready,deprecated

# show the stacks that have been terminated by nelson in a given namespace
$ nelson stacks list --namespaces dev --statuses terminated

# redeploy a very specific deployment id
$ nelson stacks redeploy b8ff485a0306

# inspect a very specific deployment
$ nelson stacks inspect b8ff485a0306

# show the deployment log for a given deployment id
$ nelson stacks fs 02481438b432
```

### Loadbalancer Operations

```
# list the loadbalancers
nelson lbs list -ns dev -d us-east-1
nelson lbs list -ns dev

# remove a loadbalancer
nelson lbs down 04dsq452xvq

# create a new loadbalancer
nelson lbs up --name howdy-lb --major-version 1 --datacenter us-east-1 --namespace dev
nelson lbs up -n howdy-lb -mv 1 -d us-east-1 -ns dev
```

The following commands are currently being developed:

```
$ nelson stack deploy --manual

# list the workflows availabe in the remote nelson
$ nelson workflows inspect --type job quasar

# inspect a specific unit; showing dependencies and crap
$ nelson units inspect howdy-batch-0.3

# list me all the deployments, in all datacenters for this unit name
$ nelson stacks list --unit howdy-batch-0.3

```

## Development


1. `brew install go` - install the Go programming language:
1. `go get github.com/constabulary/gb` - install the `gb` build tool
1. `go get github.com/codeskyblue/fswatch` - install `fswatch` so we can do continuous compilation
1. `alias fswatch="$GOPATH/bin/fswatch"`
1. `fswatch`

This should give continuous compilation without the tedious need to constantly restart `gb build`





