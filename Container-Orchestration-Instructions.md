<h1 id="overview" data-subheading-of="operator-guide">Overview</h1>
<p>Martin is a software application lifecycle and deployment orchestration tool to support a containerized datacenter. The purpose of having a containerized datacenter is to isolate app development from network traffic while providing a secure and convenient development environment for software engineers. By packaging apps within containers, all runtime executions run exclusively in a datacenter with the same functionality as it would on a device. Containers can be torn down and rebuilt quickly. Having this capability is essential for application development with large scale overhead such as memory consumption and testing needs.<p>

Martin can be deployed on bare metal with a systemd unit, or on a cloud container service such as AWS ECS, GCE, Azure, and Digital Ocean. Martin is intended to be deployed to as many datacenters as needed. inside your source code repo in GitHub.<p>

<p>
<h1>Environment Compatibility</h1>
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

<h3 id="install-launching" class="linkable">Launching Containers</h3>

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

<h1 id="ops-credentials" data-subheading-of="operator-guide">Credentials</h1>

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

## Travis CI
Travis CI is used for generating builds and functional testing. The Travis CI installation is located at [https://travis.null.net](https://travis.null.net). 

Enabling a build for a GitHub repository requires that you have admin rights to the repo. For repositories that you do not own you can access builds and logs but not control the build directly. If you want to enable a build for a repository not in your own user-space on GitHub then you must be added as a <a href="https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/">repository collaborator</a>.

For most Scala-based projects, a .travis.yml is all you need to generate builds. Place this file in the root of your Github repository in a file named `.travis.yml`:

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