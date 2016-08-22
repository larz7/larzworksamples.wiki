#### There are 5 scenarios:
1. Client login for server to server auth (When a "external" OnCue system is calling one of IPTV services hosted in LK)(2-legged token)
2. Internal user login for (3-legged token) when employees are using tools such as OnIT to make changes.
3. External customer login (3-legged token) for when they want to consume content using mobile app.
4. External customer login (3-legged token) for when they want to consume content using website.
5. Set top box (STB) login (3-legged token) for when customers want to consume content using STB.

### Basics
Look in Agyo client documentation for details on AccessToken.

### Login

#### API Details
HTTP Method: `POST`
URI:  `/v1/token`
Content-Type: `application/json`

Field Name      | Type      | Required | Description
----------------|-----------|----------|-------------
grant_type      | String    | Y        | One of client_credentials, password, authorization_code and refresh_token.
client_id       | String    | N        | Unique identifier assigned to the client application.  Required for scenario 1 only.
client_secret   | String    | N        | Secret for the client application.  Required for scenario 1 only.
business_id     | Long      | N        | Business Id for the incoming request. Required for internal users and web/mobile customers only.
scope           | String    | Y        | tbd
client_token    | String    | N        | The token for the client.  Required only in scenarios 2-5.
userId          | String    | N        | Internal user name.  Required for scenario 2.
password        | String    | N        | Internal user password.  Required for scenario 2.
device_id       | String    | N        | Required for scenarios 3 and 5.
app_token       | String    | N        | Required for scenario 3.
ip              | String    | N        | IP Address. Required if grant_type is refresh_token.
customer_type   | String    | N        | Type of the customer.  Required for scenarios 3,4,5. One of "Web", "Mobile" or "STB".
sso_token       | String    | N        | SSO Token for authenticating the customer/internal user(dotcomsid).  Required for scenarios 3 and 4.
os              | String    | N        | Operating system of mobile device.  Required for scenario 3.
make            | String    | N        | Make of mobile device.  Required for scenario 3.
model           | String    | N        | Model of mobile device.  Required for scenario 3.
refresh_token   | String    | N        | Refresh token.  Required if grant_type is refresh_token.

### 1. Client Token

##### Sample Request V1
    POST /v1/token
    {
      "grant_type": "client_credentials",
      "client_id": "1MJB9PJQ3BISA70AH4BFHRC4KYKTR06H",
      "client_secret": "ZzqwcorP5izn3G3BBwd5t6cgWbHbwsRkIWFqbZKT0L6ygYih",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "token_type": "Bearer",
      "expires_in": 7776000,
      "scope": "tbd"
    }
##### Sample Request V2
    POST /v2/token
    {
      "grant_type": "client_credentials",
      "client_id": "1MJB9PJQ3BISA70AH4BFHRC4KYKTR06H",
      "client_secret": "ZzqwcorP5izn3G3BBwd5t6cgWbHbwsRkIWFqbZKT0L6ygYih",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "token_type": "Bearer",
      "expires_in": 7776000,
      "scope": "tbd"
    }

### 2. Internal User Token

##### Sample Request V1

    POST /v1/token
    {
      "grant_type": "password",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "userId": "v764472",
      "password": "mySamplePassword!",
      "business_id" : 2,
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXxhZG1pbiBjaGFubmVsTWdyIGZvb3x8M3x0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aWlpaWlpaWlpaWk=",
      "token_type": "Bearer",
      "expires_in": 28800,
      "scope": "tbd"
    }

##### Sample Request V2

        POST /v2/token
        {
          "grant_type": "password",
          "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
          "userId": "v764472",
          "password": "mySamplePassword!",
          "business_id" : 2,
          "ip": "10.0.0.1",
          "scope": "tbd"
        }

##### Sample Response
        status: 200 OK
        {
          "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXxhZG1pbiBjaGFubmVsTWdyIGZvb3x8M3x0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aWlpaWlpaWlpaWk=",
          "token_type": "Bearer",
          "expires_in": 28800,
          "scope": "tbd"
        }


### 3. Mobile Token -- Refresh Token

##### Sample Request V1

    POST /v1/token
    {
      "grant_type": "authorization_code",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "customer_type" : "Mobile",
      "customer_token": "anNkbGZqZHNsa2Zrc2p8MjR88Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaAfDEwLjAuMC4xfHx",
      "os": "iOS",
      "make": "iPhone",
      "model": "5s",
      "app_token": "abcdefg1234",
      "device_id": "lksjdflksdkfj",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "token_type": "Bearer",
      "expires_in": 21600,
      "scope": "tbd",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
    }

##### Sample Request V2

        POST /v2/token
        {
          "grant_type": "authorization_code",
          "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
          "customer_type" : "Mobile",
          "sso_token": "anNkbGZqZHNsa2Zrc2p8MjR88Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaAfDEwLjAuMC4xfHx",
          "business_id" : 2,
          "os": "iOS",
          "make": "iPhone",
          "model": "5s",
          "app_token": "abcdefg1234",
          "device_id": "lksjdflksdkfj",
          "scope": "tbd"
        }

##### Sample Response
        status: 200 OK
        {
          "token_type": "Bearer",
          "expires_in": 21600,
          "scope": "tbd",
          "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
        }

### 4. Website Token -- Refresh Token

##### Sample Request V1

    POST /v1/token
    {
      "grant_type": "authorization_code",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "customer_type" : "Web",
      "customer_token": "anNkbGZqZHNsa2Zrc2p8MjR88Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaAfDEwLjAuMC4xfHx",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "token_type": "Bearer",
      "expires_in": 21600,
      "scope": "tbd",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
    }


##### Sample Request V2

    POST /v2/token
    {
      "grant_type": "authorization_code",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "customer_type" : "Web",
      "sso_token": "anNkbGZqZHNsa2Zrc2p8MjR88Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaAfDEwLjAuMC4xfHx",
      "business_id" : 2,
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "token_type": "Bearer",
      "expires_in": 21600,
      "scope": "tbd",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
    }

### 5. STB Token -- Refresh Token

##### Sample Request V1

    POST /v1/token
    {
      "grant_type": "authorization_code",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "customer_type" : "STB",
      "device_id": "lksflkjsflkjsdjkf",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "token_type": "Bearer",
      "expires_in": 21600,
      "scope": "tbd",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
    }

##### Sample Request V2

        POST /v1/token
        {
          "grant_type": "authorization_code",
          "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
          "customer_type" : "STB",
          "device_id": "lksflkjsflkjsdjkf",
          "scope": "tbd"
        }

##### Sample Response
        status: 200 OK
        {
          "token_type": "Bearer",
          "expires_in": 21600,
          "scope": "tbd",
          "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ"
        }

### 6. Get a Customer Access Token based on Refresh Token (CUSTOMERS ONLY)

Response Field Name      | Type      | Description
-------------------------|-----------|----------------------
status                   | String    | One of Success, InComplete, InProgress, AccountNotFound. Includes "provisional" flag in AccessToken set to true (for status InComplete/InProgress) where WAN IP check does not succeed or fail fully.
scope                    | String    | Set to "test" or "prod" based on account type. Only in responses for grant_type = "refresh_token".


Access Token Field Name  | Type      | Description
-------------------------|-----------|----------------------
scope                    | String    | Set to "test" or "prod" based on account type. Only in Customer Access Token (same as in response body).


##### Sample Request for Mobile V1

    POST /v1/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "Mobile",
      "location_zip": "95053",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Success",
      "scope": "test"
    }

##### Sample Request for Mobile V2

    POST /v2/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "Mobile",
      "location_zip": "95053",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Success",
      "scope": "test"
    }

##### Sample Request for Web V1

    POST /v1/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "Web",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Success",
      "scope": "prod"
    }

##### Sample Request for Web V2

    POST /v2/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "Web",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Success",
      "scope": "prod"
    }

##### Sample Request for STB V1

    POST /v1/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "STB",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Incomplete",
      "scope": "test"
    }

##### Sample Request for STB V2

    POST /v2/token
    {
      "grant_type": "refresh_token",
      "client_token": "fDJ8MU1KQjlQSlEzQklTQTcwQUg0QkZIUkM0S1lLVFIwNkh8anNkbGZqZHNsa2Zrc2p8MjR8fDEwLjAuMC4xfHx8Mnx0YmR8MjAxNi0wNS0xOVQxNzoxNTozOVp8aGhoaGhoaGhoaA==",
      "refresh_token": "0uzyoJ20rqPRMY8_LIZ-5KQTwuoM70jmd0T8E0xEOFJnPJB_ycysZeGBhUHygjcP7rj4SIudrtTfljRNEO22SQ",
      "customer_type" : "STB",
      "ip": "10.0.0.1",
      "scope": "tbd"
    }

##### Sample Response
    status: 200 OK
    {
      "access_token": "YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=",
      "token_type": "Bearer",
      "expires_in": 3600,
      "status": "Incomplete"
      "scope": "test"
    }

## Logout
### 4. Logout

#### API Details
HTTP Method: `POST`
URI:  `/v1/logout`
Content-Type: `application/json`
Authorization: `Bearer <access_token>` or `Bearer <refresh_token>`

`<access_token> : ` [3-legged] access token issued for the user/customer or client [2-legged] token issued for a client
`<refresh_token> : ` refresh token issued for the customer

##### Sample Request

    POST /v1/logout
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=
    {}

##### Sample Response
    status: 200 OK
