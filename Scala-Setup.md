<h1 id="build-setup" data-subheading-of="getting-started">
  Scala Build setup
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

IDE integration
=========================

Add module plugins to ~/.sbt/plugins. See [global plugins] (http://www.scala-sbt.org/release/docs/Using-Plugins.html)
for additional details. 

ScalaFmt
=========================

Scalafmt is a tool that:
* Checks your source files to see if they conform to a set of style rules
* Reformats your source files to force them into compliance with a set of style rules

If you attempt to merge files that violate these rules, your Travis build will fail with an error that looks like this:

<table> <tr> <td bgcolor="##FBF6D9">Exception in thread "main" org.scalafmt.Error$MisformattedFile: /home/travis/build/xxxx/xxxxx/./core/src/main/scala/intelmedia/ws/sdk/lib/drm/DrmManager.scala is mis-formatted</td> </tr> </table>

The style rules are in this file: [.scalafmt.conf](.scalafmt.conf)

There is an optional Intellij plugin.  You can use it to reformat files from within the IDE.  Installation instructions
can be found [here](https://olafurpg.github.io/scalafmt/#Installation)

To check the format you can use the following alias command:

`sbt checkFormat`

This project has the scalafmt sbt plugin.  You can **reformat all of your code** with a **sbt single command**:

`sbt format`





