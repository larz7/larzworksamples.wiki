<h2 id="travis" data-subheading-of="getting-started">
  Travis CI
</h2>

Our Travis CI installation is [located here](https://travis.null.net) and you will need a valid Github account in order to access it. Travis is intended for doing builds and functional testing: that is, everything should be self-contained to Travis, and it is not a catch-all location for arbitrary automation in the way Jenkins can too frequently be used. Travis is exceedingly simple to use, and to get started you simply need to enable a build for one of your projects.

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

We use [ScalaTest](http://www.scalatest.org/) for testing. ScalaTest supports a range of testing styles, with a straight-forward, no-magic approach to getting things done. We typically make use of `FlatSpec with Matchers` - see the ScalaTest documentation for more information

In addition to using ScalaTest as a testing framework, we highly encourage engineers to write property based tests whenever possible. ScalaTest integrates with [ScalaCheck](https://www.scalacheck.org/) to provide property based testing. Documentation on using ScalaCheck from within ScalaTest can be found [here](http://scalatest.org/user_guide/property_based_testing). If you are using the [sbt-verizon plugin](https://github.xxx.xxxx.net/iptv/sbt-verizon) then ScalaCheck will already be on your classpath. 

While it is possible to use ScalaCheck standalone, and sbt has built in support for it, it is not advisable to do that as ScalaCheck is not a full blown testing framework. For instance it does not define any Matchers which means you need to express all of your properties using boolean assertions as opposed to rich Matchers that you can find in a framework like ScalaTest. Integration of ScalaCheck within ScalaTest allows you to define properties in almost the exact way you would otherwise, but using rich matchers that provide much more helpful output in the event properties are proven false.

#### What about Scala Specs2? Isn't it very similar to ScalaTest?

Yes, Specs2 is very similar to ScalaTest, and has a variety of matchers for testing various things. Both Specs2 and ScalaTest exist in a very similar space, and both Bill and Eric do a wonderful job on both products. That being said, ScalaTest is more obvious, and it uses less implicit methods in order to make things work - the net/net of that is less "why doesn't this work" moments for users. With this in mind, we aim to standardize on ScalaTest.

#### My tests already use Specs2, what should I do?

If you have an existing project using Specs2, for the now, it is ok to maintain those tests. Ideally we would prefer that everyone change over to ScalaTest at the earliest available opportunity (that makes sense for their deliverables and other engineering commitments).