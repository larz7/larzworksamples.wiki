## Overview
The Account API details how the Account service retrieves user account information and passes the details to other web services.

[insert diagram here]


---
<a name="getDevices"></a>
##Get all devices for a given account

**Synopsis**: Returns all the devices for a given account. The response consists of a list of device ID and device UUID.

**HTTP Method**: `GET`

**Path**:  `/accounts/devices`

**Required Headers**:

* Authorization: `<accessToken>`

##### Request
`/accounts/devices`

**Success Response:** `200 OK`


**Full Request**

    GET /accounts/devices

## Get account device response

**Example JSON Output**

    [
      {
        "deviceId": "00007eaa8da979a0",
        "deviceUUID": "c3fadeb3-b004-4926-bf54-59c02cc0bb0e"
      },
      {
        "deviceId": "9d1162e9",
        "deviceUUID": "fdb4fc03-fe8e-4762-bc59-453ad4abbfb9"
      },
      {
        "deviceId": "9d11675f",
        "deviceUUID": "9d9c5844-f087-4ba0-a821-bc010ca1df05"
      },
      {
        "deviceId": "9d116c40",
        "deviceUUID": "90cbcb12-439b-42d4-91e0-7806777b1ce3"
      },
      {
        "deviceId": "9d116d0a",
        "deviceUUID": "6a5889b1-1ec2-4ab4-b677-d7cee77263eb"
      },
      {
        "deviceId": "9d116c05",
        "deviceUUID": "c4cd260b-277f-450a-ba3e-0777213b3106"
      },
      {
        "deviceId": "9d11667b",
        "deviceUUID": "5bd34a80-33e5-11e6-bdf4-0800200c9a66"
      },
      {
        "deviceId": "9d116635",
        "deviceUUID": "42e02a9e-e404-4ea0-b938-9186b6142175"
      }
    ]
    
---
<a name="getDeviceNames"></a>
##Get all device names

**Synopsis**: Returns all taken and available device names for an account

**HTTP Method**: `GET`

**Path**:  `/accounts/device/names`

**Required Headers**:

* Authorization: `<accessToken>`

#####  Request Body
No body

##### Response
**Success Response:** `200 OK`

**Example JSON Output**

    {
      "namesTaken": [
        {
    
            "deviceId": "012345abcdef",
            "deviceName": "Kitchen"     
        },
        {
            "deviceId": "012345bcdef",
            "deviceName": "Living Room"
        }
      ],
      "namesFree": [
            "Basement",
            "Den",
            "Game Room",
            "Media Room",
            "Guest Room",
            "Bedroom 3",
            "Sun Room",
            "Bedroom 2",
            "Garage",
            "Family Room",
            "Bathroom 1",
            "Master Bedroom",
            "Deck",
            "Dining Room",
            "Other 2",
            "Bedroom 1",
            "Office",
            "Bathroom 2",
            "Other 1",
            "Bathroom 3"
      ]
    }
    
**Failure Response**

*Error Codes*
         
|   Status  | Description |
|-----------|-------------|
| 401 UNAUTHORIZED | Invalid refreshToken |
| 403 FORBIDDEN | Client may not access one or more requested entities |
| 404 NOT_FOUND | Account does not exist |
| 500 INTERNAL_SERVER_ERROR | Unexpected error |