## Overview
TBD

## Prerequisites
Each package requires:

* Java 7 (Oracle JDK preferred, but compatible with OpenJDK)
* EMR Access
  * Needs ability to create emr jobs
* S3 Access
  * read/write access to `s3://{xxxx,xxxx,xxxprod}-dsc-dataset-store` bucket (depending on the environment the package is getting deployed to)

The following configurations need to be supplied.

* `xxxxx.ads.env`: Environment for bucket selection. Defaults to `dev`, other choices: `null`, `xxxxa`, `xxxxx`
* `xxxxx.ads.dataset.scheduler.modelEvaluation.enable`: Toggle for enabling report workflows.  Reporting workflow periodically triggers an EMR job that evaluates the efficacy of our models.  This should be set to `true`
* `xxxxxx.xxx.xxxx.TestEvaluation.jar`: The s3 location of the model evaluation jar (`s3://{xxxx,xxxx,ixxxx}-dsc-datasetstore/model-test/xxx-model-test-assembly-(version).jar`).  This jar must be deployed as part of a separate deployment (refer to the [xxx-test-evaluator repo](http://github-xxx.xxx.xxxxxx.com/xxxxxx/xxx-xxxx-evaluator) for deployment information).

In addition to this configuration, the jar specified in config `xxxxxxx.test.dataset.scheduler.xxxxxEvaluation.jar` must exist.

## Deploying .jar files to S3

Each 'jar` needs to be uploaded to s3 into the `s3://{xxxx,null,null}-dsc-dataset-store/test-evaluator` directory (actual directory depends on the environment the package is getting deployed to).

The assembly jar can be found in the Nexus repo:

```
Group: xxxxx.ws.xxx-test-evaluator
Artifact: xxx-test-evaluator_2.10
```

The s3 path of this jar needs to be provided as the `xxxx.xxx.test.Evaluation.jar` config.

