<h1 id="overview" class="page-header">Overview</h1>

<p>Nelson is a open source, automated application lifecycle and deployment orchestration tool for a Dockerized datacenter. Nelson was built with the intention of automating as many aspects to the application deployment workflow as possible.  Nelson is run on a single tenant and can deploy applications to as many datacenters as needed.<br>
<p>
You can utilize Nelson in concert with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a>. Nelson is compatible with any runtime scheduler.</p>
<p>
Nelson is Git-centric so your configuration is treated as any code checkin to your application repo. This includes the declarative manifest file that Nelson uses to receive its instructions. If you need configuration changes, modify it, check it in, and redeploy.

Adopting this approach has several advantages.

Reduced deployment risk: by deploying smaller sets of changes more frequently, you can know exactly what change set went into a particular version. There are several development workflows available with Nelson; you can choose your deployment cadence and the amount of code that goes into a specific release.

Container images used at runtime are essentially inert and the container registry / image store does not need to be tightly secured, because no private information or system secrets are in the container a-priori.

Every single change to the system has an audit trail, thanks to Git.
</h1>
<p>
<p>Nelson essentially splits the build-&gt;deploy-&gt;release phases into two major parts:
first, the building, testing and propagating of containers, and second, the deployment,
validation and migration of traffic. Each has distinctly different properties. The following diagram attempts to give a high-level view of the first major part of the workflow; building, testing and propagating of containers.</p>

<div class="clearing">
  <img src="https://github.com/larz7/larzworksamples/blob/master/high-level-workflow.png">
  </div>
<p>
You can use any CI/CD build tool with Nelson. The metadata Nelson requires is automatically generated and published with each deployment.</p>


