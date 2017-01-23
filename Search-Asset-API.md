Search Asset API
=================

Search asset allows to search for assets (airings/vods) data using full text fuzzy search. The /search/asset endpoint supports querying by episode/movie title and filtering by various fields such as title Id, release year, etc.

The results are filtered by rights - linear and VOD packages.

Usage
-----

### Rest API calls


````
POST      /search/asset
````


Sample Post Body:

```json
{
    "q" : "Blue Hawaii",
    "qwft": [{"op": 1, "field": "ast", "value":"VodAsset"}],
    "rf": ["astid", "sh", "ety", "pty", "text", "sdt", "ldt", "voad", "ry", "vrs", "vrl", "ra", "csh", "ssd", "cpt", "tld", "rtr", "tsd", "vio"],
	"ec":2,
 	"f":0,
	"size":3,
 	"r":{"bc":[],"pv":["1008", "3302", "3868", "1058"],"pc":["66"],"bv":[],"d":"phone"}
}```

* q - episode or movie (title) name to search
* qwft  - (Optional) field query to search
    op - operator (same as with other APIs)
    field(s) - short field name to match on (see below for supported fields)
    value - value of the field to match on
* rf - Fields to return in response
* f - from (for pagination)
* size - limit (for pagination)
* st - (Optional) sort by (fuzzy match results are sorted by relevancy/boosting; do not sort to preserve the order of relevancy)

Supported query fields:

* astid - Asset id
* tid - Title id
* ast - asset type (VodAsset or LinearAsset)
* pty - program type : valid values are TV, Movie, or Music
* voad - original air date

Return fields supported are:

* tid - Title id
* sh - Show name
* ety - entity type
* pty - program type
* text - Title external id
* sdt - Title short description
* ldt - Title long description
* voad - original air date
* ry - release year
* vrs - rating scheme
* vrl - rating level
* ra - rating object having scheme and rating level both
* csh - curated show name
* ssd - curated series short description
* cpt - curated title name
* tld - curated title long description
* rtr - curated rotten tomatoes rating
* tsd - curated title short description
* vio - images



##### Sample Response
Status: 200 - OK

Response:

```json
{
    "took": 17,
    "query": "blue hawaii",
    "messages": [],
    "errors": [],
    "sessionId": "0-1445021542574",
    "hits": {
        "total": 14,
        "max_score": 3.3421767,
        "hits": [
            {
                "id": "1c4e2ddbf8ac4f25956cc2ed23bf04c6",
                "score": 3.3421767,
                "fields": {
                    "text": "11383417",
                    "sdt": "Henri and Nicolas attempt to make traditional Hawaiian dishes.",
                    "vrl": [
                        "TVG"
                    ],
                    "ldt": "Henri and Nicolas attempt to make traditional Hawaiian dishes.",
                    "tld": "This culinary road trip is traveling over waters as Chefs Henri and Nicolas attempt to master traditional island dishes in beautiful blue Hawaii.",
                    "astid": "1c4e2ddbf8ac4f25956cc2ed23bf04c6",
                    "vrs": [
                        "US-TV"
                    ],
                    "sh": [
                        "American Food Battle",
                        "Food Bat"
                    ],
                    "voad": "2014-10-15",
                    "cpt": "American Food Battle: Blue Hawaii",
                    "csh": "American Food Battle",
                    "pty": "TV",
                    "ry": "2014",
                    "ra": [
                        {
                            "scheme": "US-TV",
                            "ratingLevel": "TVG"
                        }
                    ],
                    "vio": [
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L6"
                                    ]
                                },
                                {
                                    "T1": [
                                        "L1",
                                        "L2",
                                        "L3",
                                        "L4",
                                        "L5"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/1c4e2ddbf8ac4f25956cc2ed23bf04c6/1443432457238/${t}/${d}/americanfoodbattle_2_bluehawaii_keyart_1440x1080_1149025.png"
                        },
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L11"
                                    ]
                                },
                                {
                                    "T1": [
                                        "L10",
                                        "L7",
                                        "L8",
                                        "L9"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/1c4e2ddbf8ac4f25956cc2ed23bf04c6/1443432457238/${t}/${d}/americanfoodbattle_2_bluehawaii_keyart_1920x1080_1149025.png"
                        }
                    ]
                }
            },
            {
                "id": "b067cf541ed0476e886086d00b763844",
                "score": 0.14801887,
                "fields": {
                    "sh": [
                        "Red vs. Blue"
                    ],
                    "text": "f9f18540b9d4ccd6e7c0bdafba24747f",
                    "voad": "2015-03-28",
                    "sdt": "Simmons and Grif conduct their investigation on the Blue team.",
                    "vrl": [
                        "TVPG"
                    ],
                    "ldt": "Simmons and Grif conduct their investigation on the Blue team.",
                    "astid": "b067cf541ed0476e886086d00b763844",
                    "vrs": [
                        "US-TV"
                    ],
                    "pty": "TV",
                    "ry": "2015",
                    "ra": [
                        {
                            "scheme": "US-TV",
                            "ratingLevel": "TVPG"
                        }
                    ],
                    "vio": [
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L11"
                                    ]
                                },
                                {
                                    "T1": [
                                        "L10",
                                        "L7",
                                        "L8",
                                        "L9"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/b067cf541ed0476e886086d00b763844/1443602882974/${t}/${d}/redvsblue_11_thegrassisgreenerthebluesarebl_keyart_1920x1080_1226035.jpg"
                        },
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L6"
                                    ]
                                },
                                {
                                    "T1": [
                                        "L1",
                                        "L2",
                                        "L3",
                                        "L4",
                                        "L5"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/b067cf541ed0476e886086d00b763844/1443602882974/${t}/${d}/redvsblue_11_thegrassisgreenerthebluesarebl_keyart_1440x1080_1226035.jpg"
                        }
                    ]
                }
            },
            {
                "id": "a12d3e979eb34ea0bb4d00caa92c90c1",
                "score": 0.1398728,
                "fields": {
                    "sh": [
                        "ThePlatform"
                    ],
                    "text": "dd0eafdbbdff4bd02f4e0a678cb66e87",
                    "voad": "2015-08-18",
                    "sdt": "Barbiegutz takes us on a magical romp through Hawaii rocking some of his favorite outfits! Music provided by Epidemic Sound and AudioMicro.",
                    "vrl": [
                        "TVG"
                    ],
                    "ldt": "Barbiegutz takes us on a magical romp through Hawaii rocking some of his favorite outfits! Music provided by Epidemic Sound and AudioMicro.",
                    "astid": "a12d3e979eb34ea0bb4d00caa92c90c1",
                    "vrs": [
                        "US-TV"
                    ],
                    "pty": "TV",
                    "ry": "2015",
                    "ra": [
                        {
                            "scheme": "US-TV",
                            "ratingLevel": "TVG"
                        }
                    ],
                    "vio": [
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L10"
                                    ]
                                },
                                {
                                    "T1": [
                                        "L7",
                                        "L8",
                                        "L9"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/a12d3e979eb34ea0bb4d00caa92c90c1/1443425823175/${t}/${d}/theplatform_0_barbiegutzinhawaii_keyart_1280x720_1202793.jpg"
                        },
                        {
                            "variants": [
                                {
                                    "T1": [
                                        "L1",
                                        "L2",
                                        "L3",
                                        "L4",
                                        "L5"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/a12d3e979eb34ea0bb4d00caa92c90c1/1443425823175/${t}/${d}/theplatform_0_barbiegutzinhawaii_keyart_1024x768_1202793.jpg"
                        },
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L11"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/594b2b11520649dcac1f4d55b361e17d/1443425456340/${t}/${d}/theplatform_0_50shadesofgreyallgreyoutfits_keyart_1920x1080_1202606.jpg"
                        },
                        {
                            "variants": [
                                {
                                    "T0": [
                                        "L6"
                                    ]
                                }
                            ],
                            "url": "${CDN_Image}/vod/594b2b11520649dcac1f4d55b361e17d/1443425456340/${t}/${d}/theplatform_0_50shadesofgreyallgreyoutfits_keyart_1440x1080_1202606.jpg"
                        }
                    ]
                }
            }
        ]
    }
}

```