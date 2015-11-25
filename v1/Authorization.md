# Brief
Get a new access token.

# Path
```
/v1/auth/
```

# Method
 POST

# Post Params (in JSON)
1. app_key
    * Application Key
1. user_uuid
    * The user's UUID
1. os
    * The requester's operation system (or SDK platform)
    * Reserved but not used

# Request
```
POST /v1/auth HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Cache-Control: no-cache
{
    "app_key": "ec1a07a0-389c-11e4-b7f4-5b0b1df46947",
    "user_uuid": "test-user-uuid",
    "os": "ios"
}
```

# Response
HTTP Status 200 if success
```json
{
  "app_id": "1",
  "app_uuid": "013583d2-f164-4eb3-9dfc-524076d4b204",
  "user_uuid": "test-user-uuid",
  "token": "CxeLKDp4dd4MlA8lD1fHxb0Kvvj8sP7J0iBE75xvfZ0=",
  "expiration_date": "2015-11-10T07:08:11.262Z"
}
```

# Error
## Invalid Application API Key.
HTTP Status 404
```json
{
  "message": "Application not found",
  "code": 404
}
```