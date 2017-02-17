<h1 id="overview" class="page-header">Overview</h1>

<p>Nelson is a open source automated application lifecycle and deployment orchestration tool for a Dockerized datacenter. Nelson was built on with the intention of automating as many aspects to the application deployment workflow as possible.  Nelson is run on a single tenant and can deploying applications to as many datacenters as needed.<br>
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
<p>
You can use any CI/CD build tool with nelson. The metadata Nelson requires is automatically generated and published with each Github release.</p>


