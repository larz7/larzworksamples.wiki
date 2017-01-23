# Dataset Browser API

A centralized service for viewing, creating, and manipulating instance data.

This service provides:

* The ability to post ad-hoc models
* The ability to view models
* The ability to view samples
* The ability to post ad-hoc features
* The ability to view features
* And much more...

# Table of Contents

 - [API](#api)
   - [Model APIs](#post-ad-hoc-model-to-instance)
   - [Sample APIs](#list-valid-samples-for-a-range-of-days)
   - [Feature APIs](#post-ad-hoc-feature-to-instance)
   - [Ads Asset APIs](#ads-asset-apis)
   - [Logo Asset APIs](#logo-asset-apis)
   - [Truth APIs](#truth-apis)
 - [Proposed APIs](#proposed-apis)

## Important assumptions

* All requests unless otherwise specified, all requests containing json must set the `Content-Type` HTTP header to `application/json` or `text/json`
* Unless otherwise specified, all timestamps will be in pts90

## Teminology/Concepts

The dataset browser API attempts to abstract much of the details of dataset updates/consumption as possible from the end-user.  However, it behooves the user to have at least some idea as to what he/she is doing.  To avoid confusion, the following section will explicitly state the terminology and other concepts that the dataset browser API uses.

* *model* - the results of the evaluation of a model against a given asset.
  * *production model* - a model evaluation was computed through the regular production process.
  * *ad-hoc model* - a model whose evaluation was computed through any other means than the regular production process.

# API

In order to make a request, you should first obtain a certificate, then:

`curl -v --cert=~/.controller.pem:password https://improd-ads-dataset-api-3-0-32.svc.m.infra-host.com:9443/`

## Post ad-hoc model to Instance

Posts Ad-hoc models directly to the datastore.

`POST /ad-marking/:instanceId/models/:modelType/:modelName/:tag/:version[?overwrite=true]`

Models are expected adhere to the following json structure:
```javascript
[
  { // Model Result Object
    startTime: /* start time in pts90 */,
    endTime: /* end time in pts90 */,
    adPods: [
      { // Ad Pod data
        id: /* unique identifier */,
        startTime: /* start time in pts90 */,
        endTime: /* end time in pts90 */,
        ads: [
          { // Ad data
            id: /* unique identifier */,
            startTime: /* start time in pts90 */,
            endTime: /* end time in pts90 */,
            title: /* string */
          },
          ...
        ]
      },
      ...
    ],
    adPodExceptions: [
      {
        startTime: /* number */,
        endTime: /* number */,
        reason: /* string */
      },
      ...
    ]
  }
  ...
]
```

**In addition, the following must hold true:**

* There must be **exactly 4** model result objects representing a 5 minute chunk
* Ad pod ids need to be unique across all ad pods declared in this instance
* Ad ids need to be unique for all ads within the ad pods
* Start and end times of ads must be within the start and end time of ad pods
* The model for this (instance id, model, tag, version) must not exist (or overwrite must be set to true)

### Response

* *200 OK* if the post was successful
* *500 Bad Request* if validation (see above) failed

### Sample content:
```javascript
[
  {
    "startTime": 124201404000000,
    "endTime": 124201431000000,
    "adPods": [
      {
        "id": "1a24e8ba-e740-4328-a2ec-4deefb63fe20",
        "startTime": 124201418031000,
        "ads": [
          {
            "id": "e084a1bfbad4ed02.wav",
            "startTime": 124201418031000,
            "endTime": 124201420731000,
            "title": "Residence Inn TV Spot, Penguins Residence Inn TV Spot, Penguins"
          },
          {
           "id": "b4ca58e998eb3964.wav",
           "startTime": 124201420688250,
           "endTime": 124201423388250,
           "title": "Land Rover Sport TV Spot, To the Top Land Rover Sport TV Spot, To the Top"
          }
        ]
      }
    ],
    "exceptions": [ ]
  },
  // 4 more of these ...

]
```

## Get model data for an instance

Retrieves model data for an instance.

Note that this API does not make a distinction between ad-hoc models.  The API will show results for both models and ad-hoc models.  If a run-time model and ad-hoc model exists under the same (instance id, model, tag, version) tuple, then the run-time model result will be displayed

`GET /ad-marking/:instanceId/models/:modelType/:model/:tag/:version`

### Response

* 200 with the model data in JSON form if the model exists
* 404 if the model does not exist

### Sample Response

```javascript
[
  {
    "startTime": 124201404000000,
    "endTime": 124201431000000,
    "adPods": [
      {
        "id": "1a24e8ba-e740-4328-a2ec-4deefb63fe20",
        "startTime": 124201418031000,
        "ads": [
          {
            "id": "e084a1bfbad4ed02.wav",
            "startTime": 124201418031000,
            "endTime": 124201420731000,
            "title": "Residence Inn TV Spot, Penguins Residence Inn TV Spot, Penguins"
          },
          {
           "id": "b4ca58e998eb3964.wav",
           "startTime": 124201420688250,
           "endTime": 124201423388250,
           "title": "Land Rover Sport TV Spot, To the Top Land Rover Sport TV Spot, To the Top"
          }
        ]
      }
    ],
    "exceptions": [ ]
  },
  // 4 more of these ...
]
```

## List valid samples for a range of days

Given a date range the API lists all the valid samples generated. The default date is today.
When the time range is larger than the range of samples available subset of the samples are listed.
Both the form and to dates are inclusive.

`GET /ad-marking/samples?from=YYYYmmDD&to=YYYYmmDD`
`GET /ad-marking/samples?from=YYYYmmDD`
`GET /ad-marking/samples`

### Response

* *200 OK* with a json array of json objects corresponding to instance ids
* *500* Bad Request if the date is not with in the limits of the oldest and the latest sample

The json object attached will have the following structure

```javascript
[
    "instances":
    [
        {
            "id":/* string */
            "asset":{
                /* contents of the asset file */
            }
        },
        // etc...
    ],
    "exceptions":
    [
        {
            "id":/* string */
            "errorCode":/* string */
        },
         // etc...
    ]
]
```

### Sample Response
```javascript
[
    "instances":
    [
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82948c3e",
            asset:{
                "channel": "KPIXDT",
                "startPts90": 123456789,
                "endPts90": 123476789,
                "thumbnails": 71928
            }
        },
        {
            "id": "f5c19a4a-7127-419a-b6c8-87ad83428c3e",
            "channel": "CNNHD",
            "startPts90": 123456789,
            "endPts90": 123476789,
            "thumbnails": 71928
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82946e23",
            "channel":"KBUDT",
            "startPts90": 123456789,
            "endPts90": 123476789,
            "thumbnails": 71928
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82937e7d",
            "channel":"CCHD",
            "startPts90": 123456789,
            "endPts90": 123476789,
            "thumbnails": 71928
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad829a23de",
            "channel":"WPAXT",
            "startPts90": 123456789,
            "endPts90": 123476789,
            "thumbnails": 71928
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82912345",
            "channel":"FOXHD",
            "startPts90": 123456789,
            "endPts90": 123476789,
            "thumbnails": 71928
        }
    ],
    "exceptions":
    [
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82912967",
            "errorCode":"NOT_ACCESSIBLE",
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87fe82912967",
            "errorCode":"PARSING_FAILURE"
        }
    ]

]
```



## List reviewed samples for a range of days

Given a date lists all the samples reviewed. The default date when not provided is today. We will be listing only completed samples. When the time range is larger than the range of reviwed samples available only the subset of the samples are listed.

`GET /ad-marking/reviews?from=YYYYmmDD&to=YYYYmmDD`
`GET /ad-marking/reviews?from=YYYYmmDD`
`GET /ad-marking/reviews`


### Response

* *200 OK* with a json array of json objects corresponding to instance ids reviewed
* *500* Bad Request if the date is not with in the limits of the oldest and the latest sample reviewed

The json object attached will have the following structure

```javascript
[
    "instances":
    [
        {
            "id":/* string */
            "channel":/* string */
            "reviewers":/* list of strings */
        },
        // etc...
    ],
    "exceptions":
    [
        {
            "id":/* string */
            "errorCode":/* string */
        },
        // etc...
    ]
]
```

### Sample Response
```javascript
[
    "instances":
    [
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82948c3e",
            "channel": "KPIXDT",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        },
        {
            "id": "f5c19a4a-7127-419a-b6c8-87ad83428c3e",
            "channel": "CNNHD",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82946e23",
            "channel":"KBUDT",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82937e7d",
            "channel":"CCHD",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad829a23de",
            "channel":"WPAXT",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82912345",
            "channel":"FOXHD",
            "reviewers":["reviewer1", "reviewer2","reviewer3"]
        }
    ],
    "exceptions":
    [
        {
            "id":"f5c19a4a-7127-419a-b6c8-87ad82912967",
            "errorCode":"NOT_ACCESSIBLE",
        },
        {
            "id":"f5c19a4a-7127-419a-b6c8-87fe82912967",
            "errorCode":"PARSING_FAILURE"
        }
    ]

]
```

## Post ad-hoc feature to Instance

Posts Ad-hoc feature directly to the datastore.  A feature is free-form json and can span either a single frame, a sliding window, or a chunk.

Due to the ad-hoc nature of the request, the ads-dataset-api will only be able to prevent overwriting of existing features and
ensure that the json is valid.

It is up to the producer to:
 - know the type of feature being posted (frame, window, or chunk)
 - ensure that the id corresponds with the correct feature
 - ensure that the feature data is correct
 - convey the type of feature and the structure of the data to the consumer (see Post ad-hoc feature metadata section)

`POST /ad-marking/:instanceId/features/:featureType/:tag[?overwrite=true]`

Features are expected adhere to the following json structure:
```javascript
[
  { // Feature Result Object
    id: /* unique id (int) */,
    feature: {
      /* feature data */
    }
  },
  ...
]
```

**In addition, the following must hold true:**
* The tuple (instance id, feature, tag, feature id) must be unique
* All features for this (instance id, feature, tag) must not exist (or overwrite must be set to true)

### Response

* *200 OK* if the post was successful
* *500 Bad Request* if validation (see above) failed
  * Response body will contain a list of errors

### Sample content:
```javascript
[
  {
    "id": 124201404000000,
    "feature": {
      {
        AudioFeatureFilename: "KABCDT-seg-124759980000000-features-a.ts",
        VideoFeatureFilename: "KABCDT-seg-124759980000000-features-v.ts",
        video: [
          {
            timestamp: 124759980000900,
            lum: 74,
            psnr: 31,
            x264: {
              aq: 42,
              cpbdur: 2,
              d: "-",
              dur: 2,
              imb: 920,
              in: 0,
              misc: 6231,
              mv: 6131,
              out: 0,
              pmb: 0,
              q: 46.38000106811523,
              ref: 59,
              smb: 0,
              tex: 13630,
              type: "I"
            }
          },
          ...
        ]
      }
  },
  // more of these ...
]
```

## Post ad-hoc feature metadata to Instance

In order to facilitate the producer/consumer dialogue, the ads-dataset-api will provide a mechanism for the producer to provide details about the feature data.

`POST /ad-marking/:instanceId/features-meta/:featureType/:tag[?overwrite=true]`

Meta-data can be a free-form json object.

### Response

* *200 OK* if the post was successful
* *500 Bad Request* if meta-data is not valid json

## Get feature data for an instance

Retrieves feature data for an instance.

Note that this API does not make a distinction between ad-hoc features.  The API will show results for both features and ad-hoc features.  If a run-time feature and ad-hoc feature exists under the same (instance id, feature, tag, feature id) tuple, then the run-time feature result will be displayed.

**IMPORTANT**: Due to the potential size of the features, this request might take a long time to return fully.  Please set your ranges and timeouts appropriately

`GET /ad-marking/:instanceId/features/:featureType/:tag[?from=:fromid&to=:toid]`

### Response

* 200 with the feature data in JSON form if the feature exists
* 404 if the feature does not exist
* 500 if the range is invalid (e.g. not a valid id, is a negative range)

### Sample Response

```javascript
{
  "metadata": {
    /** will contain metadata about the features being pulled, if exists" **/
  }
  "features": [
    {
      "id": 124201404000000,
      "feature": {
        AudioFeatureFilename: "KABCDT-seg-124759980000000-features-a.ts",
        VideoFeatureFilename: "KABCDT-seg-124759980000000-features-v.ts",
        video: [
          {
            timestamp: 124759980000900,
            lum: 74,
            psnr: 31,
            x264: {
              aq: 42,
              cpbdur: 2,
              d: "-",
              dur: 2,
              imb: 920,
              in: 0,
              misc: 6231,
              mv: 6131,
              out: 0,
              pmb: 0,
              q: 46.38000106811523,
              ref: 59,
              smb: 0,
              tex: 13630,
              type: "I"
            }
          },
          ...
        ]
      }
    },
    // more of these ...
  ]
  "exceptions": [ ]
}
```

## Get feature metadata for an instance

Sometimes, it may be desirable to get the metadata for a feature without having to pull the entire feature dataset.  This api provides
that facility.

`GET /ad-marking/:instanceId/features-meta/:featureType/:tag`

### Response

* 200 with the feature data in JSON form if the feature exists
* 404 if the feature does not exist

## List model evaluation reports by jobId

Given a date, return the model evaluation reports

`GET /ad-marking/models/ad-detection/:modelName/:jobId`

POST body will contain a json array of instance ids string:
```javascript
[ jobId1, jobId2, ... ]
```

### Sample Input

```javascript
[ "job-2013101213", "job-2013101214" ]
```

### Response

* *200 OK* with a json array of json objects corresponding with the model evaluation report fields
  * If the model does not exist for an instance, result will be a json object
* *500 Bad Request* if body was not valid json

The json object attached to each instance will have the following structure:
```javascript
{
  "instanceIds": [ /* instance ids */ ],
  "discrete": [
    {
      "channelId": /* string */
      "precision": /* decimal */,
      "recall": /* decimal */,
      "f1": /* decimal */,
      "tp": /* decimal */,
      "fp": /* decimal */,
      "tpTime": /* decimal */,
      "fpTime": /* decimal */,
      "tpTimeRatio": /* decimal */
    },
    // ...
  ],
  "percentile": [
    {
      "channelId": /* string */,
      "pStart1": /* decimal */, "pEnd1": /* decimal */, "pDuration1": /* decimal */,
      "pStart5": /* decimal */, "pEnd5": /* decimal */, "pDuration5": /* decimal */,
      "pStart15": /* decimal */, "pEnd15": /* decimal */,"pDuration15": /* decimal */,
      "pStart30": /* decimal */, "pEnd30": /* decimal */, "pDuration30": /* decimal */,
      "pStart60": /* decimal */, "pEnd60": /* decimal */, "pDuration60": /* decimal */,
      "pStart120": /* decimal */, "pEnd120": /* decimal */, "pDuration120": /* decimal */
    },
    // ...
  ],
  "time": [
    {
      "channelId": /* string */,
      "rmseStart": /* decimal */, "rmseEnd": /* decimal */, "rmseDuration": /* decimal */,
      "maeStart": /* decimal */, "maeEnd": /* decimal */, "maeDuration": /* decimal */,
      "meanStart": /* decimal */, "meanEnd": /* decimal */, "meanDuration": /* decimal */,
      "sdStart": /* decimal */, "sdEnd": /* decimal */, "sdDuration": /* decimal */
    },
    // ...
  ]
}
```

### Sample Response

```javascript
[
  { // Example object if model exists for instance id
    "instanceIds": [ "001fa0a5-61dc-b912-9a6d-01418ac94f30" ],
    "discrete": { /* discrete metrics */ }
    "percentile": { /* percentile metrics */ }
    "time": { /* time metrics */ }
  },
  // etc...
]
```

## Ads Asset apis
CRUD operations on Ads asset entity

Create an asset

`POST /assets/ads`

Assets are expected adhere to the following json structure:
```javascript
{
	"instanceId": /* unique instance id (UUID) */,
	"channelId": /* Channel id (String) */,
	"samplingDate": /* Last updated date time in pts90 (Long) */,
	"startPts90": /* Start time in pts90 (Long) */,
	"endPts90": /* End time in pts90 (Long) */,
	"thumbnails": /* Number of thumbnails (Int) */,
	"confidence": /* Reviews confidence (Double) */,
	"reviewers": /* Names of the reviewers (Set[String]), optional */,
	"hasTruth": /* has truth true/false (Boolean), optional */
}
```
### Response

* *200 OK* if the post was successful
* *409 Conflict* if asset already exists
* *400 Bad Request* if validation failed
  * Response body will contain a list of errors

### Sample content:
```javascript
{
	"instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
	"channelId": "KPIXDT",
	"samplingDate": 129375253000000,
	"startPts90": 129375252000000,
	"endPts90": 129375360000000,
	"thumbnails": 123,
	"confidence": 0.9,
	"reviewers": ["jrsanfix"],
	"hasTruth": false
}
```

## Get an asset
Get an asset for a given channel id and instance id

`GET /assets/ads/:channelId/:instanceId`

### Response
* 200 with the asset data in JSON form if the asset exists
* 404 if the asset does not exist

### Sample Response
```javascript
{
	"instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
	"channelId": "KPIXDT",
	"samplingDate": 129375253000000,
	"startPts90": 129375252000000,
	"endPts90": 129375360000000,
	"thumbnails": 123,
	"confidence": 0.9,
	"reviewers": ["jrsanfix"],
	"hasTruth": false
}
```

### Get assets to generate truth 
Find the assets with 3 reviews and no truth

`GET /assets/ads/:channelId?hasTruth=false&reviewerCount=3`

### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript
[
    {
        "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
        "channelId": "KPIXDT",
        "samplingDate": 129375253000000,
        "startPts90": 129375252000000,
        "endPts90": 129375360000000,
        "thumbnails": 123,
        "reviewers": [
            "r1",
            "r2",
            "r3"
        ],
        "hasTruth": false
    },
// more of these ...
]
```

### Get assets for training 
Find the assets with truth and given confidence (default 0.9)

`GET /assets/ads/:channelId?hasTruth=true&confidence=0.95`

### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript
[
    {
        "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
        "channelId": "KPIXDT",
        "samplingDate": 129375253000000,
        "startPts90": 129375252000000,
        "endPts90": 129375360000000,
        "thumbnails": 123,
        "confidence": 0.95,
        "reviewers": [
            "r1",
            "r2",
            "r3"
        ],
        "hasTruth": true
    },
// more of these ...
]
```
### Update asset
Update an asset i.e. truth, confidence and reviewers

`PUT /assets/ads/:channelId/:instanceId`

Update is expected adhere to the following json structure:
```javascript
{
	"reviewers": /* Names of the reviewers (Set[String]), optional */,
	"hasTruth": /* has truth true/false (Boolean), optional */,
	"confidence": /* Reviews confidence (Double) */
}
```
### Response
* *200 OK* if the put was successful
* *400 Bad Request* if validation failed
  * Response body will contain a list of errors

### Sample content:
```javascript
{
	"reviewers": ["jrsanfix"],
	"hasTruth": false,
	"confidence": 0.9
}
```
### Delete an asset
Delete an asset

`DELETE /assets/ads/:channelId/:instanceId`

### Response
* *200 OK* if the delete was successful

### Get Instance Count

`GET /assets/ads/count/:channelId?hasTruth=true`
Get the number of assets with truth for a given channel
### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript

    {
       "channelId": "KPIXDT",
       "assetCount": 60
    }

```




## Logo Asset apis
CRUD operations on Logo asset entity

Create an asset

`POST /assets/logo`

Assets are expected adhere to the following json structure:
```javascript
{
  "instanceId": /* unique instance id (UUID) */,
  "channelId": /* Channel id (String) */,
  "samplingDate": /* Last updated date time in pts90 (Long) */,
  "startPts90": /* Start time in pts90 (Long) */,
  "endPts90": /* End time in pts90 (Long) */,
  "thumbnails": /* Number of thumbnails (Int) */,
  "confidence": /* Reviews confidence (Double) */,
  "reviewers": /* Names of the reviewers (Set[String]), optional */,
  "hasTruth": /* has truth true/false (Boolean), optional */
}
```
### Response

* *200 OK* if the post was successful
* *409 Conflict* if asset already exists
* *400 Bad Request* if validation failed
  * Response body will contain a list of errors

### Sample content:
```javascript
{
  "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
  "channelId": "KPIXDT",
  "samplingDate": 129375253000000,
  "startPts90": 129375252000000,
  "endPts90": 129375360000000,
  "thumbnails": 123,
  "confidence": 0.9,
  "reviewers": ["jrsanfix"],
  "hasTruth": false
}
```

## Get an asset
Get an asset for a given channel id and instance id

`GET /assets/logo/:channelId/:instanceId`

### Response
* 200 with the asset data in JSON form if the asset exists
* 404 if the asset does not exist

### Sample Response
```javascript
{
  "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
  "channelId": "KPIXDT",
  "samplingDate": 129375253000000,
  "startPts90": 129375252000000,
  "endPts90": 129375360000000,
  "thumbnails": 123,
  "confidence": 0.9,
  "reviewers": ["jrsanfix"],
  "hasTruth": false
}
```

### Get assets to generate truth 
Find the assets with 3 reviews and no truth

`GET /assets/logo/:channelId?hasTruth=false&reviewerCount=3`

### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript
[
    {
        "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
        "channelId": "KPIXDT",
        "samplingDate": 129375253000000,
        "startPts90": 129375252000000,
        "endPts90": 129375360000000,
        "thumbnails": 123,
        "reviewers": [
            "r1",
            "r2",
            "r3"
        ],
        "hasTruth": false
    },
// more of these ...
]
```

### Get assets for training 
Find the assets with truth and confidence (default is 0.9)

`GET /assets/logo/:channelId?hasTruth=true&confidence=0.95`

### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript
[
    {
        "instanceId": "c9746554-6db8-bb42-0bb7-014666c3c651",
        "channelId": "KPIXDT",
        "samplingDate": 129375253000000,
        "startPts90": 129375252000000,
        "endPts90": 129375360000000,
        "thumbnails": 123,
        "confidence": 0.95,
        "reviewers": [
            "r1",
            "r2",
            "r3"
        ],
        "hasTruth": true
    },
// more of these ...
]
```
### Update asset
Update asset i.e. truth, confidence and reviewers

`PUT /assets/logo/:channelId/:instanceId`

Update is expected adhere to the following json structure:
```javascript
{
  "reviewers": /* Names of the reviewers (Set[String]), optional */,
  "hasTruth": /* has truth true/false (Boolean), optional */,
  "confidence": /* Reviews confidence (Double) */,
}
```
### Response
* *200 OK* if the put was successful
* *400 Bad Request* if validation failed
  * Response body will contain a list of errors

### Sample content:
```javascript
{
  "reviewers": ["jrsanfix"],
  "hasTruth": false,
  "confidence": 0.9
}
```
### Delete an asset
Delete an asset

`DELETE /assets/logo/:channelId/:instanceId`

### Response
* *200 OK* if the delete was successful

### Get Instance Count

`GET /assets/logo/count/:channelId?hasTruth=true`
Get the number of logo detection assets for a given channel
### Response
* 200 with the asset data in JSON form if the asset exists

### Sample Response
```javascript

    {
       "channelId": "KPIXDT",
       "assetCount": 200
    }

```

## Truth apis

### Get truth

`GET /ad-marking/truth/ad-detection/:channelId/:instanceId`

Get truth for a given channelId and instanceId
### Response
* 200 with the truth
* 404 if the truth is not found
 
### Sample Response
```javascript

{
	"startTime": 127210716000000,
	"endTime": 127210824000000,
	"adPods": [{
		"id": "1864cde0-5304-b000-0000-0154050babc6",
		"startTime": 127210818420000,
		"endTime": 127210824000000
	}]
}

```

# Proposed APIs

Below is a list of proposed APIs that may be implemented.  Please note that these APIs are only proposed and therefore do not exist.

## Get truth for an instance

Given an instance, return the truth adpods

`POST /ad-marking/:instanceId/models/:modelType/:modelName/:tag/:version[?overwrite=true]`
`GET /ad-marking/truth/ad-detection/:instanceId`

### Response

* *200 OK* with a json object corresponding to the truth adpods
* *404 Not Found* if the truth model does not exist for this instance
* *500 Bad Request* if body was not valid json

The response will have the following structure:
```javascript
{
  "instanceId": /* string */,
  "startTime": /* number */,
  "endTime": /* number */,
  "adPods": [
    {
      "id": /* string */,
      "startTime": /* decimal */,
      "endTime": /* decimal */,
      "ads": [
        {
          "id": /* string */,
          "startTime": /* decimal */,
          "endTime": /* decimal */,
          "duration": /* decimal */
          "fps": /* decimal */
          "tags": [ /* string */ ],
          "reviewers": [ /* string */ ],
        }
        // etc...
      ]
    },
    // etc...
  ]
}
```

### Sample Response

```javascript
{ // Example object if truth exists for instance id
  "instanceId": "f5c19a4a-7127-419a-b6c8-87ad82948c3e"
  "startTime": 124201404000000,
  "endTime": 124201431000000,
  "adPods": [
    {
      "id": "1a24e8ba-e740-4328-a2ec-4deefb63fe20",
      "startTime": 124201418031000,
      "ads": [
        {
          "id": "2a809e4e-abc1-4f04-a829-717ba3c2e001",
          "startTime": 124201418031000,
          "endTime": 124201419031000,
          "tags": [ "promo", "ktvu",  "mobile" ],
          "reviewers": [ "befriedx", "jrsanfix", "kjhiltox" ]
        }
      ]
    }
  ],
  "exceptions": [ ]
}
```

## List ground truth results

List all available truth results for a given date range.  Date used in range corresponds with start timestamp of asset

`GET /ad-marking/models/ad-detection/truth?from=YYYYmmDDhh&to=YYYYmmDDhh`

### Response

* *200 OK* with a json array of json objects corresponding with the instances
  * Instances in the date range that do not have truth will show up as json objects with only the instanceId populated
* *500 Bad Request* if body was not valid json

The json object attached to each instance will have the following structure:
```javascript
[
  {
    "instanceId": /* string */,
    "startTime": /* number */,
    "endTime": /* number */,
    "fps": /* number */,
    "adPods": [
      {
        "id": /* string */,
        "startTime": /* decimal */,
        "endTime": /* decimal */,
        "ads": [
          {
            "id": /* string */,
            "startTime": /* decimal */,
            "endTime": /* decimal */,
            "duration": /* decimal */
            "fps": /* decimal */
            "tags": [ /* string */ ],
            "reviewers": [ /* string */ ],
          }
          // etc...
        ]
      },
      // etc...
    ]
  },
  // etc...
]
```

### Sample Response

```javascript
[
  { // Example object if truth exists for instance id
    "instanceId": "f5c19a4a-7127-419a-b6c8-87ad82948c3e"
    "startTime": 124201404000000,
    "endTime": 124201431000000,
    "fps": 59.9,
    "adPods": [
      {
        "id": "1a24e8ba-e740-4328-a2ec-4deefb63fe20",
        "startTime": 124201418031000,
        "ads": [
          {
            "id": "2a809e4e-abc1-4f04-a829-717ba3c2e001",
            "startTime": 124201418031000,
            "endTime": 124201419031000,
            "tags": [ "promo", "ktvu",  "mobile" ],
            "reviewers": [ "befriedx", "jrsanfix", "kjhiltox" ]
          }
        ]
      }
    ]
    "exceptions": [ ]
  },
  { // Example object if truth does not exist for instance id
    "instanceId": "001fa0a5-61dc-b912-9a6d-01418ac94f30"
  },
  // etc...
]
```

## List available ground truth results by instances

`POST /ad-marking/models/ad-detection/truth`

TODO, but this will be very similar to List available truth results by date range

## List model evaluation results by date range

List all available truth results for a given date range.  Date used in range corresponds with start timestamp of asset

`GET /ad-marking/models/ad-detection/truth?from=YYYYmmDDhh&to=YYYYmmDDhh`

### Response

Response is similar to response of `List model evaluation reports by jobId`

# Deployment

The `ads-dataset-browser` requires:

* Java 7 (Oracle JDK preferred, but compatible with OpenJDK)
* EMR Access
  * Needs ability to create emr jobs
* S3 Access
  * read/write access to `s3://{imdev,imqa,improd}-dsc-dataset-store` bucket (depending on the environment this is getting deployed to)

The following configurations should be supplied:

* `oncue.ads.env`: Environment for bucket selection. Defaults to `dev`, other choices: `imdev`, `imqa`, `improd`
* `intelmedia.ads.dataset.scheduler.modelEvaluation.enable`: Toggle for enabling report workflows.  Reporting workflow periodically triggers an EMR job that evaluates the efficacy of our models.  This should be set to `true`
* `oncue.ads.detect.modelEvaluation.jar`: The s3 location of the model evaluation jar (`s3://{imdev,imqa,improd}-dsc-datasetstore/model-evaluator/ads-model-evaluator-assembly-(version).jar`).  This jar must be deployed as part of a seperate deployment (refer to the [ads-model-evaluator repo](http://github-media.sc.intel.com/IntelMedia/ads-model-evaluator) for deployment information).

In addition to this configuration, the jar specified in config `intelmedia.ads.dataset.scheduler.modelEvaluation.jar` must exist.

## Deploying ads-model-evaluator-assembly jar to S3

The `ads-model-evaluator-assembly-(version).jar` needs to be uploaded to s3 into the `s3://{imdev,imqa,improd}-dsc-dataset-store/model-evaluator` directory (actual directory depends on the environment this is getting deployed to).

The assembly jar can be found in the nexus repo:

```
Group: intelmedia.ws.ads-model-evaluator
Artifact: ads-model-evaluator_2.10
```

The s3 path of this jar needs to be provided as the `oncue.ads.detect.modelEvaluation.jar` config to the ads-dataset-browser.

# Logo Detection Trainer

The logo detection trainer is currently piggybacked onto the ads-dataset project.

## Setup

The processes to automatically run these steps are currently under develpment.  For testing purposes,
In order to run Logo Detection Trainer locally, please follow these steps:

### Step 1: Install libtbb

`brew install tbb`

### Step 2: Start the sbt interactive console with appropriate args

`$ sbt -Dlogback.configurationFile=~/workspace/ads-dataset-api/conf/logger.xml -Dintelmedia.ads.env=imdev console`

### Step 3: Go into paste mode

Once the interactive console has been loaded, run the following command:

`$ :paste`

### Step 4: Copy code below into console

````
import intelmedia.ads.logodetection._
import scala.concurrent.ExecutionContext.Implicits.global
import java.io.File
import intelmedia.ads.Clients
import intelmedia.ads.blobstore._
import scala.concurrent.Await
import scala.concurrent.duration.Duration
val openCVHome = new File("native/Darwin/opencv")
val bs = new S3Store(Clients.s3Client)
val dc = new DatasetCreator(bs, openCVHome)

val train = dc.generateAndTrain("CNNHD", dc.defaultConfig)
Await.result(train, Duration.Inf)
```

Press Ctrl+D to run.
