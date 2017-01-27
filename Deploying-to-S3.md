## Overview
TBD

## Prerequisites
The `ads-dataset-browser` requires:

* Java 7 (Oracle JDK preferred, but compatible with OpenJDK)
* EMR Access
  * Needs ability to create emr jobs
* S3 Access
  * read/write access to `s3://{ixdev,imxqa,ixxprod}-dsc-dataset-store` bucket (depending on the environment this is getting deployed to)

The following configurations should be supplied:

* `xxxxx.ads.env`: Environment for bucket selection. Defaults to `dev`, other choices: `ixdev`, `ixxqa`, `ixxxprod`
* `xxxxx.ads.dataset.scheduler.modelEvaluation.enable`: Toggle for enabling report workflows.  Reporting workflow periodically triggers an EMR job that evaluates the efficacy of our models.  This should be set to `true`
* `xxxxxx.ads.detect.modelEvaluation.jar`: The s3 location of the model evaluation jar (`s3://{imdev,imqa,improd}-dsc-datasetstore/model-evaluator/ads-model-evaluator-assembly-(version).jar`).  This jar must be deployed as part of a seperate deployment (refer to the [ads-model-evaluator repo](http://github-media.sc.xxxxxx.com/xxxxxx/ads-model-evaluator) for deployment information).

In addition to this configuration, the jar specified in config `xxxxxxx.ads.dataset.scheduler.modelEvaluation.jar` must exist.

## Deploying ads-model-evaluator-assembly jar to S3

The `ads-model-evaluator-assembly-(version).jar` needs to be uploaded to s3 into the `s3://{imdev,imqa,improd}-dsc-dataset-store/model-evaluator` directory (actual directory depends on the environment this is getting deployed to).

The assembly jar can be found in the nexus repo:

```
Group: intelmedia.ws.ads-model-evaluator
Artifact: ads-model-evaluator_2.10
```

The s3 path of this jar needs to be provided as the `xxxx.ads.detect.modelEvaluation.jar` config to the ads-dataset-browser.

# Logo Detection Trainer

The logo detection trainer is currently piggybacked onto the ads-dataset project.

## Setup

The processes to automatically run these steps are currently under development.  For testing purposes,
In order to run Logo Detection Trainer locally, please follow these steps:

### Step 1: Install libtbb

`brew install tbb`

### Step 2: Start the sbt interactive console with appropriate args

`$ sbt -Dlogback.configurationFile=~/workspace/ads-dataset-api/conf/logger.xml -xxxxxx.ads.env=imdev console`

### Step 3: Go into paste mode

Once the interactive console has been loaded, run the following command:

`$ :paste`

### Step 4: Copy code below into console

````
import xxxxxxxa.ads.logodetection._
import scala.concurrent.ExecutionContext.Implicits.global
import java.io.File
import xxxxx.ads.Clients
import xxxxxx.ads.blobstore._
import scala.concurrent.Await
import scala.concurrent.duration.Duration
val openCVHome = new File("native/Darwin/opencv")
val bs = new S3Store(Clients.s3Client)
val dc = new DatasetCreator(bs, openCVHome)

val train = dc.generateAndTrain("CNNHD", dc.defaultConfig)
Await.result(train, Duration.Inf)
```

Press Ctrl+D to run.
