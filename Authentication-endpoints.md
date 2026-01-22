# Authentication
### POST `/auth/register`
```json
{
    "username": "string",
    "password": "string"
}
```
### Response `200 OK`
```json
{
    "username": "string",
    "value": 0,
    "achievements": [],
    "roles": [
        "USER"
    ]
}
```

---

### POST `/auth/login`
```json
{
    "username": "string",
    "password": "string"
}
```
### Response `200 OK`
```json
{
    "token": "jwt-token"
}
```