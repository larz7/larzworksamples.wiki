+++
layout = "single"
title  = "Home"
+++

<h1 id="welcome" class="page-header">Welcome</h1>

This site is maintained by the IPTV Documentation team and serves as a reference for the entire IPTV engineering staff. This site will be updated as details change.

The goal is that it is primarily a discovery tool that links to the well-maintained project information used within a given software component (for example, don't duplicate the monitoring documentation just linking too it).

If there's something you feel is missing, we'd love to hear about it! Please email [Timothy Perrett](mailto:timothy.m.perrett@one.verizon.com) or [Niranjan Ghate](mailto:niranjan.p.ghate@one.verizon.com).

<h1 id="meet-the-architects" class="page-header">Meet the Architects</h1>

If you are struggling with an aspect of your project, and not sure where or what is the right thing to do, then that is a perfect occasion to reach out to the architecture team! The team is broken down into several specialised subject areas, with several team members in each, so we hope to always be able to help you, no matter what the problem is.

<h3 id="infrastructure-architects" data-subheading-of="meet-the-architects">
  Service and Infrastructure
</h3>

For anything "in the cloud" or that pertains to process automation around our platform, service and infra arch is who you need to speak too.

+ [Timothy Perrett](mailto:timothy.m.perrett@one.verizon.com)
+ [Stew O'Connor](mailto:stew.oconnor@one.verizon.com)

<h3 id="security-architects" data-subheading-of="meet-the-architects">
  Security
</h3>

Security is of course a very cross-cutting concern, covering every level of the stack. If you are not sure what SSL certificates you need, how our hardware-level security works, or you have questions about DRM, contact security arch.

+ [Niranjan Ghate](mailto:niranjan.p.ghate@one.verizon.com)

<h3 id="data-science-architects" data-subheading-of="meet-the-architects">
  Data Science
</h3>

Questions about computer vision, large-scale data processing or math, contact data science arch.

+ [Russell Horton](mailto:russell.horton@one.verizon.com)

<h3 id="everything-else-architects" data-subheading-of="meet-the-architects">
  Everything Else
</h3>

This document deliberately ommits all the various details associated to hardware, client platform, player, application, transcoding and network engineering. For information about these topics, please see the appropriate team leaders. If you have questions, concerns or complaints about anything that architecture team are doing as a whole, [Suri Medapati](mailto:suri.medapati@one.verizon.com) is the lead engineering Fellow for IPTV.

<h1 id="getting-started" class="page-header">
  Getting Started
</h1>

If you just joined the IPTV team, welcome. The document below outlines the steps you need to complete in order to get setup with our development lifecycle internally. This document assumes you have completed the IT on-boarding process and have a Verizon imaged laptop.

<h2 id="jira" data-subheading-of="getting-started">
  JIRA
</h2>

For project management, the team uses JIRA, which [can be found here](https://ctlabs.verizon.net). You can login to JIRA using your VZ domain username and password (the one for your primary computer).

<h2 id="confluence" data-subheading-of="getting-started">
  Confluence
</h2>

Many of the teams use Github pages for their documentation efforts, when the target audidence is other members of engineering. However, many of the teams also make use of Confluence, which [can be found here](https://ctlabs.verizon.net/docs).

<h2 id="slack" data-subheading-of="getting-started">
  Slack
</h2>

The VZ labs team uses [Slack](https://slack.com) to communicate. Slack is available on all DevNet connected circuits (including VPN), or OnRDNet (red cable) at the San Jose development site. To obtain access to slack, you need to request access to the Slack admin - Hans Krober. Drop him an email with your email address, and VZID.

<h2 id="vpn-setup" data-subheading-of="getting-started">
  VPN setup
</h2>

All engineering staff in the IPTV org should setup the DevNet VPN. You first must have your manager file a network access JIRA [here](https://ctlabs.verizon.net). Once accepted and added to the system, you need to configure your Junos client accordingly. Follow these steps:

1. Open Junos Puse
1. Go to File -> Connections -> Add
1. New VPN box will open
1. Select UAC or SSL-VPN for Type
1. Enter DevNet for Name
1. Ever https://rcnsslvpn.verizon.com/mac for Server URL
1. Select Add
1. Select Connect for this new connection
1. Use same credentials as the standard VPN when connecting

<div class="clearing">
  <img src="images/devnet-vpn.png" />
</div>

The DevNet VPN does not have any outbound proxies or client configuration. It is essentially a split VPN tunnel that allows VZ traffic down the VPN and plain internet traffic out of your network connection, unabated. It should be noted however, that not all routes work when connecting to some of the internal systems - whilst rare, this does happen from time to time. Most notable amongst these is the VSAP system you may need to access to file expenses. With this in mind, if you need to use these systems and you are not on a Verizon site, then you should connect to the Sacremento VPN.

<h2 id="build-setup" data-subheading-of="getting-started">
  Build setup
</h2>

The vast majority of builds pertaining to IPTV make use of [Simple Build Tool](http://www.scala-sbt.org/) (SBT) in order to compile, package and release. SBT is comprised of a small launcher application that lives on your local machine which in turn downloads the relevant build system needed to operate on the project at hand. To get SBT setup, the only thing you need to do is download and install the following shell script:

```
mkdir -p ~/bin && \
curl -o ~/bin/sbt https://raw.githubusercontent.com/paulp/sbt-extras/master/sbt
```

Once you have SBT setup, the first time you use a project it will attempt to download all the dependencies needed to make a successful build. Internally SBT uses Apache Ivy which generally speaking reaches out to repositories on the internet to get said dependencies. Internally, we have a Nexus mirror for dependencies in order to keep build resolution times to a minimum, and this mirror also contains our non-public IP (i.e. we should never publish Verizon artifacts to publicly hosted services - unless they are approved for public code release by the legal team; see [the Open Source section](open-source.html) for more on that).

Whilst the Nexus repositories will work for you out of the gate with anyone of our projects (resolvers are supplied as a part of our plugin), you will get a significant speed bump in local resolution times by using the following configuration, and placing it in a `~/.sbt/repositories` file:

```
[repositories]
  local
  nexus-maven-proxy-releases: https://nexus.oncue.verizon.net/nexus/content/groups/internal/
  nexus-ivy-proxy-releases: https://nexus.oncue.verizon.net/nexus/content/groups/internal-ivy/, [organization]/[module]/(scala_[scalaVersion]/)(sbt_[sbtVersion]/)[revision]/[type]s/[artifact](-[classifier]).[ext]
```

Then, in your `~/.bash_profile` (or `.bashrc` if you're on linux) add the following:

```
export SBT_OPTS="-Dsbt.override.build.repos=true"
```

Once again: whilst the system will work for you locally without these two steps, doing so will mean you never need to reach out to the internet and it will drastically reduce your dependency resolution times.

<h2 id="docker-setup" data-subheading-of="getting-started">
  Docker setup
</h2>

Docker is used for much of our deployment infrastructure, so you need to ensure that Docker is setup on your machine. The recomended path for instalation is to [fetch the installer from docker.com](https://docs.docker.com/engine/installation/mac/) and follow the instructions. The all-in-one Docker Toolbox installer will provide a virutalbox VM and the relevant docker client binaries. It is also possible to install view Homebew, but these recipes can often be out of date so its typically better to install / upgrade via the toolbox method.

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

Since your Docker setup lives inside a VM, you need to configure some environment variables so that your `docker` commands work. You might want to check out the output of `docker-machine env default` to see which environment variables it thinks you should set. As long as nothing looks troubling, you can go ahead and run it.

```
eval $(docker-machine env default)
```

OnCue stores all of its images in a private registry (multiple registries in practice), but there is a primary development repository, and in order to configure it you must tell docker how to login to it. Here's an example:

```
docker login -u myuser -p mypass -e myemail docker.iptv.oncue.com
```

This will write a JSON configuration file to `~/.docker/config.json`, which contains the login credentials you just provided, and is a standard docker point of configuration. You can ask a service and infrastructure architect for the credentials that you should use.  (Note: if you received just an email and a token, the token may be the username:password, Base64 encoded.)

Verify your installation with the following image pull:

```
docker pull docker.iptv.oncue.com/units/foundation-alpine-3-2-jdk8
```

<h3 id="docker-vpn" data-subheading-of="getting-started">
  Docker on the VPN
</h3>

All the network circuts are in place for this to work flawlessly from Verizon corporate networks. However, there are additional steps to take for using docker on the DevNet VPN, when Junos Pulse is active. These instructions assume you have a docker machine with the name `default`, and you can either follow the instructions to understand *how* this works, or you can simply install [this script](https://github.oncue.verizon.net/gist/tim/e840b37d6cf286d66af7) into `/usr/local/bin/docker-vpn`, run `chmod 755 /usr/local/bin/docker-vpn` and then open a new shell, and run `docker-vpn`.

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
192.168.99         link#10            UC              1        0 vboxnet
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
        inet 192.168.99.1 netmask 0xffffff00 broadcast 192.168.99.255
```

We see that `inet 192.168.99.1` corresponds to the subnet we found with `netstat`. Note the name of the interface (in this case `vboxnet0`). We will need this later.

You should now connect to DevNet as you normally would. After you are connected, if you check the output of `netstat -nr` you'll see that the VPN has hijacked your VirtualBox routing configuration. You'll need to delete the route it has set up and add your own.

```
# delete the hijacked route (replace with the subnet from earlier)
sudo route delete -net 192.168.99

# NOT SHOWN: if you'd like you can now confirm that it's gone with `netstat -nr`

# add a route to bypass the VPN when hitting the VirtualBox network
# replace 192.168.99 and vboxnet0 with your subnet and interface from earlier
❯ sudo route add -net 192.168.99 -interface vboxnet0
```

You should now be able to ping your VM without DevNet getting in the way.

```
ping $(docker-machine ip default)
```

Since you are connected to DevNet, you should also be able to connect to our Docker repository.

```
telnet docker.iptv.oncue.com 443
```

If that works, then you should be all set! You should be able to do a `docker pull` as mentioned earlier.

When you are all done, you probably want to remove the route that you have added.

```
# delete the route (replace 192.168.99 with the subnet from earlier)
sudo route delete -net 192.168.99
```

<div class="alert alert-warning" role="alert">
  <strong>Warning</strong> Whilst this is a powerful and useful feature for working with docker on the VPN, the process is not automatic - you are responsible for keeping your routing table tidy. If you have static routes in place that accumulate over time, the network may not behave as anticipated.
</div>

Now that you have your machine setup ready to work, read the next section to find out how to retrieve the project you have been assigned to work on.

<h2 id="github" data-subheading-of="getting-started">
  Github
</h2>

All source at OnCue is managed using Git, and we exclusively use Github for managing our repository access and team organization. There are some general rules to obey when using the Github system:

1. **Never** share your Github credentials with anyone. Ever. Github contains the companies most sensitive intellectual property and should be heavily defended at every turn. See the [security section](../security/) for more information on this.

1. **Never** check in large binaries (this includes JARs, RPMs, `.dylib`, `.so` etc etc)

1. By default, your Github credentials will allow you to create repositories under your username and also under the `iptv` organisation (you must name your repos lowercase, and use hyphens as the name separator). Github is relatively self-service, and you can request to join teams approprie to your work by [visiting the iptv teams page](https://github.oncue.verizon.net/orgs/iptv/teams). Each team has an assigned Team Maintainer who approves access and controls the read/write/admin privileges for each repository.

1. Never push directly to the mainline master of a project, even if you are a project administrator (the correct development process is discussed under [Development Process](#development-process))

1. Github Enterprise is the *only* place we store source code. Never, ever, under any circumstances put Verizon source code onto an internet accessible location without first having architectural, security and legal sign-off to do so. Our source code is the companies number one asset and it must be protected.

1. Finally, be kind. Github is not a limitless utopia of unbounded resources. It is hosted on internal bare-metal servers and those servers do have limits in the real world (e.g. disk space and network I/O), so before you checkin that huge 800mb binary and ask people to clone that repo, please remember the system is a shared resource.

<h3 class="page-header" data-subheading-of="getting-started">
  Repositories &amp; Teams
</h3>

Within the [iptv organisation](https://github.oncue.verizon.net/iptv) you - the developers - have the ability to create new repositories. With great power however, comes great responsibility and the following policies must be adheared too:

* Repository names must be lowercase, and not include spaces or underscores. The typical convention is "nelson-client" or "buoy". More often than not we prefer single-word names over long, needlessly explanatory names (such things belong in the description text or the `README`)

* We rely on organisational teams for managing access control. A driving principal we have is that teams own repositroies, not individuals. Whenever you are creating a repository, it is critical that a team is assigned the admin role (see example screenshot)

<div class="clearing">
  <img src="images/github-repo-team.png" />
</div>

* Every team has at least one team maintainer, and the role of the maintainer is to deal with team management and act as the coordinator for github tasks within that team. *There is no centralised build team looking after this stuff - you are the maintainers*.

* Typically speaking, the team maintainers are the heads of the team in question from an organisational reporting perspective, but logically, teams should be constructed as they are needed (which should not be frequently). With this in mind, there may be times where engineers from one team, will join another team. In the event this happens, the team maintainer will recieve a notification that requires them to approve or deny that member becoming a part of their team. Bare in mind that if a member joins your team, they will have full access and control over all the repos in your team - so choose wisely.

* If you have 3rd party contractors, then these folks should not be added to the IPTV organisation as a whole, as this will grant read access to every single repository. Instead, these indivuduals should be managed on a per-case basis, as different contractors will require different access to various repositories.

* As a general rule, Github is a use-it-or-loose it system. If you are inactive for a month, we will revoke your access automatically, as we the product is licensed per-seat. If you ever loose access, but believe you should not have, please contact the DevOps team.

<h2 id="development-process" data-subheading-of="getting-started">
  Development Process
</h2>

As mentioned earlier in this document, we make heavy use of [Github]("https://github.oncue.verizon.net") within our development workflow. In practice this means that every mainline project has a repository that exists under the [iptv](https://github.oncue.verizon.net/iptv) organization. This repository should only host two types of work (with a rare third exception):

1. `master` branch that contains the latest working `HEAD`.
2. `gh-pages` branch that contains the latest project documentation.
3. Some very rare exceptions to this might have multiple branches pertaining to different versions of major Scala revisions, but that is an edge case that typically only appears within libraries.

In addition, upon every release build, *Jenkins* automatically cuts and pushes a tag of that build revision to Github (e.g. `v4.1.24`) - thus you can always click on "releases" tab, or swap to the `tags` tab on the branches menu.

With that being said, no actual development work takes place in that mainline repository: instead, we adopt a "fork and pull" workflow. In practice this means that given a mainline repository `intelmedia/foo` you would *fork* this to `username/foo`, and then conduct all your development work in the fork. Upon completing your assigned work for the foo project, you would send a pull request to the upstream mainline repository. Look for the Fork button in the Github UI:

<div class="clearing">
  <img src="images/github-fork.png" width="300" />
</div>

Once you have a fork in place, clone your project by finding the git url in the UI:

<div class="clearing">
  <img src="images/github-url.png" width="250" />
</div>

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

Over time, versioning of software becomes a major issue, and different people attach different semantics to a version number. In an effort to disambiguate this issue for teams within the organization, the following is the versioning policy here at OnCue, and many systems assume this policy (where not following this policy could cause you problems).

* **Breaking**: for a change to be breaking, usually one of the following statements is true: a) my project is a library, and the change i'm making is *binary* incompatible with the users of my library, either through source changes made directly, or something transitive like the upgrade of dependencies. b) my project is a service, and the API provided for callers has changed in a way that is no longer compatible with what they were previously using, and its impossible for the old API to be supported further.

* **Feature**: regardless if the project is a library or a service, it is assumed that new features are added in a backward compatible way. This typically means implementing a feature in such a manner that the older versions of APIs can be phased out over a deprecation cycle. That cycle typically involves a three release process: feature set x, feature set x + feature set y, feature set y.

* **Patch**: patches are completely compatible with earlier versions of the released software, and more often than not are bug-fixes for implementation problems. It is not expected that consumers of these APIs would notice any kind of change (other than getting a better, more stable experience, naturally!)

<h2 id="travis" data-subheading-of="getting-started">
  Travis CI
</h2>

Our Travis CI installation is [located here](https://travis.oncue.verizon.net) and you will need a valid Github account in order to access it. Travis is intended for doing builds and functional testing: that is, everything should be self-contained to Travis, and it is not a catch-all location for arbitrary automation in the way Jenkins can too frequently be used. Travis is exceedingly simple to use, and to get started you simply need to enable a build for one of your projects.

Enabling a build for a given repository requires that you have admin rights to said repo. With the way our [iptv organization](https://github.oncue.verizon.net/iptv) has its teams setup, this means that you can enable builds for any repository which your team owns. For repositories that you do not own, but have visibility on, you can access builds and logs, but not control the build directly (as its not your team responsibility).

<div class="alert alert-warning" role="alert">
  <strong>Warning</strong> If you want to enable a build for a repository in your own user-space on github (e.g <a href="https://github.oncue.verizon.net/tim/howdy">tim/howdy</a> then the <code>travis</code> Github user must be added as <a href="https://help.github.com/articles/adding-collaborators-to-a-personal-repository/">repository collaborator</a>)
</div>

For most Scala-based projects, the following .travis.yml is all you need to get started. Place this file in the root of your Github repository in a file called `.travis.yml`:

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
  - find $HOME/.ivy2 -name "ivydata-*.properties" | xargs rm

cache:
  directories:
    - $HOME/.ivy2/cache
    - $HOME/.sbt/boot/scala-$TRAVIS_SCALA_VERSION

```

Travis supports a wide variety of languages and platforms, and we can build pretty much anything we want, in any way we want. If you require a build environment that is especially custom, then we can create a specialized build container for that purpose. Please speak to the [infrastructure engineering team](mailto:oncue.iptv.infrastructure@one.verizon.com) if you believe you have such a need.

<h3 id="nelson" data-subheading-of="getting-started">
  Nelson
</h3>

Nelson aims to be a fully automated deployment orchestration tool for your datacenter operating system.  <a href="https://github.oncue.verizon.net/pages/iptv/nelson/">Learn more.</a>

<h2 id="learning-scala" data-subheading-of="getting-started">
  Learning Scala
</h2>

If you're new to Scala we can provide a set of learning resources to study. Specifically the following books:

1. ***Functional Programming in Scala, Bjarnason &amp; Chiusano***. This book is highly recommended, not only because its co-author works on the architecture team but because its a great functional programming resource and walks you through the steps of learning functional programming and changing your thought process away from imperative thinking.

 - [On Amazon](https://www.amazon.com/Functional-Programming-Scala-Paul-Chiusano/dp/1617290653/ref=sr_1_1?ie=UTF8&qid=1470778265)

1. ***Programming Scala, Dean Wampler &amp; Alex Payne***. The most comprehensive and most up to date book about the Scala programming language currently available, considered a replacement for "Programming in Scala" by Odersky, which is showing its age.

 - [On Amazon](https://www.amazon.com/Programming-Scala-Scalability-Functional-Objects/dp/1491949856)

1. ***Learn you a Haskell for great good***. A classic functional programming book, targeted at people who want to learn the Haskell programming language. As this book introduces many of the functional programming concepts in a broad and easy to consume way, its still worth a read.

 - [Read for free online])(http://learnyouahaskell.com/chapters)
 - [On Amazon](https://www.amazon.com/Learn-You-Haskell-Great-Good/dp/1593272839)

1. ***Purely Functional Data Structures, Chris Okasaki***. Broadly considered a seminal work on functional data structures, this book shows you how there are always immutable solutions for problems that are classically implemented with mutable state; this book also shows that said abstractions can actually be as fast as their mutable cousins.
 
- [Free PDF](https://www.cs.cmu.edu/~rwh/theses/okasaki.pdf) 
- [On Amazon](https://www.amazon.com/Purely-Functional-Structures-Chris-Okasaki/dp/0521663504)

Finally, for non-internal resources we can highly recommend the following activities:

* Attend local Scala conferences and meetups that happen here in the bay (see the *Bay Area Scala Users Group* (BASE for short) and *Bay Area Scala* meetups)

<h2 id="testing-coverage" data-subheading-of="getting-started">
  Testing &amp; Coverage
</h2>

We use [ScalaTest](http://www.scalatest.org/) for tests. It's a super simple testing tool that supports a range of testing styles, with a straight-forward, no-magic approach to getting things done. We typically make use of `FlatSpec with Matchers` - see the ScalaTest documentation for more information

In addition to using ScalaTest as a testing framework, we highly encourage engineers to write property based tests whenever possible. ScalaTest integrates with [ScalaCheck](https://www.scalacheck.org/) to provide property based testing. Documentation on using ScalaCheck from within ScalaTest can be found [here](http://scalatest.org/user_guide/property_based_testing). If you are using the [sbt-verizon plugin](https://github.oncue.verizon.net/iptv/sbt-verizon) then ScalaCheck will already be on your classpath. 

While it is possible to use ScalaCheck standalone, and sbt has built in support for it, it is not advisable to do that as ScalaCheck is not a full blown testing framework. For instance it does not define any Matchers which means you need to express all of your properties using boolean assertions as opposed to rich Matchers that you can find in a framework like ScalaTest. Integration of ScalaCheck within ScalaTest allows you to define properties in almost the exact way you would otherwise, but using rich matchers that provide much more helpful output in the event properties are proven false.

#### What about Scala Specs2? Isn't it very similar to ScalaTest?

Yes, Specs2 is very similar to ScalaTest, and has a variety of matchers for testing various things. Both Specs2 and ScalaTest exist in a very similar space, and both Bill and Eric do a wonderful job on both products. That being said, ScalaTest is more obvious, and it uses less implicit methods in order to make things work - the net/net of that is less "why doesn't this work" moments for users. With this in mind, we aim to standardize on ScalaTest.

#### My tests already use Specs2, what should I do?

If you have an existing project using Specs2, for the now, it is ok to maintain those tests. Ideally we would prefer that everyone change over to ScalaTest at the earliest available opportunity (that makes sense for their deliverables and other engineering commitments).

<h2 id="onboarding-new-staff" data-subheading-of="getting-started">
  Onboarding New Staff
</h2>

Getting new staff setup in a timely fashion can be tricky if you're not entirely aware of all the systems and teams that you need to request access from. This list serves as a rudimentary guide as to what you - as a manager - needs to setup for a new employee.

### General Workarounds

1. Apply for the new employee badge at least two weeks before the employee start date. You must have a valid VZID in order to apply, and you'll need a portrait photo of the emplyoees face. Once gathered, your executive admin can make the badge application for you. Keep a look out for an approval pending email for the badge, as it will not be processed until that has been completed.

1. Order emplyoee laptop ahead of time and ensure that IT have it the day before the new hire starts. Often HR will not run orientation until 11am, so having the laptop means you can get the employee setup before orientatoin even begins (making use of the below section about the relevant systems)

### System Access

There are a variety of systems the new hire will require access too, but nearly everything (excluding USP) **can** be done before the start date.

#### AAORS for remote access

AAORs is the IT system that governs if your employee has remote access or not. Visit [the AAOR site](https://isapps.verizon.com/cvce/Webpages/) from *safari on mac or windows explorer*, then look for AORS menu on the left hand side. Click it and then open the menu item called "Individual Access Request". Enter the new employee VZID and hit continue, following the steps as you go. Once submitted, you will recieve (as their manager) an email asking you to approve the request. Go back to the main AORS site and look for Access Request Status, and plumb in the recipet number you got on the email. You should then be presented with the option to approve the request or not, and when prompted with a very large table of things to grant access for, you're looking for "Universal ID - Remote Access". Check the box, and complete the form.

### USP for OTP token and SPIN

<div class="alert alert-warning" role="alert">
  <strong>Note</strong> AORS must be complete before having the employee do this
</div>

Visit [usp.verizon.com](http://usp.verizon.com/) and have the employee setup their security profile, and SPIN (the 8-digit random number they will use as a part of their auth token). It is important - although quite tedious - that the user sets up their security questions at this time. In order to setup a new OTP device token, go to the right hand link list and choose "Universal Identity Services". Choose the second tab at the bottom called "Device Information", and then hit the "Add New Device" button to setup a new computer or mobile phone. It is recomended that the employee setup their laptop and a Verizon issued phone (if applicable) so that they have some redundancy in OTP provider.

### DevNet access

<div class="alert alert-warning" role="alert">
  <strong>Note</strong> You must have completed the USP setup and AORS for DevNet setup to actually work for the employee.
</div>

Visit [jira.verizon.com](https://jira.verizon.com) and file a new NPDAAA access request for DevNet. Fill out all the fields. If doing this before the employee has staretd, they must have a domain account, email and vzid already setup and you'll need to do it one or two days before the start date - much more and the admins will deny you. Be sure to file a `DevNet Access` request and have accurate information the first time.

### Slack

File a DOPS ticket on the CT labs JIRA (as their manager) or speak to Hans/Craig and ask for a favour ;-) Slack is a use it or loose it system: users that are inactive for two weeks are marked as inactive, and up for suspension. If your account becomes suspended, ask an admin nicely to restore your acccess.

### Github

File a DOPS ticket on the CT labs JIRA (as their manager) or speak to Hans and ask for a favour ;-) Github is a use it or loose it system: users that are inactive for a month will be marked domant and have their accounts suspended (as we pay per seat). If your account becomes suspended, ask an admin nicely to restore your acccess.

### {jira,confluence}.verizon.com

Only apply for this if the employee is going to be working with other teams in the mothership. This does not apply to most staff. [Visit the JIRA](http://jira.verizon.com/secure/Dashboard.jspa) and file a new Atlassian Tools Request under NPDAAA. Specify that you want JIRA and Confluence access and be sure to fill in all the fields. If the employee has not yet started work, be sure to highlight that in the notes and incldue email address and vzid.

### CT Labs JIRA

Nothing special needed over here, as the employees domain account will work as soon as their start date has passed.