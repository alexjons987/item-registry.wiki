### GET `/user`
**Authentication**
```
Authorization: Bearer <jwt-token>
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

---

### GET `/user/all`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
#### **Response `501 Not Implemented`**
```
<no-content>
```

---

### GET `/user/top`
**Authentication**
```
Authorization: Bearer <jwt-token>
```
#### **Response `501 Not Implemented`**
```
<no-content>
```