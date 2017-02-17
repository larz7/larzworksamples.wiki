<h1 id="overview" class="page-header">Overview</h1>

<p>Nelson is a open source automated application lifecycle and deployment orchestration tool for a Dockerized datacenter. Nelson was built on the premise of automating as many aspects to the build and release CI/CD workflow as possible while deploying applications to as many datacenters as needed.<br>
<p>
You can utilize Nelson with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a> (Marathon &amp; Chronos). Nelson is best suited for runtime environments that have a scheduler in place since Nelson exclusively handles application lifecycle and overall deployment orchestration.</p>
<p>
<h1 id="overview-workflow">
  Workflow
  <a class="anchor" href="#overview-workflow" aria-hidden="true">
    <span class="glyphicon glyphicon-link" aria-hidden="true"></span>
  </a>
</h1>
<p>
<p>Nelson essentially splits the build-&gt;deploy-&gt;release phases into two major parts:
first, the building, testing and propagating of containers, and second, the deployment,
validation and migration of traffic. Each has distinctly different properties. The following diagram attempts to give a high-level view of the first major part of the workflow; building, testing and propagating of containers.</p>

<div class="clearing">
  <img src="https://github.com/larz7/larzworksamples/blob/master/high-level-workflow.png">
  </div>

<p>There are a range of automated steps at every phase of the build and release pipeline. Nelson ensures that it is fetching everything from the tagged GitHub repository.  Only the most minimal element of metadata generated in the resulting release is needed to conduct a deployment.</p>

<div class="alert alert-info" role="alert">
 When conducting builds on Travis provides a super-smooth point of integration for users. The metadata Nelson requires is automatically generated and published with each Github Release. If you're working on a project that is not using `sbt` (or a language other than Scala), you can leverage the Slipway project to create Nelson metadata and produce a Github release, thus triggering the Nelson workflow.
</div>

