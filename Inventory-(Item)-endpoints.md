### GET `/inventory`
```
Authorization: Bearer <jwt-token>
```
**Response `200 OK`**
```json
[]
```
**Response `403 Forbidden`**
```json
{
    "timestamp": "string",
    "status": 403,
    "error": "Forbidden",
    "path": "/inventory"
}
```

---

### POST `/inventory/add`
```
Authorization: Bearer <jwt-token>
```
```json
{
    "level": 1,
    "name": "Book of Documentation",
    "quality": "MYTHIC",
    "origin": "Found", 
    "value": "9001"
}
```
**Response `200 OK`**
```json
{
    "id": 1,
    "level": 1,
    "name": "Book of Documentation",
    "quality": "MYTHIC",
    "origin": "Found", 
    "value": "9001"
}
```
**Response `400 Bad Request`**
```json
{
    "error": "string",
    "errors": {
        "field": "string"
    },
    "status": 400,
    "timestamp": "string"
}
```

---

### DELETE `/inventory/delete/{id}`
```
Authorization: Bearer <jwt-token>
```
**Response `201 OK`**
```
<no content>
```

WIP