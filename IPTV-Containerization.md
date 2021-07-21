# Overview
<p>IPTV software development lifecycle and deployment runs in a containerized datacenter deployed on The Google Compute Engine (GCE) cloud container service. The purpose of having a containerized datacenter is to isolate  development from corporate network traffic while providing a secure and convenient environment for software engineers. Containers can be torn down and rebuilt quickly without large scale overhead such as memory consumption.<p>
# Set up Docker

1. Set up environment vars for Docker interaction using a username / password combination:

```
export MARTIN_DOCKER_USERNAME=XXXXXXXXXXXX
export MARTIN_DOCKER_PASSWORD=XXXXXXXXXXXX
export MARTIN_DOCKER_HOST=XXXXXXXXXXXX
```

2.  Add a line to your `/etc/hosts` so `martin.local` domain points to your local loopback interface.

```
127.0.0.1 martin.local
```

3. Start the Martin service by using the following command inside your SBT shell:

```
http/re-start
```

4. Open your browser at [martin.local:9000](http://martin.local:9000) to confirm the service is operational.

### Running tests

To run tests, you must have `promtool` and `overhaul` available in your path. Run the scripts to fetch `promtool` and `overhaul` and install to `/usr/local/bin`:

```sh
./bin/install-promtool
./bin/install-overhaul
```

```
docker-machine status default
```

If the `default` machine isn't already running, you should be able to start it.

```
docker-machine start default
```
```
ping $(docker-machine ip default)
```

You need to configure some Docker environment variables in `docker-machine env default`.

```
eval $(docker-machine env default)
```

All images are stored in a private registry, but there is a primary development repository, and in order to configure it you must tell docker how to login to it. The following is an example:

```
docker login -u myuser -p mypass -e myemail docker.xxxx.null.net
```

This will write a JSON configuration file to `~/.docker/config.json`, which contains the login credentials you just provided, and is a standard Docker point of configuration.

Verify your installation with the following image pull.

```
docker pull docker.xxxx.xxxx.com/xxxxx/build-name-3-2-jdk8

<h1>Container Orchestration</h1>
Martin is a homegrown IPTV container orchestration tool deployed inside the datacenters and maintained inside your source code repo in Git.<p>

Setting up Docker is the first step in IPTV containerization. Your container will sync with Martin's runtime scheduler and Travis CI/CD build tool.<p>
<p>
# Setup

<p>Martin is implemented with OAuth. It requires installing in your Git repo.</p>

<p>Martin requires an HTTPS domain with a callback URL of: <code>https://your.martin.domain.net/auth/exchange</code>.</p>

<p>Take the <code>clientId</code> and <code>clientSecret</code> supplied by GitHub and add them to the Martin configuration. This process works equally well on both <a href="https://github.com">github.com</a> and GitHub Enterprise.</p>

<p>After completion of the above steps you will be able to browse to the Martin URL and login using your Git account. If you encounter problems during this setup process, check Martin's logs for anomalies.</p>

<p>Martin uses the following minimum requirements:</p>

<ul>
<li>8-16GB of RAM</li>
<li>100GB of disk space (preferably SSDs)</li>
<li>Ubuntu 15.10 (Docker runs faster on Debian bases)</li>
</ul>
```
### Locally Running the Docker Image

Automate Martin using following command from the root of the Martin source tree.

```
docker run --rm \
  --name martin-local \
  --env-file /tmp/martin/martin.env \
  -p 9000:9000 \
  -v "`pwd`/etc/classpath/revolver/logback.xml":/opt/application/conf/logback.xml \
  -v "`pwd`/etc/development/docker/martin.cfg":/opt/application/conf/martin.cfg \
  -v "`pwd`/db":/opt/application/db \
  docker.xxxx.xxxxx.com/units/martin:latest
```

The `martin.env` file resembles:

```
MARTIN_SECURITY_BLOB=xxxxxxxxxxxx
MARTIN_GITHUB_SECRET=xxxxxxxxxxxx
MARTIN_GITHUB_CLIENT_ID=xxxxxxxxxxxx
MARTIN_DOMAIN=xxxxxxxxxxxx
GITHUB_USER=xxxxxxxxxxxx
GITHUB_TOKEN=xxxxxxxxxxxx
```

### Administration

Admin tasks facilitate running the systems locally and production operations.

#### Create a set of namespaces in thea datacenter

When adding a datacenter to the system, be sure to create appropriate namesapces for that location.

```
curl -v -X POST \
-H "Content-type: application/json" \
-H 'Cookie:martin.session="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"' \
-d '[ "dev", "qa", "prod" ]' \
https://HOST/v1/datacenters/us-east-1/namespaces
```

#### Register a manual deployment

You will need a Cassandra service registered as cass-websrv--4-8-4--infrastructure and you want to make this available to be depended on as cass-websrv@4.8

```
curl -vL -X POST \
-H "Content-type: application/json" \
-H "Cookie:martin.session=$NELSON_SESSION" \
-d '{ "datacenter": "everyman", "namespace": "devel", "service_type": "dev-xxx-cass-dev", "version": "4.8.4", "hash": "xxxxxxxxxx", "description": "shared development cassandra", "port": 9042 }'  https://nelson.xxx.xxxxxn.net/v1/deployments

```

### Launching Containers

<p>The Docker commands used to start the system:</p>

<pre><code>docker run --name martin \
 --log-driver journald \
 --env-file martin.env \
 -p 8080:9000 \
 -v /path/to/db:/opt/application/db \
 -v /var/run/docker.sock:/opt/application/docker.sock \
 -v /path/to/.docker/config.json:/root/.docker/config.json:ro
 -v /etc/localtime:/etc/localtime:ro
 -v /path/to/datacenters.cfg:/opt/application/conf/datacenters.cfg:ro
 /martin:latest
</code></pre>

<div class="alert alert-warning" role="alert">
The database is a <a href="http://www.h2database.com/">H2</a> file-based datastore.</div>

<p>Martin requires a set of environment variables and the contents of <code>martin.env</code>:</p>

<pre><code>MARTIN_SECURITY_BLOB=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
MARTIN_GITHUB_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxx
MARTIN_GITHUB_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxx
MARTIN_GITHUB_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxx
MARTIN_DOMAIN=your.nelson.domain.com
</code></pre>

### Authorizing with Git

<p>Martin uses the following convention regarding how it resolves credential paths, from a <code>root</code> of your choosing. The following example assumes <code>myorg</code> is the <code>root</code>:</p>

<pre><code>myorg/&lt;namespace&gt;/&lt;resource&gt;/creds/&lt;unitName&gt;
</code></pre>

<p>The variable parts of this path are relevant to Martin:</p>

<ul>
<li><code>&lt;namespace&gt;</code>: one of <code>dev</code>, <code>qa</code>, <code>prod</code>.</li>
<li><code>&lt;resource&gt;</code>: the name of a resource, like <code>mysql</code></li>
<li><code>&lt;unitName&gt;</code>: the name of the unit being deployed, for example <code>howdy-http</code></li>
</ul>

# Travis CI
Travis CI is integrated into the IPTV environment for generating builds. Configure the `.travis.yml` file to point to the root of your Git repository:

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

</div>