<h1 id="overview" class="page-header">Overview</h1>

<p>Martin is a automated application lifecycle and deployment orchestration tool for a containerized datacenter. Martin is run on a single tenant and can deploy applications to as many datacenters as needed.

The central purpose of a containerized datacenter is to isolate app development from network traffic while providing a secure and convenient development environment for software engineers. Containers can be torn down and rebuilt quickly. Having this capability is essential for application development with large scale overhead such as memory consumption and other scaling needs. Datacenters can also ported to any other containerized space such as within a cloud.

By packaging apps within containers, all runtime executions run exclusively in a protected datacenter the same way as it would on a local laptop.
<p>
<h1>Environment Compatibility</h1>
* You can utilize Martin in concert with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a>.
* You can use any runtime scheduler with Nelson.</p>
* You can use any CI/CD build tool with Martin. The metadata Martin requires is automatically generated and published with each deployment.
<p>
Martin is Git-centric so your configuration is treated as any code checkin to your application repo. This includes the declarative manifest file that Martin uses to receive its instructions. If you need configuration changes, modify it, check it in, and redeploy.

Adopting this provides reduced deployment risk. Every change to the system has an audit trail. Changes can be backed out independently. There is also a reduced security risk when using Martin. Container images used at runtime and the container registry do not not store metadata. Therefore, the security of your containers is not an issue when conducting security audits of your development environment






