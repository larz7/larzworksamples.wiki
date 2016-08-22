## Mobile CDN

For the CDN tag used by mobile app, it will be determine by the CDN settings set in InventoryService.  The setting is
per environment (dev/qa/prod).

We support 3 kind of CDN settings to indicate what CDN tag should be used:

- custom
   - allow specification of deviceID(s) to CDN tag mapping

- carrier
   - allow specification of carrier(s) to CDN tag mapping

- default
   - the default CDN tag

The settings is specified in Inventory under the cdn kind.  You can look at current settings with a GET call to:

https://imdev-1-0.inventory.svc.oncue.com:8443/v2/artifact/cdn  (Example is for dev env)

### Maestro CDN cache

Maestro maintain a cache of the CDN settings stored in InventoryService, and refresh the cache every hour by default.
You can use service config (intelmedia.ws.sdk.device.mobileCDN.cacheRefresh) to adjust the refresh frequency.

Refresh is done by GET call to https://imdev-1-0.inventory.svc.oncue.com:8443/v2/artifact/cdn, and parsing the response
and convert to a CDN mapping:  Map(key -> cdnTag)

Map key can be either "default", "someCarrierID_carrier" or "someDeviceID_deviceid"; Map value is the cdnTag name.

### Deciding which CDN tag to use

For mobile app, during bootup call of the mobile app, Maestro will search for the cdnTag to use in the following order.
The mobile deviceid (guci) and the carrier is used in the CDN search.

Custom(deviceid) -> Carrier -> Default -> Maestro default CDN

If there a hit in any stage of the search, the cdn tag found will be used and search will not be continued.

Maestro default CDN is the value defined in service config by (intelmedia.ws.sdk.device.mobileCDN.default).  If the
value is not found, we fallback to prod_oncue cdn tag.

### How to lookup CDN settings in InventoryService

To lookup current CDN settings, do a GET call to InventoryService:

`GET /v2/artifact/cdn/oncue-mobile-app/config`

OR

`GET /v2/artifact/cdn`

(For /v2/artifact/cdn - The response of this call is cached.  To force refresh of the cache, pass in query string ?refresh=true.
One use case is to check your CDN settings update just made.)

### How to update CDN settings in InventoryService

To update the CDN settings in InventoryService, you can either create the cdn artifact (if not exist already), or
just update existing cdn settings.

Both update and create will wipe the existing CDN setting for the id (default/carrier/custom) and replace with the new one.

To update, do a PUT call on InventoryService /v2/artifact with JSON body:

`PUT /v2/artifact`

Example to update custom CDN settings:
```JSON
{
    "kind": "cdn",
    "scope": "oncue-mobile-app",
    "family": "config",
    "id": "custom",
    "metadata": [
        {
            "cdnTag": "cdn_test",
            "deviceID": [
                "4ca6b40a56603f328bda8967ba3cb48b"
            ]
        },
        {
            "cdnTag": "oncue_prod_mobile_B",
            "deviceID": [
                "434321412",
                "43124312"
            ]
        }
    ]
}
```

Example to update carrier CDN settings:
```JSON
{
    "kind": "cdn",
    "scope": "oncue-mobile-app",
    "family": "config",
    "id": "carrier",
    "metadata": [
        {
            "cdnTag": "cdn_vz",
            "carrier": [
                "vz"
            ]
        },
        {
            "cdnTag": "cdn_non_vz",
            "carrier": [
                "tmobile",
                "att"
            ]
        }
    ]
}
```

To create, do a POST call on InventoryService /v2/artifact, with a multi part body payload:

content -> a dummy file, it is not used at all for CDN settings, but required by InventoryService
details -> JSON for the cdn artifact to create.

Example to create "default" CDN setting:  (default has single cdnTag value only)

`POST /v2/artifact`
`Form-data`
`content` - `File` - empty dummy file. unused.
`details` - `Text`
```JSON
{
    "kind": "cdn",
    "scope": "oncue-mobile-app",
    "family": "config",
    "id": "default",
    "metadata": {
        "cdnTag": "defaultCDNTag"
    },
    "modifiers": {
        "private": "true"
    }
}
```

## TODO:  DOCUMENT STB CDN