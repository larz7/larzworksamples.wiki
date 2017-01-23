The search api scala client is a scala library that provides an interface into the data provided by the search service. It can be used to access information about airings, channels, etc.

Note: versions 4 and beyond of the search client differ significantly from previous versions. For more information, check out the release notes.

The core module provides the models supported searches and their return types. Search.scala contains the supported searches. Note that each search type is parameterized on its response type (for example, AiringOverviewSearch corresponds to a response type that is a list of AiringOverview). These searches take a query argument. For example, the airing searches take an AiringQuery which can be a query on asset ID, channel ID, etc.

The http module provides the client to perform searches against the search web service. It uses S2S for HTTP communication.

The protocol module provides a binary protocol for encoding search client models.

usage

Here are pages that give examples on how to do things with the search client:

Create a query/search (tutorial)
search examples
Execute a query/search
Encode/decode a query
Testing
Working with nested immutable structures
dependency

Assuming you are using SBT and already have OnCue's nexus repository in your resolvers, you can add the dependency with:

libraryDependencies += "oncue.svc.search.client" %% "http" % "x.y.+"
Be sure to replace x and y in the version number with the major and minor version number from version.sbt. For example "4.0-SNAPSHOT" in version.sbt would correspond with `4.0.+".

If you don't already have an S2S dependency, you will probably need to also add that so you can make HTTP calls to the search API with the client.

using locally

The http client makes web service calls that require SSL certificates. If you are using the search client from within another project (such as maestro), you probably already have these certificates set up.

If you want to use this client in a standalone REPL session, do the following:

Follow the instructions in application.conf.sample.
sbt http/test:console
Type :paste and run some code. For example, you can try the code example given here (don't forget to actually execute the search).
TODO

Here are some items that have been planned/discussed. Some of them may not end up being implemented, but the majority probably will.

Shared code
There are models that should probably be shared between the search service and its client.
Querying for series data with an asset ID
If we get a linear asset back (that's what maestro stores in its cache) we have an asset ID. If we have it in the cache, we can get the series ID from that. If it's VOD then we need to make a call to request the series ID and then do a search like we had just queried on that series ID in the first place - would be nice if search service did this in one go.
Investigate more places that we can reuse objects
Algebraic data types have been created for many of the domain types (rating level, program type, etc) with case objects representing the known/common values. References to these case objects can be reused, which can save space in caches, etc. We should investigate whether there are more places that this pattern could help.