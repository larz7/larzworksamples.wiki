<h1 id="operator-guide" class="page-header">Operator Guide</h1>

<p><em>Nelson</em> is typically deployed on-premises and should be co-located with network line of sight
with either github.com or your github enterprise; wherever you are storing your source code.
<em>Nelson</em> itself deploys as a docker container, so can be deployed pretty much anywhere, regardless of if its on bare metal with a systemd unit, or on a cloud container service like <a href="https://aws.amazon.com/ecs/">AWS ECS</a> or <a href="https://cloud.google.com/container-engine/">GCE</a>.</p>

<h2 id="install-machine" data-subheading-of="operator-guide">Machine Setup</h2>

<p><em>Nelson</em> does not have a huge set of requirements - it is a fairly lightweight process. Most of
the tasks that <em>Nelson</em> is doing require CPU cycles and memory. With that being said,
propagating the docker containers from the stage registry to the remote locations can result
in the docker daemon using a lot of space on disk. With this in mind, the following specs are recommended:</p>

<ul>
<li>8-16GB of RAM</li>
<li>100GB of disk space (preferably SSDs)</li>
<li>Ubuntu 15.10 (never use a redhat OS for running docker - debian bases are orders of magnitude faster when running docker)</li>
</ul>

<h3 id="install-launching" class="linkable">Launching Containers</h3>

<p>Typically one will be operating Nelson using a systemd unit, but Nelson can be run in any way that makes most
sense for your environment. The Docker command you use to start the system should look something like this:</p>

<pre><code>docker run --name nelson \
 --log-driver journald \
 --env-file nelson.env \
 -p 8080:9000 \
 -v /path/to/db:/opt/application/db \
 -v /var/run/docker.sock:/opt/application/docker.sock \
 -v /path/to/.docker/config.json:/root/.docker/config.json:ro
 -v /etc/localtime:/etc/localtime:ro
 -v /path/to/datacenters.cfg:/opt/application/conf/datacenters.cfg:ro
 /nelson:latest
</code></pre>

<div class="alert alert-warning" role="alert">
The database is a simple <a href="http://www.h2database.com/">H2</a> file-based datastore. Nelson is intended to be running solo and currently does not support clustering at this time.
</div>

<p>Nelson requires a set of environment variables to be filled out, and the contents of the aforementioned <code>nelson.env</code> is as follows:</p>

<pre><code>NELSON_SECURITY_BLOB=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
NELSON_GITHUB_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_GITHUB_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_GITHUB_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_DOMAIN=your.nelson.domain.com
</code></pre>

<h3 id="install-authorize" class="linkable">Authorize with Github</h3>

<p><em>Nelson</em> is implemented as a Github OAuth application, and it requires a one-time setup when installing it into your Github organization. If you are not familiar with how to setup a Github application, please see the <a href="https://developer.github.com/guides/basics-of-authentication/">github documentation site</a> for details.</p>

<p><em>Nelson</em> should be registered with the exact domain on which the nelson process runs (take care select the right protocol - http vs https), and the callback URL should be: <code>https://your.nelson.domain.net/auth/exchange</code>. From a networking standpoint, provided Github can see</p>

<p>Be sure to take the <code>clientId</code> and <code>clientSecret</code> supplied by Github and add them to the nelson configuration mentioned above. This process should work equally well on both <a href="https://github.com">github.com</a> and Github Enterprise.</p>

<h3 id="install-done" class="linkable">Installation Complete</h3>

<p>With those steps complete, you should be able to browse to the Nelson URL and login using your Github account. If you encounter problems during this setup process, please check the logs from the <em>Nelson</em> container.</p>

<h2 id="ops-credentials" data-subheading-of="operator-guide">Credentials</h2>

<p>In order to provide user applications with credentials at runtime, a back end must be provisioned in <a href="https://www.vaultproject.io/">Vault</a>. This can either by one of the provided secret backends which generate credentials dynamically, or a generic backend for an arbitrary credential blob. Nelson is using the following convention regarding how it resolves credential paths, from a <code>root</code> of your choosing. The following example assumes <code>myorg</code> is the <code>root</code>:</p>

<pre><code>myorg/&lt;namespace&gt;/&lt;resource&gt;/creds/&lt;unitName&gt;
</code></pre>

<p>The variable parts of this path mean something to Nelson:</p>

<ul>
<li><code>&lt;namespace&gt;</code>: one of <code>dev</code>, <code>qa</code>, <code>prod</code>.</li>
<li><code>&lt;resource&gt;</code>: the name of a resource, like <code>mysql</code></li>
<li><code>&lt;unitName&gt;</code>: the name of the unit being deployed, for example <code>howdy-http</code></li>
</ul>

<p>If a unit does not have access to a resource within a given namespace, the secret will not exist.  All secrets at these paths can be expected to contain fields named <code>username</code> and <code>password</code>.  Extended properties depend on the type of <a href="https://www.vaultproject.io/docs/auth/index.html">auth backend</a> holding the secret, so as an operations team member you have a responsibility to ensure that the credentials you are providing are necessary, and to engage security team advice if you are not certain about access requirements.</p>

<p>In order to obtain the credentials in your container runtime, it is typically expected that users will leverage <a href="https://github.com/hashicorp/consul-template">consul-template</a> to render their credentials. Consul Template has built in support for extracting credentials from Vault, so the amount of user-facing integration work is very minimal.</p>

The internal Vault has the root path of <code>/code</code>, so be sure to use that prefix if you reference a vault path in your consul-template templates. For example, a full path might be <code>/code/dev/cassandra-4-2/xxxx</code>, or something similar. Your operations staff can assist with specific queries you might have.
</div>