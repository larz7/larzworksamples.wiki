<h1>Overview</h1>

<p>Martin is a automated software application lifecycle and deployment orchestration tool for teams using a containerized datacenter. Martin can deploy applications to as many datacenters as needed, including containerized spaces within a cloud.

The central purpose of having a containerized datacenter is to isolate app development from network traffic while providing a secure and convenient development environment for software engineers. By packaging apps within containers, all runtime executions run exclusively in a datacenter with the same functionality as it would on a local laptop. Containers can be torn down and rebuilt quickly. Having this capability is essential for application development with large scale overhead such as memory consumption and testing needs.

<p>
<h1>Environment Compatibility</h1>
Martin works best in a GitHub environment. Configuration details are maintained in a manifest file that Martin uses to receive its instructions. The manifest is treated the same as any code checkin to your application repo. Adopting this approach offers reduced deployment risk. Every change to the system has an audit trail. Changes can be backed out independently when the need arises. There is also a reduced security risk with this approach. Container images used at runtime and the container registry are not cached. Martin does not store metadata so your security posture is improved when conducting security audits of your development environment. The metadata Martin requires is automatically generated and flushed after each deployment.
<p>

* You can utilize Martin in concert with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a>.
* You can use any runtime scheduler with Martin.
* You can use any CI/CD build tool with Martin.

See also [Container Orchestration Instructions](https://github.com/larz7/larzworksamples/wiki/Container-Orchestration-Instructions).






