### POST `/auth/register`
**Body**
```json
{
    "username": "string",
    "password": "string"
}
```
#### **Response `200 OK`**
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
#### **Response `409 Conflict`**
```json
{
    "error": "Username is already in use",
    "status": 409,
    "timestamp": "<timestamp>"
}
```

---

### POST `/auth/login`
**Body**
```json
{
    "username": "string",
    "password": "string"
}
```
#### **Response `200 OK`**
```json
{
    "token": "jwt-token"
}
```
#### **Response `401 Unauthorized`**
```json
{
    "error": "Bad credentials",
    "status": 401,
    "timestamp": "<timestamp>"
}
```