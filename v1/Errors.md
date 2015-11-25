# HTTP Status 401
### No authorized access token is specified.
```json
{
  "message": "Unauthorized",
  "code": 401
}
```

# HTTP Status 403
### When specified token is invalid
```json
{
  "message": "Invalid token",
  "code": 403
}
```

# HTTP Status 404
### The requested resource is not found
```json
{
  "message": "Application not found",
  "code": 404
}
```
```json
{
  "message": "Beacon not found",
  "code": 404
}
```
```json
{
  "message": "Store not found",
  "code": 404
}
```

# HTTP Status 500
### Other unspecified server error.
```json
{
  "message": "Error message",
  "code": 500
}
```