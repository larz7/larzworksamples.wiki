<h1>Overview</h1>

<p>Martin is a automated software application lifecycle and deployment orchestration tool for teams using a containerized datacenter. Martin is run on a single tenant and can deploy applications to as many datacenters as needed. Martin can also port automate datacenter activity operating in other containerized spaces such as within a cloud.

The central purpose of a containerized datacenter is to isolate app development from network traffic while providing a secure and convenient development environment for software engineers. Containers can be torn down and rebuilt quickly. Having this capability is essential for application development with large scale overhead such as memory consumption and testing needs.

By packaging apps within containers, all runtime executions run exclusively in a protected datacenter the same way as it would on a local laptop. 

<p>
<h1>Environment Compatibility</h1>
Martin is Git-centric so your configuration is treated as any code checkin to your application repo. This includes the declarative manifest file that Martin uses to receive its instructions. Adopting this approach offers reduced deployment risk. Every change to the system has an audit trail. Changes can be backed out independently when the need arises. There is also a reduced security risk when using Martin. Container images used at runtime and the container registry are not cached and do not store metadata. This approach improves the security posture of your containers when conducting security audits of your development environment.   
<p>

* You can utilize Martin in concert with cluster managers such as <a href="https://www.nomadproject.io/">Nomad</a>, <a href="https://www.docker.com/products/docker-swarm">Swarm</a> and <a href="http://mesos.apache.org/">Mesos</a>.
* You can use any runtime scheduler with Nelson.</p>
* You can use any CI/CD build tool with Martin. The metadata Martin requires is automatically generated and published with each deployment.








