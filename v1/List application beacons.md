# Brief
List beacons of a given application.


# Path
```
v1/apps/:app_uuid/beacons
```

# Path Params
1. app_uuid
    * Application UUID

# URL Params
1. token
    * Authorized access token.

# Request
```http
GET /v1/apps/013583d2-f164-4eb3-9dfc-524076d4b20/beacons?token=ROYwWbdYo6FpHgHX4QMkSsg8FLCWCiFirlOWjbVlvfI= HTTP/1.1
Host: localhost:3000
Cache-Control: no-cache
```

# Response
```json
{
  "count": "2",
  "data": [
    {
      "beacon_uuid": "A796E4FD-823A-24CD-EFF5-F6603FAD3003"
    },
    {
      "beacon_uuid": "F48EC283-B617-15BD-10CF-34BCC3F1465C"
    }
  ]
}
```
