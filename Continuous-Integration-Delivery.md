<h2 id="travis" data-subheading-of="getting-started">
  Travis CI
</h2>

Travis CI installation is [located here](https://travis.null.net).  You will need a valid Github account in order to access it. Travis is intended for doing builds and functional testing: that is, everything should be self-contained to Travis, and it is not a catch-all location for arbitrary automation in the way Jenkins can too frequently be used. Travis is exceedingly simple to use, and to get started you simply need to enable a build for one of your projects.

Enabling a build for a given repository requires that you have admin rights to said repo. With the way our [iptv organization](https://github.null.net/iptv) has its teams setup, this means that you can enable builds for any repository which your team owns. For repositories that you do not own, but have visibility on, you can access builds and logs, but not control the build directly (as its not your team responsibility).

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

Travis supports a wide variety of languages and platforms. If you require a build environment that is customized then we can create a build container for that purpose. refer to the [infrastructure engineering team](mailto:xxxx.ixxxxx.infrastructure@xxxxx.com) if you have such a need.

<h3 id="nelson" data-subheading-of="getting-started">
  Nelson
</h3>

Nelson aims to be a fully automated deployment orchestration tool for your datacenter operating system.  <a href="https://github.xxxx.xxxxx.net/pages/xxxxx/nelson/">Learn more.</a>

