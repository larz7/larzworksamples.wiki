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

* `xxxxx.ads.env`: Environment for bucket selection. Defaults to `dev`, other choices: `null`, `xxxxa`, `xxxxxd`
* `xxxxx.ads.dataset.scheduler.modelEvaluation.enable`: Toggle for enabling report workflows.  Reporting workflow periodically triggers an EMR job that evaluates the efficacy of our models.  This should be set to `true`
* `xxxxxx.ads.detect.modelEvaluation.jar`: The s3 location of the model evaluation jar (`s3://{imdev,imqa,improd}-dsc-datasetstore/model-evaluator/ads-model-evaluator-assembly-(version).jar`).  This jar must be deployed as part of a seperate deployment (refer to the [ads-model-evaluator repo](http://github-media.sc.xxxxxx.com/xxxxxx/ads-model-evaluator) for deployment information).

In addition to this configuration, the jar specified in config `xxxxxxx.ads.dataset.scheduler.modelEvaluation.jar` must exist.

## Deploying ads-model-evaluator-assembly jar to S3

The `ads-model-evaluator-assembly-(version).jar` needs to be uploaded to s3 into the `s3://{xxxx,null,null}-dsc-dataset-store/model-evaluator` directory (actual directory depends on the environment this is getting deployed to).

The assembly jar can be found in the nexus repo:

```
Group: xxxxx.ws.ads-model-evaluator
Artifact: ads-model-evaluator_2.10
```

The s3 path of this jar needs to be provided as the `xxxx.ads.detect.modelEvaluation.jar` config to the ads-dataset-browser.

