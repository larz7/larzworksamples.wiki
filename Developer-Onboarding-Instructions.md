<h1 id="build-setup" data-subheading-of="getting-started">
  Build setup
</h2>

The vast majority of builds make use of [Simple Build Tool](http://www.scala-sbt.org/) (SBT) in order to compile, package and release. SBT is comprised of a small launcher application that lives on your local machine which in turn downloads the relevant build system needed to operate on the project at hand. To get SBT set up,  you need to download and install the following shell script:

```
mkdir -p ~/bin && \
curl -o ~/bin/sbt https://raw.githubusercontent.com/xxxx/sbt-extras/master/sbt
```

Once you have SBT set up, the first time you use a project it will attempt to download all the dependencies needed to make a successful build. Internally, SBT uses Apache Ivy which reaches out to repositories on the Internet to retrieve dependencies. Internally, we have a Nexus mirror for dependencies in order to keep build resolution times to a minimum.

While the Nexus repositories will work for all projects (resolvers are supplied as a part of our plugin), you will see latency in local resolution times by using the following configuration, and placing it in a `~/.sbt/repositories` file:

```
[repositories]
  local
  nexus-maven-proxy-releases: https://nexus.null.null.net/nexus/content/groups/internal/
  nexus-ivy-proxy-releases: https://nexus.null.null.net/nexus/content/groups/internal-ivy/, [organization]/[module]/(scala_[scalaVersion]/)(sbt_[sbtVersion]/)[revision]/[type]s/[artifact](-[classifier]).[ext]
```

Then, in your `~/.bash_profile` (or `.bashrc` if you're on linux) add the following:

```
export SBT_OPTS="-Dsbt.override.build.repos=true"
```

While the system will work for you locally without these two steps, doing so will mean you never need to reach out to the Internet and it will reduce your dependency resolution times.

<h2 id="docker-setup" data-subheading-of="getting-started">
  Docker setup
</h2>

Docker is used for deployment infrastructure. The recommended path for installation is to [fetch the installer from docker.com](https://docs.docker.com/engine/installation/mac/) and follow the instructions. The all-in-one Docker Toolbox installer will provide a VirutalBox VM and the relevant docker client binaries. It is also possible to install view Homebew, but these recipes can often be out of date so its typically better to install / upgrade via the toolbox method.

Once installed, the all-one-one toolbox should have created a Docker VM named `default` and given you access to the `docker-machine command`.

```
docker-machine status default
```

If the `default` machine isn't already running, you should be able to start it.

```
docker-machine start default
```

If you are _not_ connected to the VPN (DevNet), then you should be able to ping your VM. If you need to work on the VPN, then see the [Docker on the VPN](#docker-vpn) instructions.

```
ping $(docker-machine ip default)
```

Since your Docker setup is maintained inside a VM, you need to configure some environment variables so that your `docker` commands work. You might want to check out the output of `docker-machine env default` to see which environment variables it thinks you should set. As long as nothing looks troubling, you can go ahead and run it.

```
eval $(docker-machine env default)
```

All images are stored in a private registry (multiple registries in practice), but there is a primary development repository, and in order to configure it you must tell docker how to login to it. Here's an example:

```
docker login -u myuser -p mypass -e myemail docker.xxxx.null.net
```

This will write a JSON configuration file to `~/.docker/config.json`, which contains the login credentials you just provided, and is a standard docker point of configuration. You can ask a service and infrastructure architect for the credentials that you should use.  (Note: if you received just an email and a token, the token may be the username:password, Base64 encoded.)

Verify your installation with the following image pull:

```
docker pull docker.xxxx.xxxx.com/units/foundation-alpine-3-2-jdk8
```

<h3 id="docker-vpn" data-subheading-of="getting-started">
  Docker on the VPN
</h3>

All the network circuits are in place for this to work from corporate networks. However, there are additional steps to take for using docker on the DevNet VPN, when Junos Pulse is active. These instructions assume you have a docker machine with the name `default`, and you can either follow the instructions to understand *how* this works, or you can simply install [this script](https://github.xxxx.xxxx.net/gist/xxxx/e840b37d6cf286d66af7) into `/usr/local/bin/docker-vpn`, run `chmod 755 /usr/local/bin/docker-vpn` and then open a new shell, and run `docker-vpn`.

Start off _not_ connected to the VPN and with your machine stopped (`docker-machine stop default`). The first time that you do this it is important that you start your machine while you are disconnected from the VPN so you can inspect the routes it sets up.

Start the docker VM

```
docker-machine start default
```

Find the subnet that VirtualBox is using with `netstat -nr`.

```
netstat -nr | awk 'NR<5 || /vbox/'
```

You should see something like:

```
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
192.168.xx.xx      link#7              UC              1      0     vboxnet
```

This means that VirtualBox is using the 192.168.99 subnet.

Using `ifconfig` you should be able to find a network interface that corresponds to this route.

```
ifconfig | grep -A 2 vbox
```

This should return something like:

```
vboxnet0: flags=8943<UP,BROADCAST,RUNNING,PROMISC,SIMPLEX,MULTICAST> mtu 1500
        ether 0a:00:27:00:00:00
        inet 192.168.xx.x netmask 0xffffff00 broadcast 192.168.xx.xxx
```

We see that `inet 192.168.99.1` corresponds to the subnet we found with `netstat`. Note the name of the interface (in this case `vboxnet0`). We will need this later.

You should now connect to DevNet as you normally would. After you are connected, if you check the output of `netstat -nr` you'll see that the VPN has hijacked your VirtualBox routing configuration. You'll need to delete the route it has set up and add your own.

```
# delete the hijacked route (replace with the subnet from earlier)
sudo route delete -net 192.168.99

# NOT SHOWN: if you'd like you can now confirm that it's gone with `netstat -nr`

# add a route to bypass the VPN when hitting the VirtualBox network
# replace 192.168.xx.xx and vboxnet0 with your subnet and interface from earlier
❯ sudo route add -net 192.168.xx.xx -interface vboxnet0
```

You should now be able to ping your VM without DevNet getting in the way.

```
ping $(docker-machine ip default)
```

Since you are connected to DevNet, you should also be able to connect to our Docker repository.

```
telnet docker.xxxx.null.net 443
```

If that works, then you should be all set! You should be able to do a `docker pull` as mentioned earlier.

When you are all done, you probably want to remove the route that you have added.

```
# delete the route (replace 192.168.99 with the subnet from earlier)
sudo route delete -net 192.168.99
```

<div class="alert alert-warning" role="alert">
<strong>Warning:</strong> While this is a powerful and useful feature for working with docker on the VPN, the process is not automatic.  You are responsible for keeping your routing table up to date. Remove superseded static routes.
</div>

The next section describes how to retrieve the project you have been assigned to work on.

<h2 id="github" data-subheading-of="getting-started">
  Github
</h2>

All source is managed using Git, and we exclusively use Github for managing our repository access and team organization. There are some general rules to obey when using the Github system:

1. **Never** share your Github credentials with anyone.

1. **Never** check in large binaries (this includes JARs, RPMs, `.dylib`, `.so` etc etc)

1. By default, your Github credentials will allow you to create repositories under your username.  Yyou must name your repos lowercase, and use hyphens as the name separator. Github is relatively self-service, and you can request to join teams appropriate to your work by [visiting the Github teams page](https://github.xxxxx.xxxxx.net/orgs/xxxxx/teams). Each team has an assigned Team Maintainer who approves access and controls the read/write/admin privileges for each repository.

1. Never push directly to the mainline master of a project, even if you are a project administrator (the correct development process is discussed under [Development Process](#development-process))

1. Github Enterprise is the *only* place we store source code. Never, ever, under any circumstances put source code onto an internet accessible location without first having architectural, security and legal sign-off to do so. Our source code is the companies number one asset and it must be protected.

1. Finally, be kind. Github is not a limitless utopia of unbounded resources. It is hosted on internal bare-metal servers and those servers do have limits in the real world (e.g. disk space and network I/O), so before you checkin that huge 800mb binary and ask people to clone that repo, please remember the system is a shared resource.

<h3 class="page-header" data-subheading-of="getting-started">
  Repositories &amp; Teams
</h3>

Within the organization you have the ability to create new repositories.

* Repository names must be lowercase, and not include spaces or underscores. The typical convention is "nelson-client" or "buoy". More often than not we prefer single-word names over long, needlessly explanatory names (such things belong in the description text or the `README`)

* We rely on organizational teams for managing access control. A driving principal we have is that teams own repositories, not individuals. Whenever you are creating a repository, it is critical that a team is assigned the admin role (see example screenshot)

<h2 id="development-process" data-subheading-of="getting-started">
  Development Process
</h2>

1. `master` branch that contains the latest working `HEAD`.
2. `gh-pages` branch that contains the latest project documentation.
3. Some very rare exceptions to this might have multiple branches pertaining to different versions of major Scala revisions, but that is an edge case that typically only appears within libraries.

In addition, upon every release build, *Jenkins* automatically cuts and pushes a tag of that build revision to Github (e.g. `v4.1.24`) - thus you can always click on "releases" tab, or swap to the `tags` tab on the branches menu.

With that being said, no actual development work takes place in that mainline repository: instead, we adopt a "fork and pull" workflow. In practice this means that given a mainline repository `intelmedia/foo` you would *fork* this to `username/foo`, and then conduct all your development work in the fork. Upon completing your assigned work for the foo project, you would send a pull request to the upstream mainline repository. Look for the Fork button in the Github UI:

Once you have a fork in place, clone your project by finding the git url in the UI:

To actually do the clone, you will run the following command in your shell:

```
git clone <cloneurl> name-of-project
```

Move your terminal into that repository path, and then add the mainline remote repository. This will mean that you can then pull changes that occur in the mainline directly into your fork. To add the mainline repository, run this command:

```
// add the upstream repository
git remote add mainline <mainline_url>

// pull changes from the upstream master into your fork master
git pull mainline master
```

When you're ready to publish your changes into the mainline repository from your fork, simply navigate to the mainline repository on Github Enterprise, and then hit the Pull Request button. When prompted, choose the branch you want the mainline to pull from, and write a reasonable description of what that pull request does.

There is one golden rule with pull requests: In the unlikely event you have access to merge your own pull requests, you should never, ever do this. All projects should have **at least two developers** assigned to them for review, and any member of the team is welcome to review any other member of the teams code, in any pull request, at any time. Everyone has something to learn from reviewing code, and having their own code reviewed, so if there is a pull request open on a repository that you are a designated reviewer for, kindly deal with it in a timely fashion and provide feedback to the developer issuing the request if you are not prepared to merge it at that time.

<h2 id="versioning-policy" data-subheading-of="getting-started">
  Versioning Policy
</h2>

Over time, versioning of software becomes a major issue, and different people attach different semantics to a version number. In an effort to disambiguate this issue for teams within the organization, the following is the versioning policy and many systems assume this policy (where not following this policy could cause you problems).

* **Breaking**: for a change to be breaking, usually one of the following statements is true: a) my project is a library, and the change i'm making is *binary* incompatible with the users of my library, either through source changes made directly, or something transitive like the upgrade of dependencies. b) my project is a service, and the API provided for callers has changed in a way that is no longer compatible with what they were previously using, and its impossible for the old API to be supported further.

* **Feature**: regardless if the project is a library or a service, it is assumed that new features are added in a backward compatible way. This typically means implementing a feature in such a manner that the older versions of APIs can be phased out over a deprecation cycle. That cycle typically involves a three release process: feature set x, feature set x + feature set y, feature set y.

* **Patch**: patches are completely compatible with earlier versions of the released software, and more often than not are bug-fixes for implementation problems. It is not expected that consumers of these APIs would notice any kind of change (other than getting a better, more stable experience, naturally!)



