<h1 id="overview" class="page-header">Overview</h1>

<p>Nelson aims to be a fully automated deployment orchestration tool for your
datacenter schudling system. By requiring your runtime environment to have a scheudler, your datacenter systems can focus on utilization, whilst <em>Nelson</em> focuses on application lifecycle and overall deployment orchestration. <em>Nelson</em> can deploy your applications to any number of datacenters, right from your office, and without button-pressing intervention.</p>

<h3 id="overview-philosophy">
  Philosophy
  <a class="anchor" href="#overview-philosophy" aria-hidden="true">
    <span class="glyphicon glyphicon-link" aria-hidden="true"></span>
  </a>
</h3>

<ul>
<li>Uniformity is highly desirable / advantageous.</li>
<li>Automate absolutely every part of the system.</li>
<li>Automated lifecycle management is key to providing a holistic, scalable solution.</li>
<li>Batch and streaming &ldquo;jobs&rdquo; need to be first-class members of platform infrastructure.</li>
<li>Manual promotion to &ldquo;production&rdquo; is high-cost; the &ldquo;last-mile&rdquo; of release management usually causes 90% of the friction.</li>
<li>Support for &ldquo;push to deploy&rdquo; workflows, for those not comfortable with continuous deployment.</li>
</ul>

<h3 id="overview-features">
  Features
  <a class="anchor" href="#overview-features" aria-hidden="true">
    <span class="glyphicon glyphicon-link" aria-hidden="true"></span>
  </a>
</h3>

<ul>
<li>Fully integrated with Github or Github Enterprise - no additional login to remember.</li>
<li>Developer-driven, completely automated build+release workflow. Build and deploy steps are revisioned as code.</li>
<li>Supports multiple cluster managers: <a href="https://www.nomadproject.io/">Hashicorp Nomad</a> and <a href="http://mesos.apache.org/">Apache Mesos</a> (Marathon &amp; Chronos).</li>
<li>Deploy any arbitrary <a href="https://www.docker.com">Docker</a> container.</li>
<li>Employes secure introduction for safe distribution of credentials.</li>
<li>State of the art runtime routing via <a href="https://lyft.github.io/envoy/">Envoy</a>.</li>
<li>Integrated support for alert definition and propagation via <a href="https://prometheus.io/">Prometheus</a>.</li>
</ul>

<h3 id="overview-workflow">
  Workflow
  <a class="anchor" href="#overview-workflow" aria-hidden="true">
    <span class="glyphicon glyphicon-link" aria-hidden="true"></span>
  </a>
</h3>

<p><em>Nelson</em> essentially splits the build-&gt;deploy-&gt;release phases into two major parts:
firstly, the building, testing and propagating of containers, and secondly, the deployment,
validation and migration of traffic. These are the two major parts of the system, and each
has distinctly different properties. The following diagram attempts to give a high-level
view of the first major part of the workflow; building, testing and propagating of containers.</p>

<div class="clearing">
  <img src="images/high-level-workflow.png" />
  <small><em>Figure 1.0: workflow overview</em></small>
</div>

<p>As you can see, there are a range of automated steps at every phase of the build and release pipeline. Nelson ensures that it is fetching most-everything from the tagged Github repository, and only the most minimal element of metadata generated in the resulting release is needed to conduct a deployment. Nelson does not care what language your application is built with, or how it is tooled: as a user you are free to integrate however you like, but we provide some tools to make doing so easy.</p>

<div class="alert alert-info" role="alert">
  <strong>Enhancement</strong> When conducting builds on Travis provide a super-smooth point of integration for users. The metadata Nelson requires is automatically generated and published with each Github Release. If you're working on a project that is not using `sbt` (or indeed, a language other than Scala), you can leverage the Slipway project to create Nelson metadata and produce a Github release, thus triggering the Nelson workflow.
</div>

<h1 id="user-guide" class="page-header">User Guide</h1>

<p>This user guide covers the information that a user should make themselves familiar with to both get started with Nelson, and also get the most out of the system. Certain parts of <em>Nelson</em> have been covered in more detail than would be typical for an entry-level user guide, but this is to make sure users are fully aware of the choices they are making when building out their deployment specification.</p>

<h2 id="user-guide-instalation" data-subheading-of="user-guide">Instalation</h2>

<p>The primary route for interacting with Nelson is via a command line client, and installing and using the client is super easy. The command line client provides most of the functionaltiy the majority of users would want of Nelson. A future version of Nelson will also have a web-based user experience, which will have more stastical reporting functions and tools for auditing.</p>

<p>If you just want to use nelson-cli, then run the following to install it:</p>

<pre><code>curl -GqL https://nelson.xxxx.xxxxx.net/cli | bash
</code></pre>

<p>This script will download and install the latest version and put it on your <code>$PATH</code>. We do not endorse piping scripts from the wire to <code>bash</code>, and you should read the script before executing the command. It will:</p>

<ol>
<li>Fetch the latest version from Nexus</li>
<li>Verify the SHA1 sum</li>
<li>Extract the tarball</li>
<li>Copy nelson to <code>/usr/local/bin/nelson</code></li>
</ol>

<p>It is safe to rerun this script to keep nelson-cli current. Before getting started, ensure that you have followed these instructions the first time you install:</p>

<ol>
<li><a href="https://help.github.com/articles/creating-an-access-token-for-command-line-use/">Obtain a Github personal access token</a></li>
<li>Set the Github token into your environment: <code>export GITHUB_TOKEN=XXXXXXXXXXXXXXXX</code></li>
<li><code>nelson login nelson.xxxx.xxxxx.net</code>, then you&rsquo;re ready to start using the other commands! If you&rsquo;re running the <em>Nelson</em> service insecurely - without SSL - then you need to pass the <code>--disable-tls</code> flag to the login command.</li>
</ol>

<p>Then you&rsquo;re ready to use the CLI. The first command you should execute after install is <code>nelson login</code> which allows you to securely interact with the remote <em>Nelson</em> service.</p>

<div class="alert alert-warning" role="alert">
⛔ Note that currently the Nelson client can only be logged into <strong>one</strong> remote <em>Nelson</em> service at a time.
</div>

<h2 id="user-guide-terminology" data-subheading-of="user-guide">Terminology</h2>

<p>In order to understand the rest of this user guide, there are a set of terms that are useful to understand:</p>

<table class="table table-striped">
  <thead>
    <tr>
      <td width="15%"><strong>Term</strong></td>
      <td><strong>Description</strong></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><em>Repository</em></td>
      <td>References one source code repository: this may contain multiple unit kinds, but represents one canonical release workflow (i.e. all units in the repository are updated and released together).</td>
    </tr>
    <tr>
      <td><em>Scheduler</em></td>
      <td>The element within the datacenter that actually makes work placement decisioning, based upon the available resources (e.g. CPU, RAM etc).</td>
    </tr>
    <tr>
      <td><em>Datacenter</em></td>
      <td>Represents a single failure domain - it is a <em>logical</em> ascription of some computing resources to which work can be assigned. In practice, a "datacenter" from Nelon's perspective may either be a single <code>scheduler</code> endpoint that directly maps to a single physical datacenter (which internally has redundant power domains), or it could be multiple virtual datacenters within a geographic region (e.g. AWS Availability Zone). The key thing is that Nelson's concept of datacenter is all about scheudling failure modes.</td>
    </tr>
    <tr>
      <td><em>Namespace</em></td>
      <td>Defines a virtual "world" for which units can operate within. One namespace cannot talk to a unit in another namespace. The namespace itself represents a collection of units. More often than not, these namespaces take names like "dev", "qa" and "production". Whislt most folks will think of these as environments, this term was specifically avoided because it typically carries with it the idea of physical seperation, which does not exist in a shared computing environment.</td>
    </tr>
    <tr>
      <td><em>Plan</em></td>
      <td>Defines how a unit is to be deployed. It specifies the resource requirements, constraints, and evnironment variables.
    </tr>
      <td><em>Units</em></td>
      <td>Defines logically what is to be deployed. They pertain specifically to the concept of something that is deployable at the high level. For example, one could have a unit <code>accounts</code> or <code>api-gateway</code>. Units are not versioned, and do not discriminate between how they are deployed, i.e. as a service (long lived and not expected to terminate) or job.</td>
    <tr>
      <td><em>Stack Name</em></td>
      <td>Whilst units are a logical concept only, stacks are the direct implementations of units. Specifically, a stack represents a unique deployment of a very particular unit, of a particular version number, along with a uniquly provisioned hash. For example: <code>accounts--2-8-287--roiac45o</code>.</td>
    </tr>
    <tr>
      <td><em>Feature Version</em></td>
      <td>Feature versions are the first two <code>major</code> and <code>minor</code> digits of a <a href="http://semver.org/" taget="_blank">semantic version number</a>. Feature versions are always of the form <code>X.Y</code>, for example: <code>1.2</code>, <code>4.6</code> etc.</td>
    </tr>
    <tr>
  </tbody>
</table>

<h2 id="user-guide-cleanup" data-subheading-of="user-guide">Lifecycle</h2>

<p>One of the things that is very important to understand about <em>Nelson</em> is that every single stack that gets deployed is living on borrowed time. Everything will be removed at some point in the future, as the deployment environment &ldquo;churns&rdquo; with new versions, and older versions are phased out over time. This principal is baked right into <em>Nelson</em>, as every single stack has an associated expiry time. With this in mind, each and every stack moves through a variety of states during its lifetime. The figure below details these states:</p>

<div class="clearing">
  <img src="images/stack-states.png" />
  <small><em>Figure 2.0: stack states</em></small>
</div>

<p>At first glace this probally appears quite overwhelming, as there are many states. Some of these states will be quite fleeting for your particular stack deployment, but none the less, this is the complete picture. The following table enemerates the states and their associated transistions:</p>

<table class="table table-striped">
  <thead>
    <tr>
      <td><strong>From</strong></td>
      <td><strong>To</strong></td>
      <td><strong>Description</strong></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>pending</code></td>
      <td><code>deploying</code></td>
      <td>Internally, Nelson queues workflow execution, and if the maximum number of workflows are currently executing it will buffer tasks in memory until resources are available to execute the requested workflow. Once the workflow starts executing the stack will move into the <code>deploying</code> state.</td>
    </tr>
    <tr>
      <td><code>deploying</code></td>
      <td><code>failed</code></td>
      <td>In the event the workflow being executed fails for some reason - whatever the cause - the workflow moves the stack into the <code>failed</code> state so that Nelson knows that this stack did not get to a healthy point in its lifecycle, and is pending proper termination.</td>
    </tr>
    <tr>
      <td><code>deploying</code></td>
      <td><code>warming</code></td>
      <td>Once a stack gets started by Nelson, there is an optional chance to send synthetic traffic to the deployed stack to warm the process. This is common in JVM-based systems, where the JIT needs warming before production traffic is rolled onto the deployment, otherwise users may notice perceptable latency in request handling for entirely technical reasons. This state is optional, and the manner in which its implemented is entirely workflow dependant.</td>
    </tr>
    <tr>
      <td><code>warming</code></td>
      <td><code>ready</code></td>
      <td>Once warmed (if applicable) the deployment moves into the <code>ready</code> state. This is the steady state for any given stack, regardless of unit type, and regardless of the operational health of a system (from a montiroing perspective), Nelson will percieve the stack as logically ready.</td>
    </tr>
    <tr>
      <td><code>ready</code></td>
      <td><code>deprecated</code></td>
      <td>Over time, a particular development team for a given system might want to phase out an older version of their system, for some technical reason (e.g. in order to make a compeltely incompatible API change or upgrade user data in a backward compatible manner). In order to do this a development team will first need to ensure that all consumers of their API have moved to a newer version. Nelson provides the concept of "deprecation" to do this - a deprecated service cannot be depended on by subsequent deployments, once it has been makred as deprecated. Systems that were already deployed will continute to use the deprecated service until such time as they themselves are phased out and upgraded with newer stacks. </td>
    </tr>
    <tr>
      <td><code>ready</code></td>
      <td><code>garbage</code></td>
      <td>Over time different services may be refactored and altered in a variety of ways. This can often lead to orphaned service versions that just waste resources on the cluster, so to avoid this Nelson actively figures out what stacks depend on what other stacks, and transistions stacks to the <code>garbage</code> state if nobody is calling that stack.</td>
    </tr>
    <tr>
      <td><code>deprecated</code></td>
      <td><code>garbage</code></td>
      <td>Once no other stack depends on the deprecated stack, it will move to the <code>garbage</code> state.</td>
    </tr>
    <tr>
      <td><code>garbage</code></td>
      <td><code>terminated</code></td>
      <td>For any stack that is residing in the garbage state, there is a grace period of 24hrs for which that stack will be left running, and after the grace period the garbage is taken out and stacks are fully terminated and removed from the cluster. Terminated stacks are entirely stopped and consume zero resources on the cluster.</td>
    </tr>
  </tbody>
</table>

<h2 id="user-guide-manifest" data-subheading-of="user-guide">Manifest</h2>

<p>One of the core tennants of the <em>Nelson</em> workflow is that all changes are checked into source code - nothing should be
done out of band, in an untrackable manner. With this in mind, <em>Nelson</em> requires users to define a manifest file and
check it into the root of the repository. This file is typically called <code>.nelson.yml</code> (note the preceding <code>.</code> - its a
unix dotfile), in which the deployable units are defined, along with any additional rules for monitoring, alerting and
scaling those units. Consider a simple example that launches a Hello World service:</p>

<pre><code class="language-yaml">---
units:
  - name: hello-world
    description: &gt;
      very simple example service that says
      hello world when the index resource is
      called via http
    ports:
      - default-&gt;9000/http

plans:
  - name: default

namespaces:
  - name: dev
    units:
      - ref: hello-world
      - plans:
         - default
</code></pre>

<p>This is probally the simplest <code>.nelson.yml</code> that one could define for a unit that exposes a service on port 9000. It simply declares a unit called <code>hello-world</code>, and then exposes a port. This is an example of unit that is typically referred to as a service. By comparison, units that are intended to be run preiodically define a <code>schedule</code>. Such a unit is typically referred to as a job. Below is a simple example of a unit that is run hourly:</p>

<pre><code class="language-yaml">---
units:
  - name: hello-world
    description: &gt;
      very simple example job that prints
      hellow world and exits right away
    schedule: hourly

plans:
  - name: default

namespaces:
  - name: devel
    units:
      - ref: howdy
        plans:
          - default
</code></pre>

<p>Here the two units are similar, but the second defines a <code>schedule</code> which indicates that is to be run preiodically as a <code>job</code>. Suggested further reading <a href="reference.html#manifest">in the reference</a> about the <em>Nelson</em> manifest answers the following common queries:</p>

<ul>
<li>How do I declare a dependency on another unit?</li>
<li>How do I get alerted when my unit has a problem at runtime?</li>
<li>How do I expose my service to the outside world?</li>
</ul>

<p>Now that you have your <code>.nelson.yml</code> as you want it, add the file to the <strong>root</strong> of your source repository, and commit it to the <code>master</code> branch. <em>Nelson</em> will look at the repositories <code>master</code> branch when it first trys to validate your repository is something that is <em>Nelson</em> compatible.</p>

<h2 id="user-guide-credentials" data-subheading-of="user-guide">Credentials</h2>

<p>Nelson fully supports building systems that are secure-by-default. This is specifically enabled by support for secure introduction. Every unit that gets deployed via Nelson are granted a token that allows them to read from <a href="https://www.vaultproject.io/docs">Vault</a>, which is the credential management system integrated with Nelson. For a primer on Vault, please <a href="https://www.vaultproject.io/intro/">see the dedicated documentation site</a>.</p>

<p>For users, the recomended approach to gain credential access is to provide <em>explicit</em> details to your system administration / operations team about the credential you want access too. Said team will then create the nessicary in the Vault backend. Subsequent deployments after those credentials are provisioned will allow you to access Vault and read the relevant credential (e.g. database password, certificate etc).</p>

<div class="alert alert-warning" role="alert">
  If your credential has not been provisioned access in Vault, then your container will not have access to the credentials you are expecting. It is <strong>highly</strong> recomended that your application does a sanity check for its credentials during the boot / initilization phase and in the event those required credentials are not present, the application moves into a relevant failure mode. This might be to terminate itself, or to suspend its bootup until the right credentials are provisioned. Eitherway, this state should be logged or reported via monitoring.
</div>

<p>With this frame, any information you require at runtime that is sensitive, or is non-public must be provided via <a href="https://github.com/hashicorp/consul-template">consul template</a>. As it turns out, requiring runtime details (credentials, for example) is very common, so let&rsquo;s consider an example in which we want to render a configuration file that we can include to get our database credentials. To do this, we&rsquo;ll need to make a template in your project, that once rendered will put the populated configuration file inside the container at <code>/opt/application/conf/runtime.cfg</code>. This document assumes you have consul-template running inside your container image and Nomad is being used as the schuedler (to leverage secure introduction):</p>

<pre><code>{{ with $secret := vault &quot;yourroot/my-app/whatever&quot; }}
db.password = {{ $secret.Data.database.password }}
{{ end }}
</code></pre>

<p>Here, the path being used in the <code>vault</code> stanza would be provided to users from the operations team afte submitting a request for credentials. Whilst this path is static, Vault will either dynamically provision credentials for your calling application, or read a set of securely stored values from the generic mount.</p>

<h2 id="user-guide-enabling-deployment" data-subheading-of="user-guide">Configure</h2>

<p>With your repository in good shape, you&rsquo;re ready to enable <em>Nelson</em> to deploy your project whenever it sees a new release. To do this, visit the URL where <em>Nelson</em> is deployed, and login using your Github. Upon doing this for the first time, you will see the following prompt (or something similar, for your account):</p>

<div class="clearing">
  <img src="images/enable-nelson-github.png" />
  <small><em>Figure 2.1: approve github access page</em></small>
</div>

<p>Once authorized, you will be redirected to the <em>Nelson</em> home page, where you can enable your repositories for deployment. <em>Nelson</em> might take a moment to sync up your repositories with Github on your first login, so give it a moment and then once the list appears, you should see something like this:</p>

<div class="clearing">
  <img src="images/repo-list.png" width="100%" />
  <small><em>Figure 2.2: list of repositories</em></small>
</div>

<p>Use the search bar to look for your repository, and just slide the button on the left hand side to the &ldquo;on&rdquo; posistion. If for some reason you cannot enable your repository, please use the command line client or sbt-plugin to validate your <em>Nelson</em> manifest file.</p>

<h2 id="user-guide-routing" data-subheading-of="user-guide">Routing</h2>

<p><em>Nelson</em> supports a dynamic discovery system, which leverages semantic versioning and control input from manifest declarations to make routing choices. This part of the system is perhaps one of the most complicated elements, so a breif overview is included here, and specific details can be found within the <a href="reference.html#routing">reference section</a>. To give a general overview, figure 3.1 highlights the various moving parts.</p>

<div class="clearing">
  <img src="images/routing-design.png" height="70%" />
  <small><em>Figure 3.1: container routing</em></small>
</div>

<p>Reviewing the figure, the runtime workflow goes like this:</p>

<p>A. Container is launched by the scheduler and consul-template interacts with a consul agent running on the surrounding host. Consul Template obtains a certificate from the PKI backend in Vault after negotiating with its secure Vault token.</p>

<p>B. Envoy boots, using the certificates obtained from the first step, and then goes looking for <code>consort.service</code> in the local consul domain. Consort acts as a mediator between data stored in Consul and the protocol that Envoy uses for both SDS (converting stack names into IPs) and CDS (discovering the list of stacks). Envoy periodically reaches out to Consort to perform SDS and CDS, but never does so in the runtime hot-path.</p>

<p>C. Application boots and goes about its business. In the event the application is attempting to make a call to another service, it actually calls to &ldquo;localhost&rdquo; from the containers perspective, and hits the locally running Envoy instance. Envoy then wraps the request in mutual SSL and forwards it to the target service instance. In this way, the application itself is free from knowing about the details of mutual authentication and certificate chains. All calls made via Envoy are automatically circut-broken and report metrics via StatsD. This is rolled up to a central StatsD server.</p>

<h2 id="user-guide-troubleshooting" data-subheading-of="user-guide">Troubleshooting</h2>

<p>If you added your <code>.nelson.yml</code> file, and manifest validation is passing and you&rsquo;re chugging along making Github releases, then you probally want to know what the hell <em>Nelson</em> is doing with your repo, right? Well, the Nelson CLI has a set of useful utilities into what happened with your project deployments. First, you would want to list the datacenters available on your instance of Nelson:</p>

<pre><code>nelson datacenters list
</code></pre>

<p>This will give you the list of datacenters that <em>Nelson</em> knows about and the namespaces available in each. For the sake of this document, lets assume the name of the datacenter is <code>us-east-1</code>. Now we know <em>where</em> our deployment might be, we can ask Nelson to display all the things it deployed into that location:</p>

<pre><code>nelson stacks list -d us-east-1 -ns dev
</code></pre>

<p>Here, we&rsquo;re asking for the <code>dev</code> namespace, but use whatever is applicable for your particular enquiry. All being well, if your application was launched you should see it in the list. If however, your application does not appear to be in the list then its possible there was some kind of problem, so we need to ask <em>Nelson</em> to tell us about things it deployed which failed:</p>

<pre><code>nelson stacks list -d us-east-1 -ns dev -s failed,terminated
</code></pre>

<p>If <em>Nelson</em> failed to deploy your stack for a technical reason, it should appear on this list. If you would like to know what the specific error is you can inspect the <em>Nelson</em> stack logs like so:</p>

<pre><code># where XXXXXX is the GUID from the `stacks list` command above.
nelson stacks logs XXXXXX
</code></pre>

<p>This should tell you exactly what <em>Nelson</em> did with your deployment. Every step in the workflow is logged to the workflow logger; the log shows literally everything <em>Nelson</em> did on your behalf.</p>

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

<h3 id="install-launching" class="linkable">Launching Container</h3>

<p>Typically one will be operating Nelson using a systemd unit, but one can run Nelson however it makes most
sense for your environment. The docker command you use to start the system should look something like this:</p>

<pre><code>docker run --name nelson \
 --log-driver journald \
 --env-file nelson.env \
 -p 8080:9000 \
 -v /path/to/db:/opt/application/db \
 -v /var/run/docker.sock:/opt/application/docker.sock \
 -v /path/to/.docker/config.json:/root/.docker/config.json:ro
 -v /etc/localtime:/etc/localtime:ro
 -v /path/to/datacenters.cfg:/opt/application/conf/datacenters.cfg:ro
 oncue/nelson:latest
</code></pre>

<div class="alert alert-warning" role="alert">
At the time of writing, the database is a simple <a href="http://www.h2database.com/">H2</a> file-based datastore. Nelson is intended to be running as a singleton and currently does not support clustering. This is planned for later support, but given the minimal load Nelson is under, this should work in most cases.
</div>

<p>Nelson requires a set of environment variables to be filled out, and the contents of the aforementioned <code>nelson.env</code> is as follows:</p>

<pre><code>NELSON_SECURITY_BLOB=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
NELSON_GITHUB_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_GITHUB_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_GITHUB_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxx
NELSON_DOMAIN=your.nelson.domain.com
</code></pre>

<h3 id="install-authorize" class="linkable">Authorize with Github</h3>

<p><em>Nelson</em> is implemented as a Github OAuth application, and it requires a one-time setup when installing it into your Github organization. If you are not familiar with how to setup a Github application, please see the <a href="https://developer.github.com/guides/basics-of-authentication/">github documentaiton site</a> for details.</p>

<p><em>Nelson</em> should be registered with the exact domain on which the nelson process runs (take care select the right protocol - http vs https), and the callback URL should be: <code>https://your.nelson.domain.net/auth/exchange</code>. From a networking standpoint, provided Github can see</p>

<p>Be sure to take the <code>clientId</code> and <code>clientSecret</code> supplied by Github and add them to the nelson configuration mentioned above. This process should work equally well on both <a href="https://github.com">github.com</a> and Github Enterprise.</p>

<h3 id="install-done" class="linkable">Installation Complete</h3>

<p>With those steps complete, you should be able to browse to the Nelson URL and login using your Github account. If you encounter problems during this setup process, please check the logs from the <em>Nelson</em> container.</p>

<h2 id="ops-credentials" data-subheading-of="operator-guide">Credentials</h2>

<p>In order to provide user applications with credentials at runtime, a member of the operations staff must provision a backend in <a href="https://www.vaultproject.io/">Vault</a>. This can either by one of the provided secret backends which generate credentials dynamically, or a generic backend for an arbitrary credential blob. Nelson is using the following convention regarding how it resolves credential paths, from a <code>root</code> of your choosing. The following example assumes <code>myorg</code> is the <code>root</code>:</p>

<pre><code>myorg/&lt;namespace&gt;/&lt;resource&gt;/creds/&lt;unitName&gt;
</code></pre>

<p>The variable parts of this path mean something to Nelson:</p>

<ul>
<li><code>&lt;namespace&gt;</code>: one of <code>dev</code>, <code>qa</code>, <code>prod</code>.</li>
<li><code>&lt;resource&gt;</code>: the name of a resource, like <code>mysql</code></li>
<li><code>&lt;unitName&gt;</code>: the name of the unit being deployed, for example <code>howdy-http</code></li>
</ul>

<p>If a unit does not have access to a resource within a given namespace, the secret will not exist.  All secrets at these paths can be expected to contain fields named <code>username</code> and <code>password</code>.  Extended properties depend on the type of <a href="https://www.vaultproject.io/docs/auth/index.html">auth backend</a> holding the secret, so as an operations team member you have a responsibility to ensure that the credentials you are providing are nessicary, and to engage security team advice if you are not certain about access requirements.</p>

<p>In order to obtain the credentials in your container runtime, it is typically expected that users will leverage <a href="https://github.com/hashicorp/consul-template">consul-template</a> to render their credentials. Consul Template has built in support for extracting credentials from Vault, so the amount of user-facing integration work is very minimal.</p>

In addition, the internal Vault has the root path of <code>/code</code>, so be sure to use that prefix if you reference a vault path in your consul-template templates. For example, a full path might be <code>/code/dev/cassandra-4-2/xxxx</code>, or something along those lines. Your operations staff can assist with specific queries you might have.
</div>