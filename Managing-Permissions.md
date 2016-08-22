Permissions have the following attributes:
- Name (URL safe characters only: a-z, A-Z, 0-9, _ and -)
- Service Name (URL safe characters only: a-z, A-Z, 0-9, _ and -)
- HTTP Verb (One of get, put, post, delete and "*")
- URL Pattern

Here are the actions that can be done regarding permissions.

## Create Permission
HTTP Method: `POST`
URI:  `/v1/permission`
Content-Type: `application/json`

##### Sample Request
    POST /v1/permission
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=
    {
      "name": "create-channel",
      "serviceName": "koseki",
      "verb":"post",
      "url":"/v[0-9]+/channel"
    }

##### Sample Response
    status: 200 OK

## Update Permission
Can change everything except name.

HTTP Method: `PUT`
URI:  `/v1/permission`
Content-Type: `application/json`

##### Sample Request
    PUT /v1/permission
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=
    {
      "name": "create-channel",
      "serviceName": "koseki",
      "verb":"post",
      "url":"/v[0-9]+/channel/do"
    }

##### Sample Response
    status: 200 OK

## Delete Permission
HTTP Method: `DELETE`
URI:  `/v1/permission`

##### Sample Request
    DELETE /v1/permission/create-channel
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=

##### Sample Response
    status: 200 OK

## Query Permissions
Query by service name.

### Get all permissions

###### Sample Request
    GET /v1/permission/all
    
###### Sample Response
    status: 200 OK
    [
        {
          "name": "create-channel",
          "serviceName": "koseki",
          "verb":"post",
          "url":"/v[0-9]+/channel"
        },
        {
          "name": "update-channel",
          "serviceName": "koseki",
          "verb":"put",
          "url":"/v[0-9]+/channel"
        }
    ]

### Get a permission by name

##### Sample Request
    GET /v1/permission/create-channel
    
###### Sample Response
    status: 200 OK
    {
      "name": "create-channel",
      "serviceName": "koseki",
      "verb":"post",
      "url":"/v[0-9]+/channel"
    }

### Get permissions by service name

###### Sample Request
    GET /v1/permission/all?serviceName=koseki
    
###### Sample Response
    status: 200 OK
    [
        {
          "name": "create-channel",
          "serviceName": "koseki",
          "verb":"post",
          "url":"/v[0-9]+/channel"
        },
        {
          "name": "update-channel",
          "serviceName": "koseki",
          "verb":"put",
          "url":"/v[0-9]+/channel"
        }
    ]

# Managing role to permission mapping

Permissions and roles have a many-to-many relationship.  The relationships
 are mannaged as follows.

### Add a permission to a role

##### Sample Request
    PUT /v1/role/role-name/permission/permission-name
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=
    {}

##### Sample Response
    status: 200 OK

### Remove a permission from a role

##### Sample Request
    DELETE /v1/role/role-name/permission/permission-name
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=
    {}

##### Sample Response
    status: 200 OK

### Get all role to permission mappings

##### Sample Request
    GET /v1/role-permission/all
    Authorization: Bearer YWJjZGVmZ3wyfDFNSkI5UEpRM0JJU0E3MEFINEJGSFJDNEtZS1RSMDZIfGpzZGxmamRzbGtma3NqfDI0fGFiY2RlZmdoMTIzNDU2N3wxMC4wLjAuMXx8MTAgMTEgMTIgMTM0IDU2NDcgODcyOCAyODI5fDN8dGJkfDIwMTctMDUtMTlUMTc6MTU6MzlafGlqaWppamlqaWppamlqaWo=

##### Sample Response
    status: 200 OK
    [
        {
            "role":{
                "name": "channel-crud",
                "description": "Manage channels"
            },
            "permissions":[
               {
                 "name": "create-channel",
                 "serviceName": "koseki",
                 "verb":"post",
                 "url":"/v[0-9]+/channel"
               },
               {
                 "name": "update-channel",
                 "serviceName": "koseki",
                 "verb":"put",
                 "url":"/v[0-9]+/channel"
               }
            ]
        }
    ]