<h1 id="overview" data-subheading-of="operator-guide">Overview</h1>
<p>Martin is a software application lifecycle and deployment orchestration tool to support a containerized datacenter. The purpose of having a containerized datacenter is to isolate app development from network traffic while providing a secure and convenient development environment for software engineers. By packaging apps within containers, all runtime executions run exclusively in a datacenter with the same functionality as it would on a device. Containers can be torn down and rebuilt quickly. Having this capability is essential for application development with large scale overhead such as memory consumption and testing needs.<p>

Martin can be deployed on bare metal with a systemd unit, or on a cloud container service such as AWS ECS, GCE, Azure, and Digital Ocean. Martin is intended to be deployed to as many datacenters as needed. inside your source code repo in GitHub.<p>

<p>
<h1>Container Orchestration</h1>
Martin configuration details are maintained in a manifest file that Martin uses to receive its instructions. The manifest is treated the same as any code checkin to your application repo. Adopting this approach offers reduced deployment risk. Every change to the system has an audit trail. Changes can be backed out independently when the need arises. There is also a reduced security risk with this approach. Container images used at runtime and the container registry are not cached. Martin does not store metadata so your security posture is improved when conducting security audits of your development environment. The metadata Martin requires is automatically generated and flushed after each deployment.
<p>

* You can utilize Martin in concert with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a>.
* You can use any runtime scheduler with Martin.
* You can use any CI/CD build tool with Martin.

<h1 id="install-machine" data-subheading-of="operator-guide">Setup</h1>

<p>Martin processes require low CPU cycles and memory. However, propagating the Docker containers from the stage registry can result in the Docker daemon consuming considerable space on disk. The following specs are recommended:</p>

<ul>
<li>8-16GB of RAM</li>
<li>100GB of disk space (preferably SSDs)</li>
<li>Ubuntu 15.10 (Docker runs faster on Debian bases)</li>
</ul>
### Locally running with SBT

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

### Locally Running the Docker Image

Automate Martinusing following command from the root of the Martin source tree.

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

<a ref="conventions"><a>

### Conventions

* `JSON` responses from the API should use `snake_case`. This is because not all client-side scripting languages (namely, javascript) can handle keys that have dashes, and `camelCase` is unsupported.

* Any functions that are going to be called for user or event actions should reside in the `Martin` object and have a `Martin[A]` return value where `A` is the type you want to return. Functions in this object are meant to assemble results from various other sub-systems such as `Git` and `Storage`) into something usable by clients of the API.

### Administration

Admin tasks facilitate running the system locally and operating Martin in production.

#### Create a set of namespaces in a datacenter

When adding a datacenter to the system, be sure to create appropriate namesapces for that location too. Without this, deployments will fail as there will be no matching namespace to that which was requested.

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

<h3 id="install-authorize" class="linkable">Authorizing with GitHub</h3>

<p>Martin is implemented with OAuth. It requires installing in your Github repo. If you are not familiar with how to set up a Github application, refer to the <a href="https://developer.github.com/guides/basics-of-authentication/">github documentation site</a> for details.</p>

<p>Martin requires an HTTPS domain with a callback URL of: <code>https://your.martin.domain.net/auth/exchange</code>.</p>

<p>Take the <code>clientId</code> and <code>clientSecret</code> supplied by GitHub and add them to the Martin configuration. This process works equally well on both <a href="https://github.com">github.com</a> and GitHub Enterprise.</p>

<h3 id="install-done" class="linkable">Problems with Installation</h3>

<p>After completion of the above steps you will be able to browse to the Martin URL and login using your GitHub account. If you encounter problems during this setup process, check the logs from the Martin container.</p>

# Credentials

<p>In order to provide user applications with credentials at runtime, a back end must be provisioned in <a href="https://www.vaultproject.io/">Vault</a>. This can either by one of the provided secret back ends which generate credentials dynamically, or a generic backend for an arbitrary credential blob. Martin is using the following convention regarding how it resolves credential paths, from a <code>root</code> of your choosing. The following example assumes <code>myorg</code> is the <code>root</code>:</p>

<pre><code>myorg/&lt;namespace&gt;/&lt;resource&gt;/creds/&lt;unitName&gt;
</code></pre>

<p>The variable parts of this path are relevant to Martin:</p>

<ul>
<li><code>&lt;namespace&gt;</code>: one of <code>dev</code>, <code>qa</code>, <code>prod</code>.</li>
<li><code>&lt;resource&gt;</code>: the name of a resource, like <code>mysql</code></li>
<li><code>&lt;unitName&gt;</code>: the name of the unit being deployed, for example <code>howdy-http</code></li>
</ul>

<p>If a unit does not have access to a resource within a given namespace, the secret will not exist. All secrets at these paths can be expected to contain fields named <code>username</code> and <code>password</code>. Extended properties depend on the type of <a href="https://www.vaultproject.io/docs/auth/index.html">auth backend</a> holding the secret, so as an operations team member you have a responsibility to ensure that the credentials you are providing are necessary, and to engage security team advice if you are not certain about access requirements.</p>

<p>In order to obtain the credentials in your container runtime, it is typically expected that users will leverage <a href="https://github.com/hashicorp/consul-template">consul-template</a> to render their credentials. Consul Template has built in support for extracting credentials from Vault, so the amount of user-facing integration work is very minimal.</p>

The internal Vault has the root path of <code>/code</code>, so be sure to use that prefix if you reference a vault path in your consul-template templates. For example, a full path might be <code>/code/dev/cassandra-4-2/xxxx</code>, or something similar. Your operations staff can assist with specific queries you might have.</p>

# Travis CI
Travis CI is used for generating builds and functional testing. Place the .travis.yml file in the root of your Git repository in a file named `.travis.yml`:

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